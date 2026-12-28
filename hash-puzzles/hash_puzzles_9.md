# Hash Puzzles 9

* **Points:** 700
* **Author:** Zemi
* **Description:** *"Sixteen different histories. One identical ending. Make them converge."*

## Challenge Overview

We are given a 40-bit (5-byte) truncated compression function. Let $\operatorname{trunc}_{40}$ denote the first 40 bits (5 bytes) of a digest:

$$
F(s, n) = \operatorname{trunc}_{40}\big(\operatorname{SHA256}(s \mathbin\Vert \operatorname{BE32}(n))\big)
$$

where $s$ is a 40-bit state and $n$ is a 32-bit nonce. The 16 initial 40-bit states are

$$
H[i] = \operatorname{trunc}_{40}\big(\operatorname{SHA256}(P \mathbin\Vert \operatorname{byte}(i))\big), \qquad 0 \le i \le 15
$$

where $P$ is the ASCII string `HP9|prefix|`.

Our goal is to construct a 4-level binary collision tree (a **Kelsey-Kohno diamond structure**) that merges all 16 initial states down to a single 40-bit root state:

* **Level 0:** 8 merges (16 states $\to$ 8 states)
* **Level 1:** 4 merges (8 states $\to$ 4 states)
* **Level 2:** 2 merges (4 states $\to$ 2 states)
* **Level 3:** 1 merge (2 states $\to$ 1 root state)

At each merge of states $(L, R)$, we must find two 32-bit nonces $(a, b)$ such that $F(L, a) = F(R, b)$. In total, we need 15 collision pairs and the resulting 10-hex-character root.

## Approach: Meet-in-the-Middle Birthday Collisions

The state space has $2^{40}$ elements, so finding a collision between two states $L$ and $R$ takes $O(2^{20})$ work per merge:

1. **Build Left Table:** Compute $F(L, a)$ for $N = 2^{20} = 1{,}048{,}576$ nonces and insert them into a reusable open-addressed hash table of size $2^{21}$ (load factor $0.5$).
2. **Probe Right State:** Iterate through nonces $b = 0, 1, 2, \dots$ computing $F(R, b)$ until a match is found in the table. Each probe hits with probability $N / 2^{40} = 2^{-20}$, so the expected number of right-side evaluations is:

$$
\frac{2^{40}}{N} = \frac{2^{40}}{2^{20}} = 2^{20} \approx 1.05 \times 10^{6}
$$

Repeating this 15 times costs, in expectation:

$$
15 \times \left(2^{20} + 2^{20}\right) = 30 \times 2^{20} \approx 3.1 \times 10^{7} \text{ SHA-256 evaluations}
$$

### Performance Optimizations

* **Single-Block SHA-256:** Every compression input is 9 bytes (`state`[5] + `BE32(nonce)`[4]), fitting into a single 64-byte SHA-256 block with zero library overhead.
* **Reusable Open-Addressed Table:** Allocating a single $2^{21}$-slot table once and resetting it between merges avoids dynamic allocation overhead and keeps lookups cache-friendly.
* **OpenMP Parallelism:** Parallelizes both the left-side hashing and the right-side search across all CPU cores, stopping immediately via an `std::atomic<bool>` flag once a collision is found.

## Solve Script (C++ / OpenMP)

Compile and run with:

```bash
g++ -O3 -march=native -fopenmp solve_hp9.cpp -o solve_hp9
./solve_hp9
```

```cpp
#include <iostream>
#include <vector>
#include <cstdint>
#include <cstring>
#include <iomanip>
#include <chrono>
#include <atomic>
#include <omp.h>

using namespace std;

static const uint32_t K[64] = {
    0x428a2f98,0x71374491,0xb5c0fbcf,0xe9b5dba5,0x3956c25b,0x59f111f1,0x923f82a4,0xab1c5ed5,
    0xd807aa98,0x12835b01,0x243185be,0x550c7dc3,0x72be5d74,0x80deb1fe,0x9bdc06a7,0xc19bf174,
    0xe49b69c1,0xefbe4786,0x0fc19dc6,0x240ca1cc,0x2de92c6f,0x4a7484aa,0x5cb0a9dc,0x76f988da,
    0x983e5152,0xa831c66d,0xb00327c8,0xbf597fc7,0xc6e00bf3,0xd5a79147,0x06ca6351,0x14292967,
    0x27b70a85,0x2e1b2138,0x4d2c6dfc,0x53380d13,0x650a7354,0x766a0abb,0x81c2c92e,0x92722c85,
    0xa2bfe8a1,0xa81a664b,0xc24b8b70,0xc76c51a3,0xd192e819,0xd6990624,0xf40e3585,0x106aa070,
    0x19a4c116,0x1e376c08,0x2748774c,0x34b0bcb5,0x391c0cb3,0x4ed8aa4a,0x5b9cca4f,0x682e6ff3,
    0x748f82ee,0x78a5636f,0x84c87814,0x8cc70208,0x90befffa,0xa4506ceb,0xbef9a3f7,0xc67178f2
};

inline uint32_t rotr(uint32_t x, uint32_t n) { return (x >> n) | (x << (32 - n)); }

inline uint64_t F(uint64_t state40, uint32_t nonce) {
    uint32_t w[64];
    w[0] = uint32_t(state40 >> 8);
    w[1] = (uint32_t(state40 & 0xFFu) << 24) | (nonce >> 8);
    w[2] = ((nonce & 0xFFu) << 24) | 0x00800000u;
    for (int i = 3; i < 15; ++i) w[i] = 0;
    w[15] = 72u; // 9 bytes = 72 bits

    for (int i = 16; i < 64; ++i) {
        uint32_t s0 = rotr(w[i-15], 7) ^ rotr(w[i-15], 18) ^ (w[i-15] >> 3);
        uint32_t s1 = rotr(w[i-2], 17) ^ rotr(w[i-2], 19) ^ (w[i-2] >> 10);
        w[i] = w[i-16] + s0 + w[i-7] + s1;
    }

    uint32_t a = 0x6a09e667u, b = 0xbb67ae85u, c = 0x3c6ef372u, d = 0xa54ff53au;
    uint32_t e = 0x510e527fu, f = 0x9b05688cu, g = 0x1f83d9abu, h = 0x5be0cd19u;

    for (int i = 0; i < 64; ++i) {
        uint32_t S1 = rotr(e, 6) ^ rotr(e, 11) ^ rotr(e, 25);
        uint32_t ch = (e & f) ^ ((~e) & g);
        uint32_t temp1 = h + S1 + ch + K[i] + w[i];
        uint32_t S0 = rotr(a, 2) ^ rotr(a, 13) ^ rotr(a, 22);
        uint32_t maj = (a & b) ^ (a & c) ^ (b & c);
        uint32_t temp2 = S0 + maj;

        h = g; g = f; f = e; e = d + temp1;
        d = c; c = b; b = a; a = temp1 + temp2;
    }

    uint32_t h0 = 0x6a09e667u + a;
    uint32_t h1 = 0xbb67ae85u + b;
    return (uint64_t(h0) << 8) | (h1 >> 24);
}

uint64_t initial_state(uint8_t idx) {
    uint32_t w[64];
    w[0] = 0x4850397cu; // "HP9|"
    w[1] = 0x70726566u; // "pref"
    w[2] = 0x69787c00u | uint32_t(idx);
    w[3] = 0x80000000u;
    for (int i = 4; i < 15; ++i) w[i] = 0;
    w[15] = 96u; // 12 bytes = 96 bits

    for (int i = 16; i < 64; ++i) {
        uint32_t s0 = rotr(w[i-15], 7) ^ rotr(w[i-15], 18) ^ (w[i-15] >> 3);
        uint32_t s1 = rotr(w[i-2], 17) ^ rotr(w[i-2], 19) ^ (w[i-2] >> 10);
        w[i] = w[i-16] + s0 + w[i-7] + s1;
    }

    uint32_t a = 0x6a09e667u, b = 0xbb67ae85u, c = 0x3c6ef372u, d = 0xa54ff53au;
    uint32_t e = 0x510e527fu, f = 0x9b05688cu, g = 0x1f83d9abu, h = 0x5be0cd19u;

    for (int i = 0; i < 64; ++i) {
        uint32_t S1 = rotr(e, 6) ^ rotr(e, 11) ^ rotr(e, 25);
        uint32_t ch = (e & f) ^ ((~e) & g);
        uint32_t temp1 = h + S1 + ch + K[i] + w[i];
        uint32_t S0 = rotr(a, 2) ^ rotr(a, 13) ^ rotr(a, 22);
        uint32_t maj = (a & b) ^ (a & c) ^ (b & c);
        uint32_t temp2 = S0 + maj;

        h = g; g = f; f = e; e = d + temp1;
        d = c; c = b; b = a; a = temp1 + temp2;
    }

    uint32_t h0 = 0x6a09e667u + a;
    uint32_t h1 = 0xbb67ae85u + b;
    return (uint64_t(h0) << 8) | (h1 >> 24);
}

static constexpr uint32_t TABLE_BITS = 21;
static constexpr uint32_t TABLE_SIZE = 1u << TABLE_BITS;
static constexpr uint32_t TABLE_MASK = TABLE_SIZE - 1;
static constexpr uint32_t LEFT_N = 1u << 20;

struct Slot { uint64_t val; uint32_t nonce; };
struct MergeRes { uint32_t a, b; uint64_t out_state; };

MergeRes find_collision(uint64_t L, uint64_t R, vector<Slot> &table, vector<uint64_t> &left_hashes) {
    #pragma omp parallel for schedule(static)
    for (uint32_t i = 0; i < LEFT_N; ++i)
        left_hashes[i] = F(L, i);

    for (auto &s : table) s.val = UINT64_MAX;
    for (uint32_t i = 0; i < LEFT_N; ++i) {
        uint64_t v = left_hashes[i];
        uint32_t idx = uint32_t(v) & TABLE_MASK;
        while (table[idx].val != UINT64_MAX) idx = (idx + 1) & TABLE_MASK;
        table[idx] = {v, i};
    }

    atomic<bool> found{false};
    MergeRes res{0, 0, 0};

    #pragma omp parallel
    {
        int tid = omp_get_thread_num();
        int nthreads = omp_get_num_threads();
        uint32_t b = tid;
        while (!found.load(memory_order_relaxed)) {
            uint64_t v = F(R, b);
            uint32_t idx = uint32_t(v) & TABLE_MASK;
            while (table[idx].val != UINT64_MAX) {
                if (table[idx].val == v) {
                    bool expected = false;
                    if (found.compare_exchange_strong(expected, true))
                        res = {table[idx].nonce, b, v};
                    break;
                }
                idx = (idx + 1) & TABLE_MASK;
            }
            b += nthreads;
        }
    }
    return res;
}

int main() {
    auto t0 = chrono::steady_clock::now();
    vector<uint64_t> states(16);
    for (int i = 0; i < 16; ++i) states[i] = initial_state(i);

    vector<Slot> table(TABLE_SIZE);
    vector<uint64_t> left_hashes(LEFT_N);
    vector<pair<uint32_t, uint32_t>> pairs;

    while (states.size() > 1) {
        vector<uint64_t> next_states;
        for (size_t i = 0; i < states.size(); i += 2) {
            auto m = find_collision(states[i], states[i + 1], table, left_hashes);
            pairs.push_back({m.a, m.b});
            next_states.push_back(m.out_state);
        }
        states = move(next_states);
    }

    auto t1 = chrono::steady_clock::now();
    cerr << "Solved all 15 merges in " << chrono::duration<double>(t1 - t0).count() << "s\n";

    for (size_t i = 0; i < pairs.size(); ++i) {
        if (i) cout << ";";
        cout << hex << setw(8) << setfill('0') << pairs[i].first << ","
             << hex << setw(8) << setfill('0') << pairs[i].second;
    }
    cout << "|" << hex << setw(10) << setfill('0') << states[0] << "\n";
    return 0;
}
```

## Verification

All 15 merges complete in **6.86 seconds** on 8 cores, converging to the 40-bit root `0effce4f60`. Verifying in Python:

```python
import hashlib, struct

sub = "0005e4e9,000cb177;000a8a37,00064c53;000b8d19,00056e4e;000ff780,0003b926;00029ce3,00085589;000f6398,0006e85f;0007d065,0007d2b1;000d3f62,001dff5b;000a87fb,000ef269;00025254,00058c20;00088f31,0000f5aa;0007e19b,0004b485;000ef2e6,0002a4bf;00057be9,001319ce;000e6088,0015039d|0effce4f60"

pairs_str, root_hex = sub.split("|")
pair_list = pairs_str.split(";")
assert len(pair_list) == 15

def F(state: bytes, nonce: int) -> bytes:
    return hashlib.sha256(state + struct.pack(">I", nonce)).digest()[:5]

states = [hashlib.sha256(b"HP9|prefix|" + bytes([i])).digest()[:5] for i in range(16)]

idx = 0
while len(states) > 1:
    next_states = []
    for i in range(0, len(states), 2):
        a, b = (int(x, 16) for x in pair_list[idx].split(","))
        out_l, out_r = F(states[i], a), F(states[i + 1], b)
        assert out_l == out_r
        next_states.append(out_l)
        idx += 1
    states = next_states

assert states[0].hex() == root_hex
```

## Solution

```text
0005e4e9,000cb177;000a8a37,00064c53;000b8d19,00056e4e;000ff780,0003b926;00029ce3,00085589;000f6398,0006e85f;0007d065,0007d2b1;000d3f62,001dff5b;000a87fb,000ef269;00025254,00058c20;00088f31,0000f5aa;0007e19b,0004b485;000ef2e6,0002a4bf;00057be9,001319ce;000e6088,0015039d|0effce4f60
```