# Square_and_Fair

| Category | Points | Solved |
|---|---|---|
| Crypto | 200 | 26 Dec 2026 |

## Identifying it
The title, the hint "The bigger, the better!" and digits inside words suggested a **6x6 Playfair** (a-z and 0-9).

## Steps
1. The first sentence matched the usual description of Playfair ("the playfair cipher is a method..."), which gave me a crib.
2. I ran simulated annealing on the key square, then fixed the row order until all 124 digraphs matched.
3. Re-encrypting my plaintext gave exactly the original ciphertext.

## Key square
```
s i x q u a
r e f o n m
b c d g h j
k l p t v w
y z 0 1 2 3
4 5 6 7 8 9
```
The keyword comes from "six square for num".

## Flag

```
idk{p14yf41r_mu5tv3_rea1ly_l0v3d_squ4r35_0c5620c8c785ad46a5b7f5}
```
