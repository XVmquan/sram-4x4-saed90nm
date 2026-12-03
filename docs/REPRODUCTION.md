# Reproducing the SRAM checks

The current repository preserves report evidence, rather than an executable design database. The following inputs must be recovered from the original project environment:

- Custom Compiler libraries for the 6T cell, row decoder, array and testbenches.
- The matching SAED90nm device models and PDK setup.
- Simulator configuration, stimuli, saved states and the actual supply voltage.
- DRC/LVS/PEX runsets and their rule decks.
- Extracted views or transistor-level RC netlists.

## Original design flow

1. Open the cell, decoder and array schematics in the configured Custom Compiler environment.
2. Confirm device sizing against the final report table and resolve the 1.2 V / 1.8 V supply discrepancy from the saved testbench settings.
3. Run read 0/1, write 0/1, hold and decoder tests before layout.
4. Check the cell, decoder and array layouts with the original DRC/LVS rule decks.
5. Extract parasitics and repeat the same functional tests using the extracted DUT view.
6. Save machine-readable verification reports and simulator logs alongside waveforms.

The screenshots in this repository record reported outcomes. They do not replace these inputs or establish a newly reproduced verification run.
