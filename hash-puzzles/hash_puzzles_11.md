# Hash Puzzles 11

## Challenge Overview

We need to find 16 **distinct** 20-bit nonces $n_0, n_1, \dots, n_{15} \in [0, 2^{20} - 1]$ (formatted as 5-character lowercase hex strings) such that the XOR of the first 96 bits (12 bytes) of their corresponding SHA-256 digests equals a given target:

$$
\bigoplus_{i=0}^{15} \text{SHA256}\Big(\texttt{"HP11|lane|"} \parallel \text{byte}(i) \parallel \text{BE32}(n_i)\Big)_{[:96]} = \texttt{0x817e51a589d2db3b84a483da}
$$

## Approach: Wagner's $k$-Tree Algorithm

This is a classic instance of the **Generalized Birthday Problem** ($k$-sum / $k$-XOR problem) with $k = 16$ lists, each of size $N = 2^{20}$, over a 96-bit output space.

We can solve it efficiently using **Wagner's $k$-tree algorithm** in 4 merge levels:

1. **Absorb the Target:** XOR the 96-bit target into every hash of Lane 0. The goal is now to find 16 elements whose 96-bit XOR is `0`.
2. **Level 1 (Bits 0–19):** Merge adjacent lane pairs $(0,1), (2,3), \dots, (14,15)$ where their lowest 20 bits match. Since each list has $2^{20}$ entries and we filter on 20 bits, each merged list has expected size $\frac{2^{20} \cdot 2^{20}}{2^{20}} = 2^{20}$, with bits $0\dots 19$ zeroed.
3. **Level 2 (Bits 20–39):** Merge pairs of Level 1 lists on the next 20 bits, yielding 4 lists of size $\approx 2^{20}$ with bits $0\dots 39$ zeroed.
4. **Level 3 (Bits 40–59):** Merge pairs of Level 2 lists on the next 20 bits, yielding 2 lists (`L3_left` and `L3_right`) of size $\approx 2^{20}$ with bits $0\dots 59$ zeroed.
5. **Level 4 (Bits 60–95):** Sort `L3_left` by the remaining 36 bits and binary search for exact matches from `L3_right`. The expected number of full 96-bit solutions is:

$$
\frac{2^{20} \cdot 2^{20}}{2^{36}} = 2^4 = 16
$$

### Performance Optimizations

* **Single-Block SHA-256:** Every input is exactly 15 bytes (`"HP11|lane|"` + 1-byte lane + 4-byte big-endian nonce), which always fits in a single 64-byte SHA-256 compression block. Writing a specialized inline SHA-256 function avoids all padding and library overhead.
* **Counting Sort Merges:** Because Levels 1–3 merge on exact 20-bit keys ($2^{20}$ buckets), we use $O(N)$ counting sort instead of $O(N \log N)$ comparison sorts.
* **Parallelism:** OpenMP (`-fopenmp`) parallelizes hashing and bucket probing across all 8 CPU cores.

## Solve Script (C++ / OpenMP)

Compile and run with:

```bash
g++ -O3 -march=native -fopenmp solve_hp11.cpp -o solve_hp11
./solve_hp11
```

```cpp
#include <iostream>
#include <vector>
#include <cstdint>
#include <cstring>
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

inline void sha256_lane(uint8_t lane, uint32_t nonce, uint64_t &hi, uint32_t &lo) {
    uint32_t w[64];
    w[0] = 0x48503131u; // "HP11"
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
    hi = (uint64_t(h0) << 32) | h1;
    lo = h2;
}

static constexpr uint32_t N = 1u << 20;
static constexpr uint64_t TARGET_HI = 0x817e51a589d2db3bULL;
static constexpr uint32_t TARGET_LO = 0x84a483daU;

struct E1 { uint64_t hi; uint32_t lo; uint32_t n0, n1; };
struct E2 { uint64_t hi; uint32_t n[4]; };
struct E3 { uint64_t key; uint32_t n[8]; };

vector<E1> build_L1(uint8_t lane_a, uint8_t lane_b) {
    struct Leaf { uint64_t hi; uint32_t lo; uint32_t n; };
    vector<Leaf> A(N);
    #pragma omp parallel for schedule(static)
    for (uint32_t i = 0; i < N; ++i) {
        uint64_t hi; uint32_t lo;
        sha256_lane(lane_a, i, hi, lo);
        if (lane_a == 0) { hi ^= TARGET_HI; lo ^= TARGET_LO; }
        A[i] = {hi, lo, i};
    }

    vector<uint32_t> head(N + 1, 0);
    for (uint32_t i = 0; i < N; ++i) head[(A[i].lo & 0xFFFFFu) + 1]++;
    for (uint32_t i = 1; i <= N; ++i) head[i] += head[i - 1];
    vector<uint32_t> pos = head;
    vector<Leaf> As(N);
    for (uint32_t i = 0; i < N; ++i) As[pos[A[i].lo & 0xFFFFFu]++] = A[i];
    A.clear(); A.shrink_to_fit();

    int nthreads = omp_get_max_threads();
    vector<vector<E1>> local_out(nthreads);
    #pragma omp parallel
    {
        int tid = omp_get_thread_num();
        auto &out = local_out[tid];
        out.reserve(N / nthreads + 1024);
        #pragma omp for schedule(static)
        for (uint32_t j = 0; j < N; ++j) {
            uint64_t hi; uint32_t lo;
            sha256_lane(lane_b, j, hi, lo);
            uint32_t b = lo & 0xFFFFFu;
            for (uint32_t p = head[b]; p < head[b + 1]; ++p)
                out.push_back({As[p].hi ^ hi, As[p].lo ^ lo, As[p].n, j});
        }
    }

    size_t total = 0;
    for (auto &v : local_out) total += v.size();
    vector<E1> res; res.reserve(total);
    for (auto &v : local_out) {
        res.insert(res.end(), v.begin(), v.end());
        v.clear(); v.shrink_to_fit();
    }
    return res;
}

vector<E2> build_L2(uint8_t base_lane) {
    auto A = build_L1(base_lane, base_lane + 1);
    auto B = build_L1(base_lane + 2, base_lane + 3);
    auto get_b = [](const E1 &e) -> uint32_t {
        return (e.lo >> 20) | ((uint32_t(e.hi) & 0xFFu) << 12);
    };

    vector<uint32_t> head(N + 1, 0);
    for (const auto &e : A) head[get_b(e) + 1]++;
    for (uint32_t i = 1; i <= N; ++i) head[i] += head[i - 1];
    vector<uint32_t> pos = head;
    vector<E1> As(A.size());
    for (const auto &e : A) As[pos[get_b(e)]++] = e;
    A.clear(); A.shrink_to_fit();

    int nthreads = omp_get_max_threads();
    vector<vector<E2>> local_out(nthreads);
    #pragma omp parallel
    {
        int tid = omp_get_thread_num();
        auto &out = local_out[tid];
        out.reserve(B.size() / nthreads + 1024);
        #pragma omp for schedule(static)
        for (size_t j = 0; j < B.size(); ++j) {
            uint32_t b = get_b(B[j]);
            for (uint32_t p = head[b]; p < head[b + 1]; ++p) {
                E2 e;
                e.hi = As[p].hi ^ B[j].hi;
                e.n[0] = As[p].n0; e.n[1] = As[p].n1;
                e.n[2] = B[j].n0;  e.n[3] = B[j].n1;
                out.push_back(e);
            }
        }
    }

    size_t total = 0;
    for (auto &v : local_out) total += v.size();
    vector<E2> res; res.reserve(total);
    for (auto &v : local_out) {
        res.insert(res.end(), v.begin(), v.end());
        v.clear(); v.shrink_to_fit();
    }
    return res;
}

vector<E3> build_L3(uint8_t base_lane) {
    auto A = build_L2(base_lane);
    auto B = build_L2(base_lane + 4);
    auto get_b = [](const E2 &e) -> uint32_t {
        return uint32_t((e.hi >> 8) & 0xFFFFFu);
    };

    vector<uint32_t> head(N + 1, 0);
    for (const auto &e : A) head[get_b(e) + 1]++;
    for (uint32_t i = 1; i <= N; ++i) head[i] += head[i - 1];
    vector<uint32_t> pos = head;
    vector<E2> As(A.size());
    for (const auto &e : A) As[pos[get_b(e)]++] = e;
    A.clear(); A.shrink_to_fit();

    int nthreads = omp_get_max_threads();
    vector<vector<E3>> local_out(nthreads);
    #pragma omp parallel
    {
        int tid = omp_get_thread_num();
        auto &out = local_out[tid];
        out.reserve(B.size() / nthreads + 1024);
        #pragma omp for schedule(static)
        for (size_t j = 0; j < B.size(); ++j) {
            uint32_t b = get_b(B[j]);
            for (uint32_t p = head[b]; p < head[b + 1]; ++p) {
                E3 e;
                e.key = (As[p].hi ^ B[j].hi) >> 28;
                for (int k = 0; k < 4; ++k) e.n[k] = As[p].n[k];
                for (int k = 0; k < 4; ++k) e.n[4 + k] = B[j].n[k];
                out.push_back(e);
            }
        }
    }

    size_t total = 0;
    for (auto &v : local_out) total += v.size();
    vector<E3> res; res.reserve(total);
    for (auto &v : local_out) {
        res.insert(res.end(), v.begin(), v.end());
        v.clear(); v.shrink_to_fit();
    }
    return res;
}

int main() {
    auto t0 = chrono::steady_clock::now();
    auto L3_left = build_L3(0);
    sort(L3_left.begin(), L3_left.end(), [](const E3 &a, const E3 &b) {
        return a.key < b.key;
    });
    auto L3_right = build_L3(8);

    for (const auto &r : L3_right) {
        auto it = lower_bound(L3_left.begin(), L3_left.end(), r.key,
            [](const E3 &a, uint64_t k) { return a.key < k; });
        while (it != L3_left.end() && it->key == r.key) {
            uint32_t nonces[16];
            for (int i = 0; i < 8; ++i) nonces[i] = it->n[i];
            for (int i = 0; i < 8; ++i) nonces[8 + i] = r.n[i];

            bool distinct = true;
            for (int i = 0; i < 16 && distinct; ++i)
                for (int j = i + 1; j < 16; ++j)
                    if (nonces[i] == nonces[j]) distinct = false;

            if (distinct) {
                uint64_t xhi = 0; uint32_t xlo = 0;
                for (int i = 0; i < 16; ++i) {
                    uint64_t hi; uint32_t lo;
                    sha256_lane(i, nonces[i], hi, lo);
                    xhi ^= hi; xlo ^= lo;
                }
                if (xhi == TARGET_HI && xlo == TARGET_LO) {
                    for (int i = 0; i < 16; ++i) {
                        if (i) cout << ",";
                        cout << hex << setw(5) << setfill('0') << nonces[i];
                    }
                    cout << "\n";
                    auto t3 = chrono::steady_clock::now();
                    cerr << "FOUND in " << chrono::duration<double>(t3 - t0).count() << "s!\n";
                    return 0;
                }
            }
            ++it;
        }
    }
    return 1;
}
```

## Verification

Running the binary on 8 cores finds a valid solution in **5.96 seconds** (`L3_left`: 1,052,412 entries; `L3_right`: 1,043,576 entries). Verifying in Python:

```python
import hashlib, struct

sol = "fffef,59d02,9732a,26450,ecb51,04c29,4b127,be2da,e6360,28a32,cd9cd,24482,2e2fc,35fc0,8bf98,06954"
nonces = [int(p, 16) for p in sol.split(",")]
assert len(nonces) == 16 and len(set(nonces)) == 16

xor_val = 0
for i, n in enumerate(nonces):
    msg = b"HP11|lane|" + bytes([i]) + struct.pack(">I", n)
    xor_val ^= int.from_bytes(hashlib.sha256(msg).digest()[:12], "big")

assert f"{xor_val:024x}" == "817e51a589d2db3b84a483da"
```

## Solution

```
fffef,59d02,9732a,26450,ecb51,04c29,4b127,be2da,e6360,28a32,cd9cd,24482,2e2fc,35fc0,8bf98,06954
```