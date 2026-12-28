# Writeup: Three Leaks Are Enough (Homogeneous Multivariate Elimination)

## Challenge Overview
- **Prompt:** *"Håstad needs several ciphertexts, and Bleichenbacher needs a million queries. Everywhere I search, three leaks are not enough. Can you prove that they are?"*
- **Provided Files:** `generate.py`, `output.txt`
- **Flag:** `idk{7h3S3_tHR33_L3ak5_4rE_En0u6h!?_385690a87949f27c407b51827a9e}`

---

## 1. Problem Analysis
In `generate.py`:
- The flag is padded to 128 bytes and converted to a 1024-bit integer $x$.
- Two random 1024-bit integers $y, z$ are generated.
- A standard 2048-bit RSA modulus $N = pq$ is generated, and we are given $\text{ciphertext} \equiv x^{65537} \pmod N$ (which serves as an oracle to verify candidate values of $x$).
- Nine random 64-bit coefficients $a, b, c, d, e, f, g, h, i$ and a 1025-bit prime $M$ (`modulus`) are generated.
- We are given three modular equations over $\mathbb{F}_M$:
$$\begin{aligned}
L_1 &\equiv a x^4 + b y^4 + c x^3 y \pmod M \\
L_2 &\equiv d x^3 + e y^3 + f x^2 z \pmod M \\
L_3 &\equiv g z^2 + h x y + i y^2 \pmod M
\end{aligned}$$

Since $x < 2^{1024} < M$, recovering $x \bmod M$ directly recovers the exact integer $x$ and therefore the flag.

---

## 2. Algebraic Elimination

The key structural observation is that **the left-hand side of every leak is homogeneous in $(x, y, z)$**:
- $L_1$ has total degree $4$.
- $L_2$ has total degree $3$.
- $L_3$ has total degree $2$.

This allows us to eliminate $y$, $z$, and $x$ completely into a single univariate polynomial over $\mathbb{F}_M$.

### Step 1: Parametrize $y$ via $t = y / x \pmod M$
Substitute $y = t x$ into the first leak:
$$x^4 (a + b t^4 + c t) \equiv L_1 \pmod M$$
Defining $D(t) = a + c t + b t^4$, we obtain an explicit rational expression for $x^4$:
$$x^4 \equiv P(t) = \frac{L_1}{D(t)} \pmod M$$

### Step 2: Eliminate $z$ using $L_2$ and $L_3$
From the second leak (substituting $y = t x$):
$$f x^2 z \equiv L_2 - x^3(d + e t^3) \pmod M$$

Multiply the third leak by $f^2 x^4$:
$$g (f x^2 z)^2 + f^2 x^6 (h t + i t^2) \equiv f^2 L_3 x^4 \pmod M$$

Substituting $f x^2 z$ eliminates $z$ completely:
$$g \bigl(L_2 - x^3(d + e t^3)\bigr)^2 + f^2 x^6 (h t + i t^2) \equiv f^2 L_3 x^4 \pmod M$$

Expanding and grouping by powers of $x^3$ (and replacing $x^4$ with $P(t)$) yields a quadratic in $x^3$:
$$A(t) x^6 + B(t) x^3 + C(t) \equiv 0 \pmod M$$
where:
$$\begin{aligned}
A(t) &= g(d + e t^3)^2 + f^2(h t + i t^2) & (\deg 6) \\
B(t) &= -2 g L_2 (d + e t^3) & (\deg 3) \\
C(t) &= g L_2^2 - f^2 L_3 P(t) = \frac{C_n(t)}{D(t)} & (\deg C_n = 4)
\end{aligned}$$
with $C_n(t) = g L_2^2 D(t) - f^2 L_3 L_1$.

### Step 3: Eliminate $x$ into a Degree-24 Polynomial in $t$
Isolate the $B(t) x^3$ term and square both sides:
$$\bigl(A(t) x^6 + C(t)\bigr)^2 \equiv B(t)^2 x^6 \pmod M$$
$$A(t)^2 x^{12} + C(t)^2 \equiv \bigl(B(t)^2 - 2 A(t) C(t)\bigr) x^6 \pmod M$$

Now introduce $w = x^2$. Since $x^4 = P(t)$, we have $x^{12} = P(t)^3$ and $x^6 = P(t) w$:
$$A(t)^2 P(t)^3 + C(t)^2 \equiv \bigl(B(t)^2 - 2 A(t) C(t)\bigr) P(t) w \pmod M$$

Square both sides once more and replace $w^2$ with $x^4 = P(t)$:
$$\bigl(A(t)^2 P(t)^3 + C(t)^2\bigr)^2 \equiv \bigl(B(t)^2 - 2 A(t) C(t)\bigr)^2 P(t)^3 \pmod M$$

Clearing the common denominator $D(t)^6$ (using $P(t) = L_1 / D(t)$ and $C(t) = C_n(t) / D(t)$) produces a **degree-24 univariate polynomial** in $t$ over $\mathbb{F}_M$:
$$F(t) = \bigl(A(t)^2 L_1^3 + C_n(t)^2 D(t)\bigr)^2 - \bigl(B(t)^2 D(t) - 2 A(t) C_n(t)\bigr)^2 L_1^3 D(t) \equiv 0 \pmod M$$

---

## 3. Root Finding & Flag Recovery

1. **Univariate Root Finding:** Using Cantor-Zassenhaus over $\mathbb{F}_M$ (computing $\gcd(F(t), t^M - t \bmod F(t))$ and splitting via random shifts), we find all roots of $F(t) \equiv 0 \pmod M$. This yields **3 roots** in $\mathbb{F}_M$.
2. **Back-Substitution for $x$:** For each root $t$:
   - Compute $P = L_1 / D(t) \pmod M$.
   - Compute $w = x^2$ linearly from:
     $$w \equiv \frac{A(t)^2 P^3 + C(t)^2}{(B(t)^2 - 2 A(t) C(t)) P} \pmod M$$
   - Compute $x^3$ linearly from:
     $$x^3 \equiv \frac{-(A(t) P w + C(t))}{B(t)} \pmod M$$
   - Recover $x$ directly via:
     $$x \equiv \frac{x^3}{w} \pmod M$$
3. **RSA Verification:** Check $x^{65537} \equiv \text{ciphertext} \pmod N$. Exactly one root satisfies the RSA relation. Converting that $x$ to 128 big-endian bytes reveals the flag.

**Flag:** `idk{7h3S3_tHR33_L3ak5_4rE_En0u6h!?_385690a87949f27c407b51827a9e}`