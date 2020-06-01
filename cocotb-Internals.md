This document is intended to provide details and notes on the internals of cocotb. The goal is to provide context, explanation, and analysis of how cocotb works, with a view towards informing developers of cocotb.

Primarily, this document should provide details of what/how, and discussions of proposed changes/improvements should take place in issues or other wiki documents.

Note: Because this is at the moment an informal document, this data should not be considered complete or necessarily completely up-to-date.

# GPI
## Pseudo-regions
### Overview
cocotb provides a hierarchy abstraction for **VHDL** `for ... generate` and **Verilog** `generate` blocks.
When compiled, these constructs unroll the loop and generate several distinct instances of the components defined inside the loop.
These instances replace the loop inside the parent module, and each instance has a language-specific suffix added based on the loop variable.

### HDL
In **VHDL**:
```vhdl
gen_input_assignment: for i in 3 downto 0 generate
begin
  input(i) <= signed(buffer_tdata(8 * i + BW_LLR_INPUT - 1 downto 8 * i));
end generate gen_input_assignment;
```
becomes 4 instances in the simulator model:
```
:gen_input_assignment__0
:gen_input_assignment__1
:gen_input_assignment__2
:gen_input_assignment__3
```
Similarly in **Verilog**:
```verilog
parameter NUM_OF_MODULES = 4;
genvar idx;
generate
    for (idx = 0; idx < NUM_OF_MODULES; idx=idx+1) begin
        always @(posedge clk) begin
            temp[idx] <= 1'b0;
        end
    end
endgenerate
```
becomes
```
genblk1[0]
genblk1[1]
genblk1[2]
genblk1[3]
```
### Python Handles
For convenience, cocotb provides a fictional intermediate level of hierarchy encapsulating the generated instances. So:
```python3
dut.gen_input_assignment #<class 'cocotb.handle.HierarchyArrayObject'>
dut.gen_input_assignment[0] # <class 'cocotb.handle.HierarchyObject'>
dut.gen_input_assignment[1] # <class 'cocotb.handle.HierarchyObject'>
dut.gen_input_assignment[2] # <class 'cocotb.handle.HierarchyObject'>
dut.gen_input_assignment[3] # <class 'cocotb.handle.HierarchyObject'>

dut.genblk1 #<class 'cocotb.handle.HierarchyArrayObject'>
dut.genblk1[0] #<class 'cocotb.handle.HierarchyObject'>
dut.genblk1[1] #<class 'cocotb.handle.HierarchyObject'>
dut.genblk1[2] #<class 'cocotb.handle.HierarchyObject'>
dut.genblk1[3] #<class 'cocotb.handle.HierarchyObject'>
```
These `HierarchyArrayObject` objects don't exist in the actual simulator hierarchy model. Instead they are inventions of the GPI code referred to as *pseudo-regions*.

### GPI Handles
The GPI code uses the type `GPI_GENARRAY` (Generate Array) to represent pseudo-regions.

Because there is no actual object to represent this intermediate hierarchy level, the `GpiObjHdl` for *pseudo-regions* **re-uses the simulator handle for the parent hierarchy object** containing the `generate` statement. This has implications for how simulator handles are used and freed/released.

The GPI code has special-case handling for *pseudo-regions* to map the cocotb hierarchy to the actual simulator hierarchy.
