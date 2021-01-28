Here are defines automatically set by each simulator making it possible to write simulator-specific code.
```
initial begin
`ifdef _VCP
    $display("%m: Running with Aldec Riviera-PRO or Active-HDL");
`endif
`ifdef __ICARUS__
    $display("%m: Running with Icarus Verilog");
`endif
`ifdef VERILATOR
    $display("%m: Running with Verilator");
`endif
`ifdef VCS
    $display("%m: Running with Synopsys VCS");
`endif
`ifdef INCA
    $display("%m: Running with Cadence Incisive/Xcelium");
`endif
`ifdef MODEL_TECH
    $display("%m: Running with Siemens/Mentor ModelSim/Questa");
`endif
end

```