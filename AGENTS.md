# AGENTS.md

## Product and language

Neumann is an educational computer-architecture laboratory. **Dream-8** is its first supported **Architecture**.

Use the canonical vocabulary in [GLOSSARY.md](GLOSSARY.md) in code, docs, UI copy, and issues. Read the relevant ADR in [docs/adr](docs/adr) before changing the Architecture Definition DSL, stack, execution model, or Dream-8 machine contract.

## Source of truth

- Specification: [issue #1 — Neumann MVP with Dream-8 Architecture Module](https://github.com/dylangleason/neumann/issues/1).
- Work is split into sub-issues #2–#23 with native dependency edges. Work on an unblocked sub-issue whose dependencies are complete, keep changes scoped to it, and leave the parent spec issue open.
- The prototype (`index.html`, `app.js`, `dream8-engine.js`, `test-engine.js`, `README.md`) is behavioural and content reference. Rebuild in the target stack, port accepted teaching content at source level, and choose new internal structure and DOM freely.

## Architecture guardrails

- Stack: ClojureScript, `shadow-cljs`, Reagent, and `re-frame`, producing a static frontend. Keep the pure Machine runtime and session orchestration outside `app-db`; the UI reads snapshots/subscriptions and never mutates Machine state.
- The **Architecture Definition** is data-first and single-source: compile-time ClojureScript macros expand to validated plain data, and one definition drives execution, Assembler, Disassembler, ISA Reference, Machine View topology, and conformance checks.
- Execute instructions through the generic Micro-operation interpreter whose Instruction Definitions are guarded control-flow graphs of Clock Cycles. Every observable Machine state change must appear in the Micro-operation Trace.
- Keep host-code escape hatches to device read/write hooks and registered arithmetic primitives. Dynamic architecture plugin loading is deferred beyond MVP.
- Follow ADR 0003 for execution and ADR 0004 for the Dream-8 machine contract (8-bit 256-byte Address Space, non-RAM I/O window, canonical mnemonics, Z/C/N Carry semantics, terminal `halted`/`faulted`, atomic Assemble & Load, fresh-Machine Restart, persistent Input Switches).
- Protect the **Architecture Module** extension seam. Keep shared code architecture-neutral and exercise a minimal second test Architecture through the conformance suite; MOS-6502 itself is out of MVP scope.

## Testing seams

- Primary internal seam: the **Architecture Module** contract for Machine, Assembler, Disassembler, ISA Reference, topology metadata, Lesson Goal evaluation, and conformance tests.
- Outer boundary: Playwright against the rendered browser application for learner flows, persistence, keyboard, and accessibility.
- Test observable behaviour, not private helpers or DOM structure. Avoid adding component-level seams.

## Current design gate

Machine View and Program Workspace visual/layout decisions wait for the mock-up evaluation in sub-issue #3. Headless Architecture Definition, Machine, Assembler, and conformance work may proceed in parallel; production view/workspace implementation follows the recorded mock-up decision.

Accessibility is a first-class requirement: target WCAG 2.2 AA for non-graph UI, keyboard operability, reduced motion, colourblind-safe encoding, and an equivalent textual/tabular Machine View.

## Environment

`shadow-cljs` requires a JVM for development and builds; Node alone is insufficient. Set up a JDK before running the ClojureScript toolchain.
