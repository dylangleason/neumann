# Architecture Definition DSL as single source of truth

Dream-8 is the first of several architectures, with MOS-6502 as a later target, and keeping its simulator, assembler, disassembler, ISA Reference, graph topology, and tests in separate hand-written layers would let them drift apart. Each **Architecture Definition** is therefore written in ClojureScript using macros that expand at compile time into validated plain data compiled into the bundle; a generic micro-operation interpreter executes it, and the assembler, ISA Reference, topology, and conformance checks are derived from the same definition. Host code is limited to device read/write hooks and registered arithmetic primitives, and dynamic architecture plugin loading is deferred beyond MVP.

## Considered Options

- Hand-written per-architecture modules for machine, assembler, and UI metadata.
- External EDN architecture files loaded at runtime.
- Arbitrary compiled Clojure functions for each instruction body.

## Consequences

The DSL must express guarded per-instruction control flow, multiple address spaces, bus ports, devices, faults, and interrupt events from the start. Architecture changes require recompilation rather than runtime loading.
