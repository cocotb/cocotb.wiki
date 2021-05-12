List of proposed changes to go in 2.0. Not all of these have to be breaking changes, this is more of a collection of major feature proposals to paint a picture of cocotb's future. Feel free to add new proposals or add inline comments in quote boxes.

# Custom Entry Points

Allow reuse of core components in non-idiomatic-cocotb ways. For example, alternative language implementations, alternative regression managers, startup customization (logging, test discovery, adding hooks, etc.).

* `GPI_USERS` (or commandeer `GPI_EXTRA`), loaded from the GPI, points to multiple GPI extensions (e.g. the `gpi_embed` library)
* `PYGPI_ENTRY_POINT` or `COCOTB_ENTRY_POINT`, loaded from `gpi_embed` points to Python entry point (e.g. `cocotb:_initialize_testbench`)

# GPI Extensions
* C++ layer event trigger for communication between GPI extensions and cocotb?
* GPI extension for clock generator (https://github.com/cocotb/cocotb/pull/2293)

# Scheduler Refactor - BREAKING

Listed as a single effort since they will likely have to be done all at once to work. They will also radically affect existing tests/examples/documentation.

* `await cocotb.start(coro)`
* `cocotb.start_soon(coro)`
* Tasks no longer cause test end when failing
* Deprecate or alias (with change in behavior) `cocotb.fork` to `cocotb.start_soon`
* `coro.kill()` throws `asyncio.CancelledError`
* `cocotb.shield` to mimic `asyncio.shield`
* `First` and `Combine` take unstarted coros
* Remove regression manager code from scheduler
* Run scheduler without a simulator (discussion in https://github.com/cocotb/cocotb/pull/1332)
* Change GPI to use cbNBASynch and cbAtEndOfSimTime

# BinaryValue Replacement - BREAKING

Going to frame this as a redesign of the datatypes used by cocotb handles to model HDL datatypes.
The "design" section leaves only the part that talks about that which affects the redesign of `BinaryValue`.

## Requirements

* types should support standalone usage
* should support get/set using cocotb handles
* should accurately model existing HDL datatypes (discrepancies between Verilog and VHDL datatypes aside)
    * 4-value `logic` type (simpler than `std_logic`) and 2-value `bit` type
    * physical types like `time`
    * `integer`, `natural`, etc.
    * `string`
    * `boolean`
    * `real`

## Design Considerations

* Performance
    * Use builtin Python types as much as possible
    * Make heavy use of `lru_cache`
    * Build benchmark tests using `pytest-benchmark`
* Testing
    * test with `pytest`
    * 100% code coverage should be easily possible
    * test against simulator's datatypes
* Build for Extensibility
    * Main repo will probably not contain *all* datatypes, so set the types up for easy extension

## Design

* `Logic` 4-value (`0`, `1`, `X`, `Z`) and `Bit` 2-value (`0`, `1`) datatype
    * represents a single unit of logic, not an array
    * supports construction from various literal values: `0`, `"Z"`, `True`, etc.
    * supports Python logical operators: `and`, `or`, `xor`, `not`
    * `Bit` as a subtype of `Logic`?
* Generic `Array` type
    * `collections.abc.Sequence`?
    * fixed size, unlike Python `list`s
    * supports user-configurable arbitrary indexing and slicing
    * heterogenous, like Python `list`s
    * iterable over the values and indexes
    * supports VHDL "null arrays"
* `LogicArray` and `BitArray`
    * subtype of `Array` type
    * homogenous, containing only `Logic` or `Bit`, respectively
    * supports construction from iterables of `Logic` and `Bit` literals
    * supports conversions to/from integers in multiple representations
    * supports bitwise operations: `and`, `or`, `xor`, `not`
    * supports reduce operations: `and_reduce`, `or_reduce`, `xor_reduce`
    * supports integer-like operators: `+`, `-`, etc?
        * only support on `BitArray?
        * support on `LogicArray` with `X` and `Z` using carry-chain semantics?
        * raise exception if non-`0`/`1` `LogicArray` is used with operators?
* Generic `Structure` type
    * `collections.abc.Mapping?`
    * supports structured data like records
    * supports indexed and optionally dot syntax
    * supports both anonymous and ahead-of-time definition

## Possible Extensions

* `signed` and `unsigned`
    * especially useful if we don't add support for integer-like operators to `LogicArray` and `BitArray`
    * subtype of `BitArray` or `LogicArray`?
    * implementation should allow for representation with Python `int` for fast math
        * how to support `X` and `Z` if we allow it? Dual representations?
    * supports well-defined integer operators: `+`, `-`, `*`, `/`, `%`, etc.
* `sfixed` and `ufixed`
    * subtype of `BitArray` (no `X` or `Z`)?
    * implementation should allow for representation with Python `int` for fast math
        * how to support `X` and `Z` if we allow it? Dual representations?
    * supports well-defined fixed point operators: `+`, `-`, `*`, `/`, `%`, `resize`, `reciprocal`, etc.
* `float`?
    * uses VHDL semantics

# GPI Enhancements

* Better presentation and handling of GPI errors (https://github.com/cocotb/cocotb/issues/1844)
* Allow multiple user callbacks mapped to GPI callback (https://github.com/cocotb/cocotb/issues/2208)
* Better document GPI external API (gpi.h)
* GPI-layer tests?

# HDL support

* `time` type support (https://github.com/cocotb/cocotb/issues/1233)
* Custom VHDL types (https://github.com/cocotb/cocotb/issues/2014)
* Packages (https://github.com/cocotb/cocotb/issues/1833)
