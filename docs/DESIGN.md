# Transistor-level design and sizing

[Repository home](../README.md) · [Original report](original/report.docx) · [Figure index](images/index.md)

Report chapters 2–5 and Appendix A cover the 6T bit cell, the decoder and their integration in the memory array.

## 6T bit cell

Two cross-coupled CMOS inverters hold Q and QB in complementary states. Two NMOS access devices connect these nodes to BL and BLB when WL is high. With WL low, the cross-coupled pair retains the bit while the access devices isolate it from the column.

| Device pair | Initial width | Final width | Channel length |
| --- | ---: | ---: | ---: |
| Pull-up PMOS | 0.40 µm | 0.40 µm | 0.10 µm |
| Access NMOS | 0.47 µm | 0.47 µm | 0.10 µm |
| Pull-down NMOS | 0.59 µm | 0.94 µm | 0.10 µm |

Since the two NMOS device types use the same length, the width ratio PD/AX is a first-order sizing proxy. It rises from about 1.26 to 2.00 to reduce read disturb. The access device and pull-up sizing also influence write ability. Appendix A specifies one finger and multiplier 1. The butterfly illustration explains the SNM method, and the report states that quantitative SNM was outside the measured scope.

**6T storage-cell topology**

[![6T storage-cell topology](images/report-03.png)](images/report-03.png)

**Illustrative SNM butterfly curve**

[![Illustrative SNM butterfly curve](images/report-04.png)](images/report-04.png)

**Initial 6T schematic and sizing**

[![Initial 6T schematic and sizing](images/report-06.png)](images/report-06.png)

**6T cell schematic**

[![6T cell schematic](images/cell-schematic.png)](images/cell-schematic.png)

## 2-to-4 row decoder and wordline driver

Input inverters generate both address polarities. Each NAND2 and output inverter form one minterm, so 00, 01, 10 and 11 select WL0, WL1, WL2 and WL3 respectively. Each WL drives two access gates per cell across four columns, for eight access gates per row before routing parasitics.

| Stage | NMOS width | PMOS width |
| --- | ---: | ---: |
| Address inverter | 0.40 µm | 1.00 µm |
| NAND2, per transistor | 0.80 µm | 1.00 µm |
| Wordline output inverter | 0.80 µm | 2.00 µm |

The 0.80 µm NAND2 NMOS width compensates for two NMOS devices in series in a first-order sizing model. The last inverter is larger than the address inverter so it can charge and discharge the array wordline.

**Decoder block**

[![Decoder block](images/report-05.png)](images/report-05.png)

**Address inverter transistor schematic**

[![Address inverter transistor schematic](images/report-07.png)](images/report-07.png)

**NAND2 plus inverter implementation**

[![NAND2 plus inverter implementation](images/report-08.png)](images/report-08.png)

**Complete decoder schematic**

[![Complete decoder schematic](images/report-10.png)](images/report-10.png)

## 4×4 array and access scope

Sixteen bit cells are instantiated hierarchically. Cells on a row share a wordline, and cells in a column share a differential BL/BLB pair. Each address accesses one four-bit word. The simulation stimulus drives the bitlines directly. Dedicated precharge, equalization, write-driver, sense-amplifier and column-selection circuitry are outside the implementation scope.

The report lists 1.8 V in its technology and sizing sections, and the presentation and hold test specify 1.2 V. The testbench configuration is needed to associate an operating voltage with a particular run. See [reproduction notes](REPRODUCTION.md).

**Hierarchical 4×4 array schematic**

[![Hierarchical 4×4 array schematic](images/array-schematic.png)](images/array-schematic.png)
