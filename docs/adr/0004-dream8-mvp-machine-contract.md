# Dream-8 MVP machine contract

The prototype has ambiguous memory-mapped I/O, inconsistent reset and breakpoint behaviour, and convenience aliases that obscure the ISA. Dream-8 MVP therefore fixes an 8-bit data and 8-bit address machine with `$00–$DF` program/data RAM, `$E0–$EF` downward-growing stack, and a non-RAM-backed `$F0–$FF` I/O window; Program Images must fit in `$00–$DF`, and illegal opcodes or stack bounds violations enter a terminal `faulted` Run State. The prototype instruction repertoire is retained with one canonical mnemonic per instruction, 6502-style carry/borrow semantics, Z/C/N Condition Flags only, and Halt modelled as Run State; teaching programs are source-compatible, while opcode bytes and buggy edge-case behaviour may change.

## Considered Options

- Preserving binary and bug-for-bug compatibility with the prototype.
- Using a larger address space for Dream-8.
- Keeping a separate “reset processor while preserving RAM” action.

## Consequences

All prototype samples, lessons, and tests must be ported to the canonical mnemonic set and corrected semantics. The exact ISA table, encodings, and flag effects live in the Architecture Definition and drive the generated ISA Reference and conformance tests.
