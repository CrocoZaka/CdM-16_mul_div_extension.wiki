# 0 Authors
Kovalenko Elena – software engineer: https://github.com/CrocoZaka

Pisarev Artem – hardware engineer: https://github.com/Artem351
# 1 Goals and Limitations
### 1.1 Key Functional Requirements
The primary functional goal of the project is to extend the CdM-16 educational
processor with hardware-supported multiplication and division instructions. This
requires coordinated changes in several components of the toolchain.
### 1.2 Non-functional Requirements
The following non-functional requirements significantly influence the architecture:
Environment

Hardware: CdM-16 Logisim-based schematic.

Software: Python 3.10+ for assembler, Logisim for simulation.

Compatibility: Backward-compatible with existing CdM-16 instructions and
programs.

Updates: GitHub (https://github.com/CrocoZaka/CdM-16_mul_div_extension)

Reliability:
Overflow conditions must be correctly flagged.

Extensibility:
- ALU design should allow future arithmetic enhancements (e.g., floating-point).
- Opcode map should reserve space for additional arithmetic instructions.
- Software toolchain should be adaptable for further ISA extensions
- The instruction set must be extendable without modifying base assembler logic.

Educational clarity:
The design should remain understandable for students studying computer
architecture.

Determinism:
Instruction semantics must be unambiguous and reproducible.

Toolchain compatibility:
The solution should not break existing tests or workflows.
### 1.3 Architectural Goals
Based on the functional and non-functional requirements, the following architectural
goals were identified:
- Architecture must support new arithmetic instructions: unsigned and signed
multiplication and division.
- Assembled programs must be executed correctly on the extended CdM-16
processor model.
- Backward compatibility with existing CdM-16 programs must be preserved.
- The decoder must support new opcodes for MUL and DIV.
- Control unit signals must be extended to handle new ALU operations.
- Exception and overflow flags must be integrated into the control flow.
- Assembler must correctly encode and disassembler must correctly decode
new instructions.
- Support future extensions with minimal additional effort.

### 1.4 Additional Goals, Restrictions, and Preferences
- Introduce a modular instruction extension mechanism for the assembler, so
that programs will use extended instructions without modifying the base CdM-16
instruction set.
- Avoid combinatorial explosion of static targets (e.g. cdm16e, cdm16m,
cdm16em, etc.).
- Python is used for the assembler and must remain the primary language.
- The design should be compatible with future LLVM backend integration,
developed by another team.

# 2 Goals Analysis
The primary goal of this project is to introduce hardware-supported multiplication
and division instructions into the CdM-16 processor and its toolchain. Achieving this
goal required solving several interconnected architectural and engineering problems
that span both instruction set design and software infrastructure.
### 2.1 Instruction Semantics and Encoding Design
The first major task was to define the semantics and encoding of multiplication and
division instructions suitable for the CdM-16 processor.
CdM-16 is an educational load–store architecture with a limited instruction format
space. Therefore, the design of new arithmetic instructions had to satisfy several
constraints:
- Fit into the existing instruction encoding formats.
- Preserve architectural simplicity.
- Support both signed and unsigned arithmetic.

To make informed design decisions, a comparative study of existing 16-bit
instruction set architectures was conducted, including Intel 8086, Motorola 68000,
PDP-11, MIL-STD-1750A, AVR and ARM Thumb. This study focused on:
- Operand count (implicit vs explicit operands),
- Result placement (fixed registers vs operand registers),
- Overflow handling strategies,
- Distinction between signed and unsigned operations.
- The analysis revealed that many historical architectures rely on implicit
operands and fixed result registers, which simplifies encoding but complicates
compiler integration and register allocation. Based on these observations and the
constraints of CdM-16, a two-operand design was selected, where the result is
written back into the source registers.

### 2.2 Integration into the Software Toolchain
Once the instruction format and semantics were defined, the next task was to
integrate the new instructions into the software part of the processor, primarily the
assembler.
The existing CdM-16 assembler was designed around a static instruction set, where
all supported instructions were hard-coded into the base target. This approach became
a limiting factor when attempting to add new instructions, as it would require
modifying the base target for each extension and creating multiple static target
variants for every combination of extensions.
To address this problem, a target extension mechanism was designed and
implemented. This system allows:
- Separation of the base instruction set from extension-specific instructions.
- Dynamic loading of instruction extensions based on user-specified target
flags.
- Composition of instruction handlers at assembler startup without modifying
base target logic.
This architectural change was necessary not only for multiplication and division, but
also to ensure long-term extensibility of the CdM-16 toolchain.
### 2.3 Hardware Integration Considerations
The final task was the integration of multiplication and division instructions into the
hardware model of the CdM-16 processor, implemented in Logisim.

# 3 Solution Description
This section describes the architectural solutions chosen to achieve the project goals
outlined in Section 2. The final design reflects both the constraints of the CdM-16
educational processor and the need for extensibility and maintainability of its
toolchain.
### 3.1 Instruction Set Extension Design
Based on the analysis of existing 16-bit architectures and the limitations of the
CdM-16 instruction formats, a two-operand arithmetic instruction model was selected
for multiplication and division.
The final instruction set extension includes the following operations:
- umul rl, rh – unsigned multiplication
- smul rl, rh – signed multiplication
- udiv rq, remr – unsigned division
- sdiv rq, remr – signed division
In all cases, both operands are explicitly specified, and the result is written back into
the source registers. This approach avoids implicit operands and fixed result registers,
simplifying register allocation and making the instruction behavior more predictable.
Separate instructions are provided for signed and unsigned arithmetic. This decision
eliminates the need for additional mode bits, reduces decoding complexity, and aligns
with common practices in many instruction set architectures.
The new instructions were encoded using the existing op2 instruction format, as it
was the only format with available opcode space. This choice ensured compatibility
with the existing decoder.

Use Case: Execute Program Using Extended Instruction Set (Multiplication and
Division)
Actor: Program
Goal: Correct execution of a program using multiplication and division operations.
Precondition: The program is successfully assembled and loaded into memory.
Main Success Scenario
1) A program includes integer multiplication and/or division operations.
2) Multiplication and division are implemented as two-operand instructions:
rl – first operand register (also used to store low-order bits of the result),
rh – second operand register (also used to store high-order bits of the result)
3) Supported instructions and behavior:
umul rl, rh – unsigned multiplication
- Full 32-bit result is produced
- Lower 16 bits are stored in rl
- Upper 16 bits are stored in rh
smul rl, rh – signed multiplication
Operands are interpreted as two’s complement values
- Full 32-bit result is produced
- Lower 16 bits are stored in rl
- Upper 16 bits are stored in rh

udiv rq, remr – unsigned division
- rq receives the quotient
- remr receives the remainder

sdiv rq, remr – signed division
- rq receives the quotient
- remr receives the remainder

4) All multiplication and division instructions update condition flags:
- C (carry)
- V (overflow)
- Z (zero)
- N (negative)

Alternative Scenario: Division by Zero
- An exception occurs.
### 3.2 Assembler Extension Mechanism
To support the new instructions without modifying the base CdM-16 target, the
assembler architecture was extended with a target extension mechanism.
The assembler now treats the target processor as a composition of:
- A base instruction set (e.g., cdm16),
- A set of optional extensions (e.g., m, e).
Instruction definitions are grouped into extensions and loaded dynamically based on
the user-specified target configuration. At startup, the assembler merges instruction
handlers from the base target and all requested extensions into a single instruction set.
This design provides several advantages:
- New instructions can be added without changing existing targets.
- Multiple extensions can be combined without creating separate static targets.
- The assembler remains backward-compatible with existing programs.
The extension mechanism is implemented entirely in the assembler layer and does
not affect the core assembly algorithm.
### 3.3 Hardware Implementation
To support new arithmetic operations in the CdM-16 architecture, a dedicated
Multiplication-Division Unit (MDU) was implemented. The MDU provides four core
operations:
- unsigned multiplication (umul),
- signed multiplication (smul),
- unsigned division (udiv),
- signed division (sdiv).
Additionally, a new microcode control signal— x_mdu_asrtD (assert destination)—
was introduced to accelerate result handling within the MDU, yielding measurable
improvements in computational throughput.
# 4 Platform
Processor architecture: CdM-16 (educational, 16-bit)
Assembler language: Python 3
Processor simulation: Logisim
Operating systems: Windows, Linux
External tools:
Logisim memory loader (logisim-banked-memory)
