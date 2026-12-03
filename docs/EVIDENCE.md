# SRAM layout and verification evidence

Figures below are extracted unchanged from the original team report. They document the reported project run; they are not new verification runs. The [figure index](images/index.md) maps filenames to original captions.

## Cell and array

![6T cell schematic, report figure 5.1](images/cell-schematic.png)

![4 by 4 array schematic, report figure 5.3](images/array-schematic.png)

![6T cell layout, report figure 7.1](images/cell-layout.png)

![Array layout, report figure 7.2](images/array-layout.png)

![Decoder layout, report figure 7.3](images/decoder-layout.png)

## Physical verification

![Array DRC report, figure 8.8](images/array-drc.png)

![Array LVS match, figure 8.9](images/array-lvs.png)

![Array extracted view, figure 8.10](images/array-pex.png)

## Functional evidence

![Decoder waveform, figure 6.11](images/decoder-waveform.png)

![Post-PEX waveform for WL0, figure 9.2](images/post-pex-wl0.png)

![Post-PEX waveform for WL1, figure 9.3](images/post-pex-wl1.png)

![Post-PEX waveform for WL2, figure 9.4](images/post-pex-wl2.png)

![Post-PEX waveform for WL3, figure 9.5](images/post-pex-wl3.png)

Native simulator inputs are required to confirm the design revision, VDD and numerical timing. See [reproduction notes](REPRODUCTION.md).
