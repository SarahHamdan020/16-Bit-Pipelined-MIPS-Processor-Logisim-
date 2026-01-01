# 16-Bit Pipelined MIPS-Like Processor (Logisim)

This project implements a **5-stage pipelined 16-bit MIPS-style processor** designed and simulated in **Logisim** as part of the *Computer Organization (COE301)* course.  
The processor supports arithmetic, logic, memory, control-flow, and custom bit-manipulation instructions, with full handling of **data hazards, control hazards, forwarding, and stalling**.

> ⚠️ Note: This is a **MIPS-like** architecture adapted to a 16-bit instruction and datapath design, as required by the COE301 course.

---

## Project Structure

All files must be kept in the **same directory** for the main CPU to load correctly in Logisim.

```
COE301_PROJ_Pipelined_CPU.circ               # Main CPU datapath and control
PCsrcCircuit.circ                            # PC selection & control logic
Register_File.circ                           # 16×16-bit register file
16-bit_Pipelined_Processor_Project.pdf       # Full technical design report
```

---

## Processor Overview

### Pipeline Stages
- **IF** – Instruction Fetch  
- **ID** – Instruction Decode & Control  
- **EX** – Execute / ALU  
- **MEM** – Memory Access  
- **WB** – Write Back  

Pipeline registers are inserted between all stages.

---

## Supported Features

### Instruction Support
- **R-type** arithmetic & logic
- **I-type** arithmetic & logic
- **Memory**: `LW`, `SW`
- **Control flow**: `BEQ`, `BNE`, `J`, `JR`, `JAL`
- **Immediate**: `LUI`
- **Custom bit operations**:
  - `REVL` – Reverse lower byte
  - `REVH` – Reverse higher byte
  - `REVA` – Reverse all bits

---

### ALU Design
The ALU is modular and includes:
- Arithmetic unit (ADD, SUB, SLT, SLTU)
- Logic unit (AND, OR, XOR, NOR)
- Shift unit (SLL, SR, SRA, ROR)
- Reverse unit (REVL, REVH, REVA)

Multiplexers select the correct operation based on ALU control signals.

---

## Hazard Handling

### Data Hazards
- **Forwarding** from EX, MEM, and WB stages
- **Stalling** for load-use hazards

### Control Hazards
- Branches resolved in EX stage
- Jumps handled in ID stage
- **Branch takes priority over jump**
- Pipeline flushing using kill/bubble logic

---

## Control Units Implemented

- **Main Control Unit**
- **ALU Control Unit**
- **PC Control Unit**
- **Hazard Control Unit**

Control signals are grouped, pipelined, and selectively flushed when needed.

---

## Simulation & Testing

The processor was tested in **Logisim** using instructor-provided test cases, covering:
- Arithmetic & logic instructions
- Load/store operations
- RAW hazards and forwarding
- Load-use stalls
- Branch and jump correctness
- Pipeline control correctness

All required test cases executed successfully with correct register, memory, and PC behavior.

---

## Teamwork

This was a **group project**.  
Both teammates collaborated across **datapath design, control logic, hazard handling, and testing**, with shared responsibility across all major components.  
📄 See the project report for full implementation details and design explanations.
