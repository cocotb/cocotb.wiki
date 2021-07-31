Cross-ref [#2059](https://github.com/cocotb/cocotb/issues/2059) for the justification and some initial design work.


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
* should pass type checks with mypy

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

## Typing with mypy

The implementation should be type checked with mypy "strict" with minimal usage of explicit `Any`.
Users should be able to use this typing information to check the validity of their own programs.

## Implementation Notes

* `Logic` and `Bit` ([#2485](https://github.com/cocotb/cocotb/pull/2485))
* `Array` and `Range` ([#2510](https://github.com/cocotb/cocotb/pull/2510))
* `LogicArray` and `BitArray` ([#2514](https://github.com/cocotb/cocotb/pull/2514))
