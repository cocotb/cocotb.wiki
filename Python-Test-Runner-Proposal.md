# Requirements

* *shall* support building libraries from source
* *shall* support defining pre-compiled libraries
* *shall* support using libraries in other builds
* *shall* support building designs from source
* *shall* support running top-level design build separate of running a simulation
* *should* support running each step of a build process separate of running the full build or simulation
* *shall* support building in order according to *specified* dependencies
* *will not* support calculating dependencies
* *shall* support building VHDL, Verilog, and mixed-language libraries and designs
* *should* support building dependencies only when the model, source files, or transitive compilation options change
* *shall* support running cocotb simulations
* *will not* support running any other kind of simulation
* *shall* support "cleaning" a project
* *will not* support any other tasks, EDA tool related or otherwise, outside of building, simulating, and cleaning
* *will* support ability for users to extend the flow
* *shall* support both an API and CLI
* *shall* support any simulator supported by the cocotb runtime
* *shall* be written entirely in Python, to avoid any additional dependencies outside of those provided by the simulators

# Design

**Nomenclature**

* compilation args includes simulator-specific compile command options, includes, defines, etc to support both Verilog and VHDL libraries
* simulation args include simulator-specific simulation command options and plusargs
* private vs. transitive vs. interface
    * private: for the current context only
    * transitive: applies to all dependents
    * interface: applies to all dependees

## API

Building and simulating a particular design must be done with the same simulator;
therefor, it makes sense to associate each step with a particular simulator.
Simulators are resources that are acquired by instantiating a simulator class.

Users will run build and simulation process by feeding the tasks models of the design and testbench they want the behavior to run on.
These models will be written as Python dataclasses and shall be sufficiently decomposed for reuse.
Models will be serializable and de-serializable, so that users can describe and dump designs/tests using formats like JSON or YAML.
Models must be aware of the simulator being used to understand capability and generate the correct simulator-specific options.

The API will support additional options that are specified at the top-level in the call to the command to customize behavior.
Which options are supported is up for debate, and will be different for each command, but it will likely include
* transitive compile args (for both build and simulate)
* simulation args (for simulate)
* `WAVES`, `GUI`, and debug options (for simulate)
* working directory (for build and simulate)
* force recompile (for build and simulate)
    * in make, this would be the `--always-make` option, maybe calling this "always" or "always_run" is more expressive and leaves the term "force" usable for something else
* environment management, like isolation and passthru (for build and simulate)
* `MODULE`, `TESTCASE`, `SEED`, etc. overrides (for simulate)

## Models

* A `Testbench`
    * has a name
    * has a design
    * has a `MODULE`, possibly `TESTCASE`, possibly `SEED`, etc.
    * has interface simulation args
    * has transitive compilation args

* A `Design`
    * has a name
    * has sources
        * private Verilog/VHDL files
        * has private library dependencies
        * has interface library dependencies
    * has private compile args
    * has transitive compile args
    * has interface compile args
    * has interface simulation args

* A `SourceLibrary`: library compilation handled by current flow
    * has a name
    * has sources
        * private Verilog/VHDL files
        * has private library dependencies
        * has interface library dependencies
    * has private compile args
    * has interface compile args
    * has interface simulation args

* A `PrecompiledLibrary`: for reuse libraries and IP, compilation not handled by current flow
    * has a name
    * has interface source files
    * has interface simulation args

## Python API

```python3
from cocotb.runners import get_runner

runner = get_runner(simulator_name)(build_dir="sim_build")
# runner.build_lib(verilog_sources = ["a.v", "b.v"], defines=["A=1"], always=False, ...) 
runner.build(verilog_sources = ["c.v", "d.v"], defines=["B=1"], always=True, ...)
results_xml = runner.test(py_module="dff", hdl_toplevel="dff", seed=1, ...) # raise exception on simulation error, missing results.xml or failed test 


# Alterntaive to get the runner 
from cocotb.runners import Icarus
runner = Icarus()


# Runner API
def __init__(
    sim_build="sim_build",
    work_dir=None
)

# Build (elaborate) if given a library  
def build(
    library=None,
    verilog_sources=[],
    vhdl_sources=[],
    includes=[],
    defines=[],
    parameters={},
    extra_args=[],
    force=False,
)

# Run the test(s) 
def test(
    py_module,
    hdl_toplevel,
    toplevel_lang="verilog",
    testcase=None,
    seed=None,
    python_search=[],
    extra_args=[],
    plus_args=[],
    extra_env=None,
    waves=None,
    gui=False
)


```

## CLI

There should be a root level application and each command supported should follow it as such:
`cocotb build`, `cocotb run`, etc.
The CLI will support only a subset of options the API does, but will support options for loading design definitions.
For example, building a design might look like:

```
cocotb build-lib --sim IUS --def mylib.py --compile_args "+v93"
cocotb run --sim IUS --def mytest.yaml --module othertests
```

Which options are supported by each sub-command are up for debate and will not be discussed here.
Which formats will be supported for deserialization are up for debate and will not be discussed here.

## Making the Models Simulator-Aware

There are several possibilities.

1. Make the current simulator available by name in a particular module (say, `cocotb.SIM_NAME`?)
    * Only supports Python files for design description
2. Models can specify options based on condition and this becomes a part of the data (`sim_args: {"icarus": "-v2005", "vcs": ...}`)
    * Will likely make model description more verbose
    * May make syntax for describing models different for each format
    * Supporting dynamic features in declarative formats is an unbounded problem
