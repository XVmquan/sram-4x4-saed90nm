# 4×4 SRAM Design in SAED 90 nm

A **16-bit SRAM array** built from 6T bit cells and a 2-to-4 row decoder, covering transistor sizing, schematic design, custom layout, physical verification and post-layout simulation.

## Technical walkthrough

| Chapter | Browse on GitHub |
| --- | --- |
| [Transistor-level design and sizing](docs/DESIGN.md) | 6T cell, address inverters, NAND2, WL drivers and complete array schematic |
| [Pre-layout tests](docs/PRE-LAYOUT.md) | Testbench schematics and waveforms for read 0/1, write 0/1, hold, decoder and all four wordlines |
| [Layout, DRC/LVS and post-PEX](docs/EVIDENCE.md) | Layouts and physical checks for the cell, decoder and array, plus the five extracted waveforms |

[All 45 report figures](docs/images/index.md) · [Original report](docs/original/report.docx) · [Original presentation](docs/original/presentation.pptx)

![Layout of the 4×4 SRAM array from the original team report](docs/images/array-layout.png)

## Design overview

| Item | Design |
| --- | --- |
| Technology | SAED 90 nm |
| Capacity | 4 rows × 4 columns = 16 bits |
| Storage cell | 6 transistors per bit |
| Row selection | 2-to-4 decoder, one wordline per row |
| Schematic and layout | Synopsys Custom Compiler |
| Verification evidence | Read, write, hold, decoder, DRC, LVS and post-PEX screenshots |

```mermaid
flowchart LR
    A[2-bit row address] --> D[2-to-4 row decoder]
    D --> W[WL0 to WL3]
    W --> M[4 by 4 array of 6T cells]
    B[4 differential BL and BLB pairs] <--> M
    T[External testbench stimuli] --> B
```

Cells share wordlines across rows and differential bitlines down columns. BL/BLB stimuli are applied by the simulation testbench. Separate precharge, equalizer, write-driver and sense-amplifier circuits were not implemented in this project.

## Transistor sizing

The report's final sizing table uses a common **L = 0.10 µm**, with one finger and a multiplier of one:

| SRAM cell device | Width | Count per cell |
| --- | ---: | ---: |
| Pull-up PMOS | 0.40 µm | 2 |
| Access NMOS | 0.47 µm | 2 |
| Pull-down NMOS | 0.94 µm | 2 |

The final pull-down/access width ratio is **0.94 / 0.47 = 2.0**. This supports the design goal of resisting read disturb. The report also contains earlier schematic screenshots with a 0.59 µm pull-down width; the final table and earlier screenshots represent different sizing stages.

## Verification results

These are **documented project results**, supported by the original report and extracted screenshots. They have not been rerun from native design databases in this package.

| Check | Documented result | Evidence |
| --- | --- | --- |
| Cell read/write | Read 0/1 and write 0/1 waveforms | Report section 6.2 |
| Hold | Stored-state retention waveform | Report section 6.2.5 |
| Decoder | One-hot wordline selection | [Decoder waveform](docs/images/decoder-waveform.png) |
| Layout | Cell, array and decoder layouts | Report section 7 |
| Array DRC | 0 violations | [DRC screenshot](docs/images/array-drc.png) |
| Array LVS | Netlist match | [LVS screenshot](docs/images/array-lvs.png) |
| Parasitic extraction | Extracted view shown | [PEX screenshot](docs/images/array-pex.png) |
| Post-layout function | Read/write waveforms after PEX | [WL0 waveform](docs/images/post-pex-wl0.png) and report section 9 |

See [the evidence gallery](docs/EVIDENCE.md) for readable figures and their source captions.

## Explore the project

Start with the layout above, then inspect the DRC/LVS and post-PEX evidence. The [original report](docs/original/report.docx) explains sizing and testbenches; the [presentation](docs/original/presentation.pptx) provides a visual walkthrough.

This is a **documentation and evidence repository**. Native Custom Compiler libraries, transistor netlists, simulator decks, PDK files and extraction rule decks were not included in the supplied material. There is no runnable SRAM simulation command in this distribution. [Reproduction notes](docs/REPRODUCTION.md) list the inputs needed to repeat the original checks.

## Scope and limitations

- Supply voltage is inconsistent in the sources: report sections 1.2 and 4.1 state **1.8 V**, while the presentation and hold-test discussion state **1.2 V**. A single verified operating voltage is not claimed here; inspect the original simulator setup before reproducing results.
- The butterfly figure is illustrative. A measured SNM value, write margin, PVT sweep, Monte Carlo analysis and numerical pre/post-PEX delay comparison are not established by the supplied evidence.
- The final sizing values are taken from the report's final table; native schematic data is needed to confirm which revision produced each screenshot.

## Credits and sources

Team: Nguyen Minh Quan, Nguyen Hong Minh and Nguyen Hoang Khang, University of Science, VNU-HCM.

The original team report and slides are preserved unchanged under `docs/original/`. Images in this repository are extracted from that report; [the figure index](docs/images/index.md) identifies their original captions. No new license is assigned to team or technology-provider material. See [source provenance](docs/PROVENANCE.md).
