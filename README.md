# 🔐 4-Digit Combination Lock in Discrete Logic

**A lock that opens only when four digits are entered in the correct order, built entirely from standard 74HC-series logic chips, with no microcontroller and no code running on the hardware.**

![Verilog](https://img.shields.io/badge/HDL-Verilog-1E88E5)
![74HC Logic](https://img.shields.io/badge/hardware-74HC%20logic-546E7A)
![KiCad](https://img.shields.io/badge/PCB-KiCad-314CB0)
![Status](https://img.shields.io/badge/status-final%20stages-orange)

By [Sam-Haendell Thosiac](https://sam-thosiac-portfolio.vercel.app/), Computer Engineering & Business Analytics, GWU.

---

## Why build it this way?

Most hobby locks use a microcontroller, where the "logic" is just software. Building one from discrete logic chips means designing the **state machine itself in hardware**: every bit of memory, every comparison and every reset is a real gate or flip-flop on the board. That's the same kind of thinking that goes into digital and ASIC design.

## How it works

The lock is a **sequence detector**, a finite-state machine that moves forward one step each time the next correct digit is entered:

```
 [Locked] ──1st digit✓──► [1 correct] ──2nd digit✓──► [2 correct] ──3rd digit✓──► [3 correct] ──4th digit✓──► [UNLOCKED]
     ▲                         │                           │                           │
     └──────── wrong digit ────┴───────────────────────────┴───────────────────────────┘
```

- Each correct digit advances the state by one.
- A wrong digit sends it back to the locked state.
- Only the full sequence, in order, reaches **unlocked**.

## Design flow

| Stage | Tool | What it proves | Status |
|---|---|---|---|
| 1. Behavioral model | Verilog | The intended lock behavior is fully specified | ✅ Done |
| 2. Verification | Icarus Verilog + GTKWave | Correct sequences unlock, wrong ones don't (checked in waveforms) | ✅ Done |
| 3. Gate-level simulation | Digital | The design works when built from real logic-chip functions | ✅ Done |
| 4. PCB layout | KiCad | The circuit can be built as a real board | 🔄 In progress |
| 5. Build & test | 74HC chips on the PCB | The physical lock works | ⏳ Next (buying the 74HC chips) |

## Files

| Folder | Contents |
|---|---|
| `src/` | Verilog source for the lock |
| `tb/` | Testbench |
| `sim/` | GTKWave waveform screenshots and the Digital circuit file |
| `pcb/` | KiCad schematic and board layout |

*Files are being added from the working project.*

## What I'm learning

- Turning a behavior ("unlock only on the right sequence") into a **finite-state machine**
- **Verifying before building**: testbenches and waveforms catch mistakes when they're cheap to fix
- Mapping an HDL design onto **real 74HC logic functions**, then onto a **PCB**

## Related projects

- [Verilog Digital Systems](https://github.com/samthosiac/verilog-digital-systems): my collection of digital design work, which includes this lock
- [FM Radio Receiver](https://github.com/samthosiac/fm-radio-receiver): PCB assembly, debugging and a SolidWorks enclosure

## License

MIT
