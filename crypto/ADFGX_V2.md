# Writeup: ADFGVX Cipher (Record-Breaking 3 Months / 26 Hours)

## Challenge Overview
- **Prompt:** *"We got an update in a record breaking 3 months! Unfortunately, it got broken in another record breaking 26 hours. find the flag"*
- **Provided File:** `ciphertext.txt`
- **Flag:** `idk{d1d_y0u_501v3_7h1s_f45t3r_7h4n_th3_fr3nch?_20f57c21df8fc6df}`

---

## 1. Cipher Identification
The flavor text directly references the **ADFGVX cipher** used by the Imperial German Army in World War I:
- **ADFGX** was introduced on 1 March 1918 and upgraded to **ADFGVX** three months later on 1 June 1918 (expanding the $5 \times 5$ Polybius square to $6 \times 6$ to support digits `0–9`).
- French cryptanalyst **Georges Painvin** famously broke the upgraded cipher in roughly 26 hours.

Inspecting `ciphertext.txt` confirms this immediately:
1. Every alphabetic character belongs to the 6-letter set $\{a, d, f, g, v, x\}$.
2. There are exactly $3{,}018$ cipher letters, representing $1{,}509$ plaintext characters.
3. Word boundaries, punctuation (commas, periods, parentheses, apostrophes), and the flag wrapper `dfaafg{...}` are preserved in-place, and every word has an even number of cipher letters.

---

## 2. Cryptanalysis Strategy

An ADFGVX cipher consists of two stages:
1. **Fractionation (Substitution):** Each plaintext character is mapped to a 2-letter coordinate pair $(R, C) \in \{a, d, f, g, v, x\}^2$ using a secret $6 \times 6$ Polybius square.
2. **Columnar Transposition:** The resulting stream of $3{,}018$ coordinates is written row-by-row into a grid of width $K$ (the transposition key length) and read out column-by-column in a secret permutation order.

### Step 1: Recovering the Transposition Key Length ($K$)
In English text encoded via a $6 \times 6$ Polybius square, the 26 letters occupy the top ~4.3 rows while digits occupy the bottom rows. Consequently, **row coordinates ($R$) and column coordinates ($C$) have sharply different letter distributions**:
- Row coordinates ($R$) are heavily skewed toward `a` and `f`.
- Column coordinates ($C$) are heavily skewed toward `g`, `v`, and `x`.

When the fractionated stream is written into a matrix of width $K$:
- If $K$ is **even**, every column contains purely $R$ coordinates or purely $C$ coordinates.
- If $K$ is **odd**, every column alternates $(R, C, R, C, \dots)$ or $(C, R, C, R, \dots)$, and the parity flips cleanly at column boundaries.

Computing the log-likelihood ratio (LLR) of each character being a row vs. column coordinate and running dynamic programming over all odd $K \in [3, 45]$ yields a single sharp global maximum at:
$$K = 23$$

Since $3{,}018 = 23 \times 131 + 5$, the transposition grid consists of:
- **5 long columns** of length $132$ (original matrix columns $0, 1, 2, 3, 4$)
- **18 short columns** of length $131$ (original matrix columns $5, 6, \dots, 22$)

Because $K = 23$ is odd, the starting parity of each matrix column is fixed:
- **Long, $R$-start (3 cols):** matrix columns `0, 2, 4`
- **Long, $C$-start (2 cols):** matrix columns `1, 3`
- **Short, $R$-start (9 cols):** matrix columns `6, 8, 10, 12, 14, 16, 18, 20, 22`
- **Short, $C$-start (9 cols):** matrix columns `5, 7, 9, 11, 13, 15, 17, 19, 21`

---

### Step 2: Pinning Down the 5 Long Columns
A subtle trap in columnar transposition is that shifting a long column within a run of same-parity columns barely changes the parity LLR score—dozens of placements tie at the maximum parity score (`1018.03`) out of $2{,}635$ valid placements.

To break this tie, we use the **rare row coordinates `v` and `x`** (which correspond to digits in the bottom rows of the $6 \times 6$ square) as row anchors. From the preserved punctuation and word lengths in `ciphertext.txt`, we can spot exact digit locations:
- **Rows 14–15:** a `4-4` hyphenated year range (`1914-1918` / `1891-1977`)
- **Row 48:** a `1-4-4` date (`1 june 1918`)
- **Rows 60–61:** a 10-character digit string at the end of paragraph 2 (`0123456789`)
- **Rows 129–131:** the 16-character hex suffix of the flag

Ranking all $2{,}635$ valid 5-long placements by how many `v`/`x` row coordinates align on those exact rows narrows the search to the top candidates, with the true placement cleanly separating from the rest:
$$\text{longs} = (0, 2, 7, 16, 18)$$

---

### Step 3: Recovering the Column Permutation via Simulated Annealing
For each top `longs` candidate, we run simulated annealing over valid parity-preserving column permutations, maximizing a combined objective:
$$\text{Score} = \text{IoC}_{\text{unigram}} + 5.0 \cdot \text{IoC}_{\text{digram}} + 3.0 \cdot \text{IoC}_{\text{short-words}} + \text{CribBonus}$$
where:
- **Unigram IoC** locks adjacent $(R, C)$ pairs together (jumping from $\sim 0.041$ to $\sim 0.058+$ when aligned).
- **Digram IoC** locks column-to-column chaining.
- **Short-word IoC** locks full row alignment across 1–4 letter words.
- **Soft crib bonuses** reward expected structural patterns (`a, d, f, g, v, and x` in paragraph 4 and repeating digits in the dates).

Polishing the top candidate converges sharply (`score = 0.22290`, `u_ioc = 0.0580`, `36` unique bigrams) to the exact column permutation (mapping matrix columns `0..22` to ciphertext columns):
```python
perm = [0, 18, 16, 7, 2, 12, 9, 11, 13, 20, 21, 5, 8, 1, 6, 10, 3, 22, 17, 14, 19, 15, 4]
```

---

### Step 4: Solving the $6 \times 6$ Polybius Square
Once the transposition is inverted, the remaining cipher is a simple monoalphabetic substitution over 36 symbols. Using standard frequency analysis and cribs (`the adfgvx cipher`, `1891-1977`, `0123456789`, `a, d, f, g, v, and x`, `idk{...}`), we recover the complete $6 \times 6$ Polybius square (built from the keyword `idontkw...` followed by the remaining alphabet and digits `9876543210` in descending order):

| | **A** | **D** | **F** | **G** | **V** | **X** |
|---|---|---|---|---|---|---|
| **A** | `i` | `d` | `o` | `n` | `t` | `k` |
| **D** | `w` | `h` | `c` | `a` | `l` | `p` |
| **F** | `b` | `e` | `u` | `s` | `f` | `g` |
| **G** | `j` | `m` | `q` | `r` | `v` | `x` |
| **V** | `y` | `z` | `9` | `8` | `7` | `6` |
| **X** | `5` | `4` | `3` | `2` | `1` | `0` |

---

## 3. Decoded Plaintext & Flag

> the adfgvx cipher was a military encryption system employed by the imperial german army in 1918 to protect communications transmitted by radio. its development is credited to lieutenant fritz nebel (1891-1977), an officer in the german signal corps. officially designated geheimschrift der funker 1918 (gedefu 18), the system was intended to accommodate the communication requirements of mobile military forces while maintaining a high degree of security.
>
> the encryption method underwent two stages of development. its initial version, known as adfgx, entered service on the western front on 1 march 1918. an expanded version, adfgvx, was subsequently introduced on 1 june 1918 for operations on both the eastern and western fronts. unlike its predecessor, the expanded cipher could accommodate all 26 letters of the alphabet as well as the digits 0123456789.
>
> the system employed a combination of substitution and rearrangement, incorporating a modified polybius square followed by columnar transposition. this construction classified it as a fractionating transposition cipher capable of being operated without specialized machinery.
>
> all encrypted messages consisted exclusively of six characters: a, d, f, g, v, and x, from which the system derived its name. these characters possessed readily distinguishable morse code sequences, minimizing the likelihood of errors during radio communication.
>
> compared with conventional trench codes, nebel's system offered greater operational flexibility. german military personnel placed considerable confidence in its security, believing that encrypted communications could not be deciphered by opposing forces. unfortunately, the germans thought wrong, which is why you know the all lowercase flag is idk{d1d_y0u_501v3_7h1s_f45t3r_7h4n_th3_fr3nch?_20f57c21df8fc6df}

**Flag:** `idk{d1d_y0u_501v3_7h1s_f45t3r_7h4n_th3_fr3nch?_20f57c21df8fc6df}`