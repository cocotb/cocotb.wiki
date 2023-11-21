List of major proposed changes to go into the next major version of cocotb. Not all of these have to be breaking changes, this is more of a collection of major feature proposals to paint a picture of cocotb's future. Feel free to add new proposals or add inline comments in quote boxes (with your name/ID).

# Custom Entry Points

Allow reuse of core components in non-idiomatic-cocotb ways. For example, alternative language implementations, alternative regression managers, startup customization (logging, test discovery, adding hooks, etc.).

- [ ] `GPI_USERS` (or commandeer `GPI_EXTRA`), loaded from the GPI, points to multiple GPI extensions (e.g. the `gpi_embed` library)
- [X] `PYGPI_ENTRY_POINT` or `COCOTB_ENTRY_POINT`, loaded from `gpi_embed` points to Python entry point (e.g. `cocotb:_initialize_testbench`) ([#2484](https://github.com/cocotb/cocotb/pull/2484)).

# GPI Extensions
* C++ layer event trigger for communication between GPI extensions and cocotb?
* GPI extension for clock generator (https://github.com/cocotb/cocotb/pull/2293)

# Scheduler Refactor - BREAKING

Listed as a single effort since they will likely have to be done all at once to work. They will also radically affect existing tests/examples/documentation.

* [X] `await cocotb.start(coro)`
* [X] `cocotb.start_soon(coro)`
* [ ] Tasks no longer cause test end when failing
* [X] Deprecate or alias (with change in behavior) `cocotb.fork` to `cocotb.start_soon`
* [ ] `coro.kill()` throws `asyncio.CancelledError`
* [ ] `cocotb.shield` to mimic `asyncio.shield`
* [ ] `First` and `Combine` take unstarted coros
* [X] Remove regression manager code from scheduler
* [ ] Run scheduler without a simulator (discussion in https://github.com/cocotb/cocotb/pull/1332)
* [ ] Change GPI to use cbNBASynch and cbAtEndOfSimTime

# BinaryValue Replacement - BREAKING

See the [`BinaryValue` Replacemant Proposal](https://github.com/cocotb/cocotb/wiki/BinaryValue-Replacement-Proposal).

# GPI Enhancements

* Better presentation and handling of GPI errors (https://github.com/cocotb/cocotb/issues/1844)
* Allow multiple user callbacks mapped to GPI callback (https://github.com/cocotb/cocotb/issues/2208)
* Better document GPI external API (gpi.h)
* GPI-layer tests?

# HDL support

* `time` type support (https://github.com/cocotb/cocotb/issues/1233)
* Custom VHDL types (https://github.com/cocotb/cocotb/issues/2014)
* Packages (https://github.com/cocotb/cocotb/issues/1833)

# Python Test Runner (Makefile Replacement)

See the [Python Test Runner Proposal](https://github.com/cocotb/cocotb/wiki/Python-Test-Runner-Proposal).