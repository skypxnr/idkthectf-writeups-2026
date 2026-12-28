# Hash Puzzles 10: Eightfold

* **Description:** *"Eight different inputs. Eight different hashes. One impossible-looking equation. Eight inputs. Seventy-two bits. Make them disappear."*

## Challenge Overview

We need to find 8 **distinct** 18-bit nonces $n_0, n_1, \dots, n_7 \in [0, 2^{18} - 1]$ (formatted as 5-character lowercase hex strings) such that the bitwise XOR of the first 72 bits (9 bytes) of their corresponding SHA-256 digests equals zero:

$$
\bigoplus_{i=0}^{7} \text{SHA256}\Big(\texttt{"HP10\vert{}lane\vert{}"} \parallel \text{byte}(i) \parallel \text{BE32}(n_i)\Big)_{[:72]} = 0
$$

## Approach: Wagner's $k$-Tree Algorithm

This is an 8-way Generalized Birthday Problem ($k = 8$) with list size $N = 2^{18} = 262{,}144$ over a 72-bit output space.

We solve it in 3 merge levels using **Wagner's $k$-tree algorithm**:

1. **Precompute All 8 Lanes:** Compute the 72-bit hash (split into `hi36` and `lo36`) for all $2^{18}$ nonces in each of the 8 lanes.
2. **Level 1 (Bits 0–17):** Merge lane pairs $(0,1)$, $(2,3)$, $(4,5)$, and $(6,7)$ on their lowest 18 bits (`lo18`) so that each pair XORs to an arbitrary 18-bit constant $c$. Since each list has $2^{18}$ entries, each merged list has expected size $\frac{2^{18} \cdot 2^{18}}{2^{18}} = 2^{18}$.
3. **Level 2 (Bits 18–35):** Merge the Level 1 pairs on the next 18 bits (`mid18`). Because both sub-lists had their lowest 18 bits equal to $c$, those bits cancel out ($c \oplus c = 0$), leaving two lists (`L2_left` and `L2_right`) of size $\approx 2^{18}$ whose bottom 36 bits are all zero.
4. **Level 3 (Bits 36–71):** Sort `L2_right` by the remaining top 36 bits (`hi36`) and binary search for matches from `L2_left`.

For a single constant $c$, the expected number of full 72-bit solutions is:

$$
\frac{2^{18} \cdot 2^{18}}{2^{36}} = 1
$$

If $c = 0$ does not yield a valid distinct solution, we keep `L2_right` cached and simply re-run `L2_left` with $c = 1, 2, \dots$ until a solution is found.

### Performance Optimizations

* **Single-Block SHA-256:** Each 15-byte input fits in a single 64-byte SHA-256 block, allowing a fast inline implementation.
* **Counting Sort Merges:** Levels 1 and 2 merge on 18-bit keys ($2^{18}$ buckets) in $O(N)$ time.
* **OpenMP Parallelism:** Parallelizes lane precomputation and bucket probing across all CPU cores.

## Solve Script (C++ / OpenMP)

Compile and run with:

```bash
g++ -O3 -march=native -fopenmp solve_hp10.cpp -o solve_hp10
./solve_hp10
```

```cpp
#include <iostream>
#include <vector>
#include <cstdint>
#include <algorithm>
#include <iomanip>
#include <chrono>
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

inline void sha256_lane(uint8_t lane, uint32_t nonce, uint64_t &hi36, uint64_t &lo36) {
    uint32_t w[64];
    w[0] = 0x48503130u; // "HP10"
    w[1] = 0x7c6c616eu; // "|lan"
    w[2] = 0x657c0000u | (uint32_t(lane) << 8) | ((nonce >> 24) & 0xffu);
    w[3] = ((nonce & 0xffffffu) << 8) | 0x80u;
    for (int i = 4; i < 15; ++i) w[i] = 0;
    w[15] = 120u; // 15 bytes = 120 bits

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
    uint32_t h2 = 0x3c6ef372u + c;
    hi36 = (uint64_t(h0) << 4) | (h1 >> 28);
    lo36 = ((uint64_t(h1) & 0x0FFFFFFFu) << 8) | (h2 >> 24);
}

static constexpr uint32_t N = 1u << 18;
static constexpr uint32_t MASK18 = N - 1;

struct Leaf { uint64_t hi36, lo36; uint32_t n; };
struct E1 { uint64_t hi36; uint32_t mid18, n0, n1; };
struct E2 { uint64_t hi36; uint32_t n[4]; };

vector<Leaf> lanes[8];

vector<E1> build_L1(int la, int lb, uint32_t target_lo18) {
    const auto &A = lanes[la];
    const auto &B = lanes[lb];

    vector<uint32_t> head(N + 1, 0);
    for (uint32_t i = 0; i < N; ++i) head[(A[i].lo36 & MASK18) + 1]++;
    for (uint32_t i = 1; i <= N; ++i) head[i] += head[i - 1];
    vector<uint32_t> pos = head;
    vector<Leaf> As(N);
    for (uint32_t i = 0; i < N; ++i) As[pos[A[i].lo36 & MASK18]++] = A[i];

    int nthreads = omp_get_max_threads();
    vector<vector<E1>> local_out(nthreads);
    #pragma omp parallel
    {
        int tid = omp_get_thread_num();
        auto &out = local_out[tid];
        out.reserve(N / nthreads + 1024);
        #pragma omp for schedule(static)
        for (uint32_t j = 0; j < N; ++j) {
            uint32_t b = (B[j].lo36 & MASK18) ^ target_lo18;
            for (uint32_t p = head[b]; p < head[b + 1]; ++p) {
                out.push_back({
                    As[p].hi36 ^ B[j].hi36,
                    uint32_t(((As[p].lo36 ^ B[j].lo36) >> 18) & MASK18),
                    As[p].n, B[j].n
                });
            }
        }
    }

    size_t total = 0;
    for (auto &v : local_out) total += v.size();
    vector<E1> res; res.reserve(total);
    for (auto &v : local_out) res.insert(res.end(), v.begin(), v.end());
    return res;
}

vector<E2> build_L2(int base, uint32_t c_lo18) {
    auto A = build_L1(base, base + 1, c_lo18);
    auto B = build_L1(base + 2, base + 3, c_lo18);

    vector<uint32_t> head(N + 1, 0);
    for (const auto &e : A) head[e.mid18 + 1]++;
    for (uint32_t i = 1; i <= N; ++i) head[i] += head[i - 1];
    vector<uint32_t> pos = head;
    vector<E1> As(A.size());
    for (const auto &e : A) As[pos[e.mid18]++] = e;

    int nthreads = omp_get_max_threads();
    vector<vector<E2>> local_out(nthreads);
    #pragma omp parallel
    {
        int tid = omp_get_thread_num();
        auto &out = local_out[tid];
        out.reserve(B.size() / nthreads + 1024);
        #pragma omp for schedule(static)
        for (size_t j = 0; j < B.size(); ++j) {
            uint32_t b = B[j].mid18;
            for (uint32_t p = head[b]; p < head[b + 1]; ++p) {
                E2 e;
                e.hi36 = As[p].hi36 ^ B[j].hi36;
                e.n[0] = As[p].n0; e.n[1] = As[p].n1;
                e.n[2] = B[j].n0;  e.n[3] = B[j].n1;
                out.push_back(e);
            }
        }
    }

    size_t total = 0;
    for (auto &v : local_out) total += v.size();
    vector<E2> res; res.reserve(total);
    for (auto &v : local_out) res.insert(res.end(), v.begin(), v.end());
    return res;
}

int main() {
    auto t0 = chrono::steady_clock::now();
    for (int l = 0; l < 8; ++l) {
        lanes[l].resize(N);
        #pragma omp parallel for schedule(static)
        for (uint32_t i = 0; i < N; ++i) {
            uint64_t hi36, lo36;
            sha256_lane(l, i, hi36, lo36);
            lanes[l][i] = {hi36, lo36, i};
        }
    }

    auto L2_right = build_L2(4, 0);
    sort(L2_right.begin(), L2_right.end(), [](const E2 &a, const E2 &b) {
        return a.hi36 < b.hi36;
    });

    for (uint32_t c = 0; c < 100; ++c) {
        auto L2_left = build_L2(0, c);
        for (const auto &l : L2_left) {
            auto it = lower_bound(L2_right.begin(), L2_right.end(), l.hi36,
                [](const E2 &a, uint64_t k) { return a.hi36 < k; });
            while (it != L2_right.end() && it->hi36 == l.hi36) {
                uint32_t nonces[8];
                for (int i = 0; i < 4; ++i) nonces[i] = l.n[i];
                for (int i = 0; i < 4; ++i) nonces[4 + i] = it->n[i];

                bool distinct = true;
                for (int i = 0; i < 8 && distinct; ++i)
                    for (int j = i + 1; j < 8; ++j)
                        if (nonces[i] == nonces[j]) distinct = false;

                if (distinct) {
                    uint64_t xhi = 0, xlo = 0;
                    for (int i = 0; i < 8; ++i) {
                        uint64_t hi36, lo36;
                        sha256_lane(i, nonces[i], hi36, lo36);
                        xhi ^= hi36; xlo ^= lo36;
                    }
                    if (xhi == 0 && xlo == 0) {
                        for (int i = 0; i < 8; ++i) {
                            if (i) cout << ",";
                            cout << hex << setw(5) << setfill('0') << nonces[i];
                        }
                        cout << "\n";
                        auto t2 = chrono::steady_clock::now();
                        cerr << "FOUND at c=" << c << " in " << chrono::duration<double>(t2 - t0).count() << "s!\n";
                        return 0;
                    }
                }
                ++it;
            }
        }
    }
    return 1;
}
```

## Verification

Precomputing all 8 lanes takes 0.41 seconds, and a valid solution is found at $c = 1$ in **1.16 seconds** total. Verifying in Python:

```python
import hashlib, struct

sol = "08b90,25cc2,324f4,0d868,1816a,0ad79,14cf1,33cd8"
nonces = [int(p, 16) for p in sol.split(",")]
assert len(nonces) == 8 and len(set(nonces)) == 8
assert all(0 <= n < 262144 for n in nonces)

xor_val = 0
for i, n in enumerate(nonces):
    msg = b"HP10|lane|" + bytes([i]) + struct.pack(">I", n)
    xor_val ^= int.from_bytes(hashlib.sha256(msg).digest()[:9], "big")

assert xor_val == 0
```

## Solution

```text
08b90,25cc2,324f4,0d868,1816a,0ad79,14cf1,33cd8
```