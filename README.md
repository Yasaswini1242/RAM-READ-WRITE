# RAM-READ-WRITE
Design and verify a 32-bit × 256-location True Dual-Port RAM using the RAM implementation 
`topmodule.v` - Top-level wrapper (`ram_top`) setting the RAM parameters to 32-bit data width, 256 depth, and 8-bit address width.
`ram_dp.v` & `ram_dp_generic.v` - Dual-port RAM implementation from the repository .
`tb_ram_top_basic.v` - Testbench for section 3.1 
`tb_ram_top_auto.v` - Self-checking testbench for section 3.2 (writes `0x00` to `0xFF` across all 256 locations and verifies readback).
