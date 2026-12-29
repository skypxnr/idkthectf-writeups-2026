# Ghost Machine

| Category | Points | Solved |
|---|---|---|
| Reverse Engineering | 500 | 26 Dec 2026 |

## Overview
`ghost` is an interpreter for a custom 64-bit VM, and `architecture.gvm` is the program that checks the flag. The flag is `idk{32 hex chars}`, loaded into two registers.

```mermaid
flowchart RL
T[Target registers] -->|undo ADD| E[undo 32 epochs] --> F[Flag]
```

## Annoying parts
- Opcodes are encrypted differently in every epoch.
- Register mapping reshuffles every epoch (16 logical onto 24 physical).
- The code modifies itself (a `NOP` turns into `XOR`).

## Solving it
Once disassembled, it's just 32 ARX quarter rounds, and ARX can be reversed. `solve_gvm.py` starts from the target values and walks backwards, using the checkpoint digests to confirm each epoch.

I ran the result through `./ghost` in WSL and got `accepted`.

## Flag

```
idk{e5c10859fcdd5a058a5bc9280b6461ac}
```
