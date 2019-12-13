The following page collects examples, snippets, best practises and so on - please add your own!

See also the tutorials in the official documentation at https://cocotb.readthedocs.io/ and the https://cocotb.readthedocs.io/en/latest/examples.html section.

```python
import cocotb
```

# Setting Bits of a Vector
```python
from cocotb.binary import BinaryValue

my_vector = BinaryValue(n_bits=4)
my_vector[0] <= 1
```

# Extracting Bits from a Vector
```python
from cocotb.binary import BinaryValue

my_vector = BinaryValue(value=0xC0DE)
my_bit_0 = my_vector[0]
```

# Serializing 

# Deserializing

# Reversing a Vector

# Resizing a Vector

# Sign-extending a Vector

# Not Driving a Signal; Tri-stating a Signal
```python
from cocotb.binary import BinaryValue

my_signal = BinaryValue('z')
```

# Working with a Bidirectional Signal

# Accessing a signal inside a VHDL generate loop

Use `my_loop_label[X].my_signal` where `X` is the loop index.

# Using a Matlab/Simulink Reference Model

You can use the Matlab Engine for Python to essentially call Matlab from a cocotb test. Sometimes you might have models already written in Matlab, or someone insisting that Matlab is the golden truth ;)  
Works both way, can be used for data generation too. You only need to convert the python data types to what the engine wants to see.  
There might be more efficient ways to do this than what is shown below but this shows the idea.

[Matlab Engine Doc - Need to install first.](https://www.mathworks.com/help/matlab/matlab-engine-for-python.html)

For Example: 
```python
# Start engine
import matlab.engine
eng = matlab.engine.start_matlab()
eng.addpath('c:\cocotb\examples\adder\model', nargout=0)  # make sure myModel.m file is in the current path or add it to the path

# Run test, collect input/output values in numpy array
# ...

# Call Matlab Model with Matlab friendly datatype
testPassed = eng.myModel(matlab.double(din.tolist()), matlab.double(dout.tolist()), settings)

if testPassed:
    dut._log.info("MATLAB MODEL MATCH!")
else:
    dut._log.info("MATLAB MODEL DOES NOT MATCH!")`
```

# Stimulus from Oscilloscope Capture

# Checking whether a coroutine is still active
For instance, at the end of a simulation.
```
if coroutine:
    do_something()
```