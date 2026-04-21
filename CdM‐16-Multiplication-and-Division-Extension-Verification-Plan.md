## 1. Objectives & Scope
| Parameter            | Description                                                                          |
| -------------------- | ------------------------------------------------------------------------------------ |
| **Operands**         | Two 16-bit input registers                                                           |
| **Result**           | 32-bit output stored across a register pair: `rl` (low 16 bits), `rh` (high 16 bits) |
| **Division Mapping** | `rl`=`rq` = Quotient, `rh`=`remr` = Remainder                                        |
| **Modes**            | Unsigned (`u`), Signed (`s`, 2's complement)                                         |
| **Out of Scope**     | Floating-point, SIMD, cache/memory hierarchy, external interrupts                    |

---

## 2. Test Environment
| Component               | Purpose                                                                |
| ----------------------- | ---------------------------------------------------------------------- |
| **Simulator**           | Logisim (Evolution/Standard) for cycle-accurate step-through execution |
| **Reference Model**     | Python script generating expected 32-bit results and flag states       |
| **Stimulus Generation** | Manual test programs loaded via Hex/Text memory files                  |
| **Monitoring**          | Logisim probes, state table logging, manual waveform inspection        |
| **Version Control**     | Git for circuit files, test vectors, and documentation                 |

---

## 3. Verification Methodology
1. **Static Circuit Analysis** – Verify combinatorial paths, setup/hold times in Logisim, and correct routing of carry/borrow/sign-extension logic.
2. **Directed Testing** – Manually crafted test vectors targeting boundary conditions, zero/one values, and sign-bit interactions.
3. **Timing & Hazard Validation** – Verify correct clock-cycle latency and absence of race conditions during multi-cycle write-back to `rl`/`rh`.

---

## 4. Test Case Matrix

### 4.1 Multiplication (`UMUL`, `SMUL`)
| ID   | Operand A                  | Operand B | Mode | Expected `rh:rl`           | Flags/Exceptions | Category        |
| ---- | -------------------------- | --------- | ---- | -------------------------- | ---------------- | --------------- |
| M-01 | `0x0001`                   | `0x0001`  | u    | `0x0000:0x0001`            | None             | Basic           |
| M-02 | `0xFFFF`                   | `0xFFFF`  | u    | `0xFFFE:0x0001`            | None             | Max boundary    |
| M-03 | `0x0000`                   | `0xABCD`  | u/s  | `0x0000:0x0000`            | None             | Zero operand    |
| M-04 | `0xFFFF`                   | `0xFFFF`  | s    | `0x0000:0x0001`            | None             | `-1 × -1 = 1`   |
| M-05 | `0x8000`                   | `0x8000`  | s    | `0x4000:0x0000`            | None             | `min × min`     |
| M-06 | `0x8000`                   | `0x7FFF`  | s    | `0xC000:0x8000`            | Overflow         | `min × max`     |

### 4.2 Division (`UDIV`, `SDIV`)
| ID   | Dividend                   | Divisor  | Mode | Expected `rq` (Quotient) | Expected `remr` (Remainder) | Flags/Exceptions          | Category                        |
| ---- | -------------------------- | -------- | ---- | ------------------------ | --------------------------- | ------------------------- | ------------------------------- |
| D-01 | `0x0010`                   | `0x0002` | u    | `0x0008`                 | `0x0000`                    | None                      | Basic                           |
| D-02 | `0xFFFF`                   | `0x0001` | u    | `0xFFFF`                 | `0x0000`                    | None                      | Max / 1                         |
| D-03 | `0x0000`                   | `0x0005` | u/s  | `0x0000`                 | `0x0000`                    | None                      | 0 / X                           |
| D-04 | `0x0005`                   | `0x0000` | u/s  | *Undefined*              | *Undefined*                 | **Div-by-Zero Exception** | Exception handling              |
| D-05 | `0x8000`                   | `0xFFFF` | s    | `0x0000`                 | `0x8000`                    | Overflow/Carry            | `-32768 / -1` (signed overflow) |
| D-06 | `0x8000`                   | `0x0002` | s    | `0xC000`                 | `0x0000`                    | None                      | `-32768 / 2 = -16384`           |

---

## 5. Pass/Fail Criteria
| Metric                  | Requirement                                                            |
| ----------------------- | ---------------------------------------------------------------------- |
| **Exception Handling**  | Divide-by-zero trigger correct flag/state transitions                  |
| **Functional Coverage** | ≥ 95% of defined operand/flag/register-aliasing combinations exercised |

---
## 6. Artifacts
- `CdM-16_Test_Plan.md` (this document)
- `mul_div_test.csv` – Input/expected output pairs
- `cdm16m.circ` – Verified circuit file