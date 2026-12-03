# Pre-layout testbenches and waveforms

[Repository home](../README.md) · [Original report](original/report.docx) · [Figure index](images/index.md)

Report chapter 6 documents schematic-level testing for both stored values, the decoder, and each array row. Open an image to inspect its traces at full resolution.

## Read 0 and read 1

For a read, initialize Q/QB and observe how the bitline pair separates when WL connects the cell to the column. When Q stores 0, the BL-side access device and pull-down provide the discharge path. When Q stores 1, the complementary branch provides it. Compare the Q/QB traces before and after WL goes high to check that the read did not flip the bit.

**Read 0 testbench**

[![Read 0 testbench](images/report-12.png)](images/report-12.png)

**Read 0 waveform**

[![Read 0 waveform](images/report-13.png)](images/report-13.png)

**Read 1 testbench**

[![Read 1 testbench](images/report-14.png)](images/report-14.png)

**Read 1 waveform**

[![Read 1 waveform](images/report-15.png)](images/report-15.png)

## Write 0 and write 1

Drive BL and BLB with opposite levels, then assert WL. For write 0, BL is low and BLB is high, so Q settles low and QB high. For write 1, reverse the bitline levels and expect the opposite internal state. Check that Q/QB retain the written values after WL returns low.

**Write 0 testbench**

[![Write 0 testbench](images/report-16.png)](images/report-16.png)

**Write 0 waveform**

[![Write 0 waveform](images/report-17.png)](images/report-17.png)

**Write 1 testbench**

[![Write 1 testbench](images/report-18.png)](images/report-18.png)

**Write 1 waveform**

[![Write 1 waveform](images/report-19.png)](images/report-19.png)

## Hold

Keep WL inactive while the testbench changes the bitline stimuli. The report uses 1.2 V for this example and shows that Q/QB retain their previous logic levels.

**Hold testbench**

[![Hold testbench](images/report-20.png)](images/report-20.png)

**Hold waveform**

[![Hold waveform](images/report-21.png)](images/report-21.png)

## Decoder address sweep

Apply 00, 01, 10 and 11 to the address pins. Compare the four output traces with the inputs and check that only the intended WL is active at each stable address.

**Decoder testbench**

[![Decoder testbench](images/report-22.png)](images/report-22.png)

**WL0–WL3 decoder waveform**

[![WL0–WL3 decoder waveform](images/decoder-waveform.png)](images/decoder-waveform.png)

## Read and write on the four array rows

Select one row at a time and observe its four stored bits against BL0–BL3. The report describes the selected row tracking the applied write pattern, returning the stored data on read, and leaving other rows isolated. The screenshots below are ordered by selected wordline.

**4×4 array testbench**

[![4×4 array testbench](images/report-24.png)](images/report-24.png)

**WL0 read/write**

[![WL0 read/write](images/report-25.png)](images/report-25.png)

**WL1 read/write**

[![WL1 read/write](images/report-26.png)](images/report-26.png)

**WL2 read/write**

[![WL2 read/write](images/report-27.png)](images/report-27.png)

**WL3 read/write**

[![WL3 read/write](images/report-28.png)](images/report-28.png)
