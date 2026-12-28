# JPEG Quantization Seance

- **Points:** 300
- **Author:** zemi
- **Description:** *"The image previews cleanly, but its quantization tables have a second opinion."*

---

## Initial Inspection

Checking the challenge file (`input_file_0.png`, 2,953 bytes) reveals that despite its `.png` extension, it starts with the JPEG Start of Image (`SOI`) magic bytes `FF D8`:

```text
ffd8 ffdb 0043 00 6969696969696969...
```

Immediately following `SOI` is a Define Quantization Table (`DQT`, `0xFFDB`) marker with a length of `67` bytes (`0x0043`), table ID `0x00`, and 64 identical bytes (`0x69`, ASCII `'i'`).

---

## Analyzing the JPEG Structure

Parsing all JPEG markers in the file shows a highly unusual structure before the Start of Frame (`SOF0`, `0xFFC0`) header:

- **39 `DQT` (`0xFFDB`) markers**, each defining quantization table ID `0` with 64 identical bytes.
- **39 `DRI` (`0xFFDD`) markers** interleaved between them, each setting the restart interval to `8`.
- **`SOF0` (`0xFFC0`)**, **`SOS` (`0xFFDA`)**, and **`EOI` (`0xFFD9`)**.

Because every `DQT` segment targets the same table ID (`0`), standard JPEG decoders simply overwrite the previous table and render the image using the final one—allowing the image to preview cleanly while hiding data in the overridden tables.

Extracting the repeated byte value from each of the 39 `DQT` segments gives:

```python
[105, 13, 102, 29, 108, 25, 45, 67, 55, 104, 28, 40, 74, 38, 21, 102, 57, 78, 38, 23, 100, 20, 39, 85, 10, 104, 91, 47, 88, 107, 88, 54, 105, 26, 121, 77, 35, 80, 45]
```

---

## Decoding the Flag

The first value is `105` (`'i'`), which matches the start of the `idk{...}` flag format. Looking at the second value (`13`), XORing it with the first value yields:

$$105 \oplus 13 = 100 \text{ (\texttt{'d'})}$$

Applying this adjacent XOR chain across the entire sequence—keeping the first byte and computing `val[i] ^ val[i - 1]` for every subsequent byte—recovers the plaintext flag.

### Solve Script

```python
with open("input_file_0.png", "rb") as f:
    data = f.read()

i = 0
n = len(data)
dqt_vals = []

while i < n:
    if data[i] != 0xFF:
        i += 1
        continue
    marker = data[i + 1]
    if marker == 0xD8:  # SOI
        i += 2
    elif marker == 0xD9:  # EOI
        break
    elif marker == 0xDA:  # SOS
        length = int.from_bytes(data[i + 2 : i + 4], "big")
        j = i + 2 + length
        while j < n - 1:
            if data[j] == 0xFF and data[j + 1] != 0x00 and not (0xD0 <= data[j + 1] <= 0xD7):
                break
            j += 1
        i = j
    else:
        length = int.from_bytes(data[i + 2 : i + 4], "big")
        payload = data[i + 4 : i + 2 + length]
        if marker == 0xDB:  # DQT
            dqt_vals.append(payload[1])
        i += 2 + length

# Decode via adjacent XOR
flag_bytes = [dqt_vals[0]]
for idx in range(1, len(dqt_vals)):
    flag_bytes.append(dqt_vals[idx] ^ dqt_vals[idx - 1])

print(bytes(flag_bytes).decode())
```

---

## Flag

```text
idk{qu4nt_t4bl3s_wh1sp3r_b3tw33n_sc4ns}
```