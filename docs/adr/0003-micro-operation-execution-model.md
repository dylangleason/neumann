# Micro-operation execution and trace model

Learners need to see data move between registers, buses, memory, and devices, and a future MOS-6502 must reproduce cycle-accurate bus and timing behaviour. Each Architecture Definition declares **Instruction Cycles** as control-flow graphs of **Clock Cycles** with guarded transitions, each **Clock Cycle** holding ordered typed **Micro-operations**; the resulting trace is the single source of truth for cycle counts, visualization, breakpoints, and reversible step-back through recorded state deltas. Dream-8 declares one Micro-operation per Clock Cycle and FETCH/DECODE/EXECUTE phases, while an architecture such as the 6502 may pack several internal Micro-operations and at most one bus access into a bus cycle.

## Considered Options

- Stepping only by whole instructions.
- Coarse FETCH/DECODE/EXECUTE phases with separate per-opcode cycle metadata.
- Enforcing one Micro-operation per Clock Cycle across all architectures.

## Consequences

Every observable Machine change must pass through a recorded Micro-operation, and no UI code may mutate Machine state directly. The Machine model includes faults and an event queue for interrupts even though Dream-8 declares no interrupts in MVP.
