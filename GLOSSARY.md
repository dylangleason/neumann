# Neumann

An educational environment for learning computer organization and assembly programming through definable, inspectable computer architectures and runnable machines.

## Application

**Neumann**:
The educational application for defining, inspecting, and running computer **Architectures** through their **Architecture Modules**.
_Avoid_: Neumann-8 (when the application is meant), Dream-8 (when the application is meant)

## Machine model

**Architecture**:
A complete simulated computer: its **ISA** together with its **Machine Organization**.
_Avoid_: machine definition, platform, model, CPU (when the whole computer is meant)

**Instruction Set Architecture (ISA)**:
The programmer-visible contract of an **Architecture**: its **Instruction Definitions**, registers, **Addressing Modes**, **Condition Flags**, and interrupt model.
_Avoid_: architecture, instruction set (when the full programmer-visible contract is meant)

**Machine Organization**:
The part of an **Architecture** beyond its **ISA**: its **Address Spaces**, **Memory Regions**, **I/O Devices**, **Buses**, and micro-operation timing.
_Avoid_: platform, implementation, hardware configuration

**Dream-8**:
The first **Architecture** in **Neumann**: a simple 8-bit von Neumann teaching computer.
_Avoid_: Neumann-8, Dream8, model (when the Architecture is meant)

**Architecture Definition**:
The authoritative statement of an **Architecture**, its presentation topology, and its conformance rules; the single source for its execution semantics, **Assembler**, **Disassembler**, **ISA Reference**, **Machine View**, and conformance checks.
_Avoid_: architecture spec, plugin, config

**Architecture Module**:
The packaged bundle of an **Architecture Definition**, its derived tooling and reference content, and its hand-authored lessons and samples.
_Avoid_: architecture plugin, machine implementation

**Machine**:
A runnable instance of an **Architecture**, including its **Processor**, memory, and **I/O Devices**.
_Avoid_: CPU, emulator, simulator (when the runnable state is meant)

**Processor**:
The executing subsystem of a **Machine**, containing its registers, ALU, **Condition Flags**, and control unit.
_Avoid_: CPU, machine, chip (when the whole computer is meant)

**Address Space**:
A numbered range of addresses that a **Machine** can access through its **Buses**.
_Avoid_: memory (when the full range, including I/O, is meant)

**Memory Region**:
A named range within an **Address Space** with a defined role and access rules, such as program/data memory, stack, or an **I/O Window**.
_Avoid_: segment, bank

**I/O Window**:
A **Memory Region** whose addresses are handled by **I/O Devices** rather than ordinary memory.
_Avoid_: I/O memory, port range

**I/O Port**:
An address in an **Address Space** whose reads and writes are handled by an **I/O Device**.
_Avoid_: port (unqualified), register (when a device address is meant)

**Bus**:
A shared transfer path connecting the **Processor**, memory, and **I/O Devices**.
_Avoid_: wire, edge (when the shared transfer path is meant)

**Bus Access**:
A **Micro-operation** that reads from or writes to an **Address Space** over a **Bus**.
_Avoid_: memory access (when an I/O access is included), transfer

**Machine View**:
The live visual representation of the active **Machine**'s functional units, shared **Buses**, current state, and **Micro-operation** transfers, organized by its **Architecture**.
_Avoid_: Architecture View, architecture graph, hardware graph, block diagram

## Execution

**Instruction Definition**:
One operation in an **ISA** with a unique mnemonic/addressing-mode form, encoding, and micro-operation graph, such as `LDA #imm`.
_Avoid_: instruction (unqualified when the definition is meant), opcode (when the whole definition is meant)

**Instruction Instance**:
One occurrence of an **Instruction Definition** in a **Program Image**, at a specific address with a resolved operand; the unit fetched and executed by an **Instruction Cycle**.
_Avoid_: instruction (unqualified when the occurrence is meant)

**Opcode**:
The byte that identifies an **Instruction Definition** to the **Processor**, excluding any operand bytes.
_Avoid_: instruction, code

**Operand**:
The resolved value or address associated with an **Instruction Instance**, encoded after its opcode when the **Addressing Mode** requires one.
_Avoid_: argument, parameter

**Addressing Mode**:
The form in which an **Instruction Definition** takes its **Operand**, such as immediate, direct, indirect, implied, or register.
_Avoid_: mode (unqualified), addressing

**Instruction Cycle**:
The complete execution of one **Instruction Instance**, from the first micro-operation of its fetch to its last, spanning one or more **Clock Cycles**, unless terminated early by a **Machine Fault**.
_Avoid_: cycle (unqualified)

**Clock Cycle**:
One tick of the machine clock, containing an ordered sequence of **Micro-operations**.
_Avoid_: micro-step, step (when a clock tick is meant)

**Micro-operation**:
One atomic architectural action, such as a register transfer, **Bus Access**, ALU computation, or flag update.
_Avoid_: micro-step, signal, cycle

**Phase**:
A named stage of an **Instruction Cycle** that groups **Clock Cycles**; Dream-8 uses FETCH, DECODE, and EXECUTE.
_Avoid_: step, micro-phase

**Micro-operation Trace**:
The ordered record of executed **Micro-operations**, their **Clock Cycles** and **Phases**, and any **Machine Fault**, used for visualization, **Lesson Goals**, and step-back.
_Avoid_: trace (unqualified), log, history

**Run State**:
Whether a **Machine** is ready, running, paused, halted, or faulted. Ready, running, and paused are non-terminal clock-control states; halted and faulted are terminal.
_Avoid_: status flag, H flag

**Pause Reason**:
The cause of a non-terminal pause in a **Machine**: `user`, `step`, or **Breakpoint**.
_Avoid_: stop reason, status (when the pause cause is meant)

**Machine Fault**:
A terminal condition in which a **Machine** enters the `faulted` **Run State** because an instruction could not complete correctly, such as an illegal **Opcode** or a stack bounds violation.
_Avoid_: error, halt (when a fault is meant)

**Condition Flags**:
The **Processor** bits Z (zero), C (carry/no-borrow), and N (negative) that record data-operation outcomes and control conditional branches; C is 1 for an addition carry, no-borrow on subtraction or comparison, or the bit shifted out.
_Avoid_: status flags (when including halt state), H flag

**Breakpoint**:
A saved pause point at a **Machine** address that stops automatic execution immediately before fetching the **Instruction Instance** at that address.
_Avoid_: stop point, watchpoint

**Source-linked Breakpoint**:
A **Breakpoint** associated with a source line that remaps to that line's address when the **Source Program** is reassembled.
_Avoid_: line breakpoint, symbol breakpoint

**Assemble & Load**:
The action that assembles the active **Source Program** and, on success, replaces the active **Program Image** and starts a fresh **Machine**; on failure, the existing Machine and Program Image are unchanged.
_Avoid_: build, compile, deploy

**Restart**:
The action that replaces the active **Machine** with a fresh **Machine** from the current **Program Image**, preserving **Breakpoints** and discarding prior execution state.
_Avoid_: reset processor, reset CPU

## Programs and learning

**Source Program**:
Assembly text written by a learner or author.

**Program Image**:
The bytes and debug metadata produced by assembling a **Source Program**, ready to load into a **Machine**'s memory.

**Assembler**:
The component that translates a **Source Program** into a **Program Image** and reports **Assembler Diagnostics**.

**Assembler Diagnostic**:
A message explaining a syntax or range problem in a **Source Program**, distinct from a **Machine Fault**.
_Avoid_: error, assembler fault

**Disassembler**:
The component that translates bytes from a **Program Image** into **Instruction Definitions** and operands for display.
_Avoid_: decompiler

**Program Workspace**:
The learner-facing area combining the **Source Program** editor, **Assembler** diagnostics and listing, **Disassembler** output, and **Micro-operation Trace**. It holds the active Source Program, **Program Image**, and **Breakpoints**.
_Avoid_: Studio, code editor (when the whole area is meant)

**Lesson**:
A guided learning activity with explanatory material, a starter **Source Program**, hints, a solution, and a **Lesson Goal**.
_Avoid_: tutorial, exercise (when a Lesson is meant)

**Lesson Goal**:
A check on a **Machine**'s observable final state and optionally its **Micro-operation Trace** that determines lesson completion.
_Avoid_: objective, task, test (when learner completion is meant)

**ISA Reference**:
The generated learner reference for an **Architecture**'s **Instruction Definitions**, covering syntax, encoding, **Addressing Modes**, **Condition Flags**, cycle timing, and micro-operation schedules.
_Avoid_: manual, ISA manual

**Base Conversion Lab**:
The learner-facing tool for converting and explaining binary, decimal, hexadecimal, octal, and two's-complement representations.
_Avoid_: converter, number converter

**Conformance Check**:
An automated verification that a **Machine**, **Assembler**, or **ISA Reference** agrees with its **Architecture Definition**.
_Avoid_: test (when architecture conformance is meant)

## I/O devices

**I/O Device**:
A peripheral attached to a **Machine** through one or more **I/O Ports**, whose reads and writes produce effects other than ordinary memory storage.
_Avoid_: peripheral (unqualified)

**Teletype Console**:
The character-oriented **I/O Device** with an output display updated by `OUT CHAR` and an input queue read by `IN CHAR`.
_Avoid_: terminal, CRT (when the device is meant)

**LED Bar**:
The 8-bit binary output **I/O Device** updated by `OUT LED`.
_Avoid_: LED node, lamps

**Numeric Display**:
The decimal `0–255` output **I/O Device** updated by `OUT NUM`.
_Avoid_: 7-segment display (unless referring to its visual form)

**Input Switches**:
The 8-bit, operator-set input **I/O Device** whose current bit pattern is read by `IN SW`; its setting persists across **Restart** and **Assemble & Load**.
_Avoid_: DIP switches, switches (unqualified)
