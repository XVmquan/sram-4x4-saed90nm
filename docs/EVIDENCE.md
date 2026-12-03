# Layout, physical verification and post-PEX simulation

[Repository home](../README.md) · [Original report](original/report.docx) · [Figure index](images/index.md)

Report chapters 7–10 record the Synopsys Custom Compiler layout, IC Validator checks and post-PEX waveforms. The design database and runsets are required to repeat these checks.

## Cell, array and decoder layouts

The bit-cell layout arranges the cross-coupled pair symmetrically, routes both bitlines through the repeated cell boundary, and includes power/body connections. The array abuts 16 cells, runs WL horizontally and shares each column's BL/BLB vertically. Decoder output inverters sit toward the array to drive the four WL loads.

**6T cell layout**

[![6T cell layout](images/cell-layout.png)](images/cell-layout.png)

**4×4 array layout**

[![4×4 array layout](images/array-layout.png)](images/array-layout.png)

**Row decoder layout**

[![Row decoder layout](images/decoder-layout.png)](images/decoder-layout.png)

## 6T cell · DRC, LVS and extraction

The report records zero DRC violations and a layout-to-schematic match for the bit cell. The extracted view and its close-up show the parasitic extraction results for that layout.

**6T cell DRC**

[![6T cell DRC](images/report-32.png)](images/report-32.png)

**6T cell LVS**

[![6T cell LVS](images/report-33.png)](images/report-33.png)

**6T cell PEX**

[![6T cell PEX](images/report-34.png)](images/report-34.png)

**6T cell PEX detail**

[![6T cell PEX detail](images/report-35.png)](images/report-35.png)

## Row decoder · DRC, LVS and extraction

The decoder report shows a clean DRC result, an LVS match, and a generated extracted view.

**Decoder DRC**

[![Decoder DRC](images/report-36.png)](images/report-36.png)

**Decoder LVS**

[![Decoder LVS](images/report-37.png)](images/report-37.png)

**Decoder PEX**

[![Decoder PEX](images/report-38.png)](images/report-38.png)

## 4×4 array · DRC, LVS and extraction

The top-level array DRC result is clean. The LVS report shows one successful and zero failed equivalences. The PEX views document extracted layout parasitics before the final functional checks.

**Array DRC**

[![Array DRC](images/array-drc.png)](images/array-drc.png)

**Array LVS**

[![Array LVS](images/array-lvs.png)](images/array-lvs.png)

**Array PEX**

[![Array PEX](images/array-pex.png)](images/array-pex.png)

**Array PEX detail**

[![Array PEX detail](images/report-42.png)](images/report-42.png)

## Post-PEX waveforms for cell and all four rows

The original report captures the cell and each addressed row with the extracted view. Compare the storage and bitline traces with the [schematic-level waveforms](PRE-LAYOUT.md). The report records preserved read/write function after extraction and discusses added delay qualitatively. Numeric access-delay and margin characterization would require raw simulator data and the original testbench settings.

**Post-PEX 6T cell waveform**

[![Post-PEX 6T cell waveform](images/report-43.png)](images/report-43.png)

**Post-PEX WL0**

[![Post-PEX WL0](images/post-pex-wl0.png)](images/post-pex-wl0.png)

**Post-PEX WL1**

[![Post-PEX WL1](images/post-pex-wl1.png)](images/post-pex-wl1.png)

**Post-PEX WL2**

[![Post-PEX WL2](images/post-pex-wl2.png)](images/post-pex-wl2.png)

**Post-PEX WL3**

[![Post-PEX WL3](images/post-pex-wl3.png)](images/post-pex-wl3.png)
