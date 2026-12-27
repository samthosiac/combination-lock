# 🔐 4-Digit Combination Lock in Discrete Logic

**A lock that opens only when four digits are entered in the correct order, built entirely from standard 74HC-series logic chips, with no microcontroller and no code running on the hardware.**

![Verilog](https://img.shields.io/badge/HDL-Verilog-1E88E5)
![74HC Logic](https://img.shields.io/badge/hardware-74HC%20logic-546E7A)
![KiCad](https://img.shields.io/badge/PCB-KiCad-314CB0)
![Status](https://img.shields.io/badge/status-final%20stages-orange)

By [Sam-Haendell Thosiac](https://sam-thosiac-portfolio.vercel.app/), Computer Engineering & Business Analytics, GWU.

<p align="center">
  <img src="images/lock-3d-exploded.png" alt="Exploded 3D view of the combination lock: enclosure base, PCB, lid and code cover" width="720">
  <br><em>3D model of the lock: enclosure base, KiCad PCB, lid and code cover</em>
</p>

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

- Each correct key advances the state by one stage.
- A wrong key resets the lock to the start.
- Only the full sequence, in order, reaches **unlocked**.

### Hardware

| Part | Chip | Role |
|---|---|---|
| State register | 2× **74HC74** dual D flip-flop | Four stages (Q1–Q4) that hold how many correct keys have been entered |
| Key matching | 1× **74HC08** quad AND | Lets each stage advance only when the expected key is pressed |
| Input conditioning | 2× **74HC14** Schmitt-trigger inverter | Cleans up the key signals and feeds the wrong-key reset logic |
| Inputs | 8-key pad (K0–K7), reset (RST), clock | The user enters the code on the keypad |
| Output | Q4 → `unlock` | Goes high once all four correct keys have been entered |

## Verification

The Verilog testbench steps through the code one key per clock. Each correct key moves the state forward (Q1 → Q2 → Q3 → Q4), and `unlock` goes high on the fourth.

<p align="center">
  <img src="images/gtkwave-unlock-sequence.png" alt="GTKWave waveform showing q1 to q4 advancing and unlock going high" width="900">
  <br><em>GTKWave: the key inputs <code>k[7:0]</code>, the stage outputs q1–q4, and the <code>unlock</code> pulse</em>
</p>

## Gate-level simulation

Before laying out a board, I rebuilt the design in **Digital** using the real chip functions, starting with a simple prototype and growing it into the full 8-key lock.

<p align="center">
  <img src="images/digital-first-prototype.png" alt="First prototype in Digital: flip-flop chain with inputs A to D" width="640">
  <br><em>First prototype: the four-stage flip-flop chain with simple A–D inputs</em>
</p>

<p align="center">
  <img src="images/digital-full-circuit.png" alt="Full gate-level circuit in Digital with 7474, 7408 and 7414 chips and keys K0 to K7" width="900">
  <br><em>Full design: two 7474s, a 7408 and two 7414s with the 8-key input and reset logic</em>
</p>

## Design flow

| Stage | Tool | What it proves | Status |
|---|---|---|---|
| 1. Behavioral model | Verilog | The intended lock behavior is fully specified | ✅ Done |
| 2. Verification | Icarus Verilog + GTKWave | Correct sequences unlock, wrong ones don't (checked in waveforms) | ✅ Done |
| 3. Gate-level simulation | Digital | The design works when built from real logic-chip functions | ✅ Done |
| 4. PCB layout & enclosure | KiCad + 3D model | The circuit fits on a real board inside a case with a keypad lid | 🔄 Finishing |
| 5. Build & test | 74HC chips on the PCB | The physical lock works | ⏳ Next (buying the 74HC chips) |

## Files

| Folder | Contents |
|---|---|
| `src/` | Verilog source for the lock |
| `tb/` | Testbench |
| `images/` | 3D model, GTKWave waveform and Digital circuit screenshots |
| `sim/` | Digital circuit file |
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
