# Bad Ledger

Category: Programming

## Challenge

Veyron Industrial Systems recovered a damaged accounting export. Some records are malformed, some have invalid checksums, and some transaction IDs repeat. The task is to rebuild account balances using only accepted records.

Input: a count `N`, then `N` lines in the format `ID|ACCOUNT|AMOUNT|CHECK`.

A record is accepted only if all of these hold:

1. `ID` matches `[A-Z0-9]{1,12}`.
2. `ACCOUNT` matches `[a-z][a-z0-9_]{0,15}`.
3. `AMOUNT` is a canonical signed integer: no leading `+`, and no leading zeroes except for `0` itself.
4. `AMOUNT` is between -1,000,000 and 1,000,000 inclusive.
5. `CHECK` is a canonical non-negative integer.
6. `CHECK` equals the sum of the ASCII byte values of `ID:ACCOUNT:AMOUNT`, modulo 997.

An ID counts as used only when its record is accepted, and a later record with a used ID is ignored. The output is one `ACCOUNT BALANCE` line per account with at least one accepted record, sorted lexicographically, including accounts whose balance ends at zero. If nothing is accepted, print nothing.

Limits: `1 <= N <= 100000`, and each line is at most 128 bytes.

Sample:

```
3
TX1|alice|125|2
TX2|bob|-50|791
TX3|alice|75|957
```

```
alice 200
bob -50
```

## Approach

This is a strict-validation problem. The algorithm is simple, and almost all of the difficulty is in following the rules exactly. Process records in input order and keep two structures:

- `used_ids`: the set of IDs from accepted records.
- `balances`: a dictionary from account to running total.

For each line:

1. Split on `|` and require exactly 4 fields.
2. Skip it if the ID is already in `used_ids`.
3. Check every field against its pattern, using a full match, not a partial one.
4. Check that `AMOUNT` is in range.
5. Compute the checksum and compare it with `CHECK`.
6. Only now add the ID to `used_ids` and add the amount to the account.

At the end, sort the accounts and print them.

## Details that decide the problem

**Canonical numbers.** The pattern `0|-?[1-9][0-9]*` accepts `0`, `5` and `-5`, and rejects `+5`, `007` and `-0`. The checksum field uses `0|[1-9][0-9]*`, so `0123` is rejected even if its value is right. Python's `int()` would accept all of those, which is why a regex is used first.

**Checksum on the raw text.** The checksum covers the exact text `ID:ACCOUNT:AMOUNT`, with `AMOUNT` as written. Re-formatting the integer first would change the result for any non-canonical input, so the original string is used.

**A rejected record never uses its ID.** The ID is added to `used_ids` only after every check passes. A malformed or bad-checksum record therefore cannot block a later valid record with the same ID.

**Duplicates are checked against accepted IDs only.** Two valid records with the same ID: the first counts and the second is ignored, even if the second has a different account or amount.

**Zero balances are printed.** An account that nets to zero still appears, because it had at least one accepted transaction.

**Exact line handling.** Spaces are significant, so a field with a stray space fails its pattern. Lines must also be split only on the newline character. See the next section.

## A pitfall: `splitlines()`

A tempting way to read the input is `sys.stdin.read().splitlines()`. It handles `\n` and `\r\n`, but it also splits on form feed, vertical tab, the file, group and record separators, and several Unicode line boundaries. A corrupted record containing one of those characters would be cut into two lines. Every later record then shifts by one line, and since only the first `N` lines are read, the last record is silently dropped.

A quick test shows the difference. With a record `B2|x|<form feed>9|1` between two valid records, the `splitlines()` version loses the third record and prints `x 5`, while splitting on `\n` only gives the correct `x 7`.

The fix is to read bytes and split on `b"\n"`, removing one trailing `\r` per line. Working on bytes also makes the ASCII requirements automatic, because non-ASCII bytes can never match the patterns, and the checksum becomes a plain `sum()` over bytes.

## Solution

```python
import re
import sys

ID_RE = re.compile(rb"[A-Z0-9]{1,12}")
ACCOUNT_RE = re.compile(rb"[a-z][a-z0-9_]{0,15}")
AMOUNT_RE = re.compile(rb"0|-?[1-9][0-9]*")
CHECK_RE = re.compile(rb"0|[1-9][0-9]*")


def solve() -> None:
    lines = sys.stdin.buffer.read().split(b"\n")
    n = int(lines[0])
    used_ids = set()
    balances = {}

    for line in lines[1 : n + 1]:
        if line.endswith(b"\r"):
            line = line[:-1]
        parts = line.split(b"|")
        if len(parts) != 4:
            continue
        tx_id, account, amount_b, check_b = parts
        if tx_id in used_ids:
            continue
        if not (ID_RE.fullmatch(tx_id) and ACCOUNT_RE.fullmatch(account)
                and AMOUNT_RE.fullmatch(amount_b) and CHECK_RE.fullmatch(check_b)):
            continue
        amount = int(amount_b)
        if not -1_000_000 <= amount <= 1_000_000:
            continue
        payload = tx_id + b":" + account + b":" + amount_b
        if int(check_b) != sum(payload) % 997:
            continue
        used_ids.add(tx_id)
        acct = account.decode()
        balances[acct] = balances.get(acct, 0) + amount

    out = [f"{a} {balances[a]}" for a in sorted(balances)]
    if out:
        sys.stdout.write("\n".join(out) + "\n")


solve()
```

## Testing

The sample checksums check out: `TX1:alice:125` gives 2, `TX2:bob:-50` gives 791 and `TX3:alice:75` gives 957, all modulo 997.

I ran the solution on these cases:

| Case | Expected | Result |
| --- | --- | --- |
| Sample input | `alice 200`, `bob -50` | Pass |
| Same sample with `\r\n` line endings | Same output | Pass |
| `-0`, `+5` and `007` as amounts | Rejected | Pass |
| Amount of 1,000,001 | Rejected | Pass |
| Amount of -1,000,000 | Accepted | Pass |
| Amount `0` | Accepted, account printed with 0 | Pass |
| Checksum written as `0123` | Rejected | Pass |
| Correct record with a bad checksum, then the same ID with a good one | Second one accepted | Pass |
| Valid ID reused after an accepted record | Second one ignored | Pass |
| Form feed inside a record | Later records still counted | Pass |

On a random file of 100,000 records it finished in about 0.14 seconds, and its output matched the `splitlines()` version on input with no unusual characters.

## Complexity

- Time: O(N * L + U log U), where L is at most 128 bytes and U is the number of distinct accounts.
- Space: O(N) for the accepted IDs and balances.

## Takeaways

- With rules this detailed, write one check per rule and test each edge: `-0`, `+`, leading zeroes, the range limits, and leading-zero checksums.
- Mark an ID as used only after the whole record passes.
- Use full-match patterns, since a partial match would accept garbage around a good field.
- Split input on `\n` only when the format is line-based and the data may be corrupt. `splitlines()` can change the line count.
- Checksums should be computed on the original text, not on a re-formatted value.
