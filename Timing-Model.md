(See also: https://github.com/cocotb/cocotb/wiki/cocotb-Internals)

There are fundamentally 4 states in the cocotb timing model.
These states are usually repeated millions of times in a simulation.
They are a simplification of the VPI, VHPI, and FLI's timing model by choosing the common subset of the most important states in those models.

Like the VPI, VHPI, and FLI's timing model, cocotb's is organized around "time steps".
A time step is a point in simulation time where events occurs: things "happen".
For example, there is a time step that occurs on a rising clock edge, and the next time step is *typically* on the falling clock edge.
There are more time steps if you have delayed assignments.
Moving between time steps will increase simulation time.

Like the other timing models, each time step is comprised of multiple "delta cycles".
Delta cycles are are when values change and sympathetic values are updated; themselves causing sympathetic values to change.
Each step of this repeated value resolving loop is a delta cycle.
Delta cycles take no simulation time, they are instantaneous.

cocotb provides Python timing "triggers" allowing the user to traverse the simulation execution.
`await`ing these triggers will cause the current cocotb coroutine to block until the condition becomes true.

## The Time Step

A visual description of the time step according to cocotb's timing model:
```
Beginning of Time Step ---> Value Change ---> Values Settle ---> End of Time Step
                            ^                            /
                             \__________________________/
```

The time step starts in the "beginning of time step" state and ends in the "end of time step" state.
There is a loop between the "value change" and "value settle" states; this represents the delta cycle.
We will go into detail in the sections below about each stage of the time step.

### Beginning of Time Step

The state begins the time step *before* any values have changed.
This is the state is where [`NextTimeStep`](#nexttimestep) and [`Timer`](#timer) leave you after they return.
From this state you can read the stable values from the end of the previous time step.
Writing values in this state will cause the writes to be cached until the beginning of the first [`ReadWrite`](#readwrite) phase.
You can register the following triggers in this stage:
* [`NextTimeStep`](#nexttimestep) trigger to move you to the [beginning of the next time step](#beginning-of-time-step).
* [`Timer`](#timer) to move to the [beginning of any following time step](#beginning-of-time-step).
* [`Edge`, `RisingEdge`, or `FallingEdge`](#edge--risingedge--fallingedge) to move you to the next [value change](#value-change) state where the requested value changes.
* [`ReadWrite`](#readwrite) to move to the [end of the first delta cycle](#values-settle).
* [`ReadOnly`](#readonly) to move to the [end of the current time step](#end-of-time-step).

### Value Change

This is the state where [`Edge`, `RisingEdge`, or `FallingEdge`](#edge--risingedge--fallingedge) will leave the user after returning.
There are 0 or more these states in a time step and they are not distinguishable.
There is no way to jump to any particular one of these states in a time step.
In this stage, you can read and write values on any signal.
Writes are cached until the beginning of the *next* [`ReadWrite`](#readwrite) stage.
You can register the following triggers in this stage:
* [`NextTimeStep`](#nexttimestep) trigger to move you to the [beginning of the next time step](#beginning-of-time-step).
* [`Timer`](#timer) to move to the [beginning of any following time step](#beginning-of-time-step).
* [`Edge`, `RisingEdge`, or `FallingEdge`](#edge--risingedge--fallingedge) to move you to the next [value change](#value-change) state where the requested value changes.
* [`ReadWrite`](#readwrite) to move to the [end of the current delta cycle](#values-settle).
* [`Readonly`](#readonly) to move to the [end of the current time step](#end-of-time-step).

### Values Settle

This is the state where [`ReadWrite`](#readwrite) will leave the user after returning.
At the beginning of this stage, before any user Python code is entered, cached writes are flushed.
These writes may cause a new wave of [value changes](#value-change), creating a new delta cycle.
There are 0 or more of these states in a time step, but exactly one for each [values change](#values-change) state, and they are not distinguishable.
There is no way to jump to any particular one of these states in a time step.
In this stage, you can read and write values on any signal.
__(TODO What happens to writes? Do they get cached for the next cycle, or are they applied immediately?)__
You can register the following triggers in this stage:
* [`NextTimeStep`](#nexttimestep) trigger to move you to the [beginning of the next time step](#beginning-of-time-step).
* [`Timer`](#timer) to move to the [beginning of any following time step](#beginning-of-time-step).
* [`Edge`, `RisingEdge`, or `FallingEdge`](#edge--risingedge--fallingedge) to move you to the next [value change](#value-change) state where the requested value changes.
* [`ReadWrite`](#readwrite) to move to the [end of the current delta cycle](#values-settle).
* [`Readonly`](#readonly) to move to the [end of the current time step](#end-of-time-step).

**Note**: Registering [`ReadWrite`](#readwrite) in this stage ***is not*** well defined behavior, and may result in a Python exception at some point in the future.

### End of Time Step

The state where the [`ReadOnly`](#readonly) trigger leaves the user after it returns.
It is more or less equivalent to the last [values settle](#values-settle) state in a time step, except no writes are allowed in this state;
meaning no new delta cycles can occur.
You can still freely read in this state.
You can register the following triggers in this stage:
* [`NextTimeStep`](#nexttimestep) trigger to move you to the [beginning of the next time step](#beginning-of-time-step).
* [`Timer`](#timer) to move to the [beginning of any following time step](#beginning-of-time-step).
* [`Edge`, `RisingEdge`, or `FallingEdge`](#edge--risingedge--fallingedge) to move you to the next [value change](#value-change) state where the requested value changes.

**Note**: Registering [`ReadWrite`](#readwrite) or [`ReadOnly`](#readonly) in this stage ***is not*** well defined behavior, and may result in a Python exception at some point in the future.

## Timing Triggers

### `Timer`

The `Timer` trigger allows the user to jump forward in simulation time arbitrarily.
It will always leave the user at a [beginning of time step](#beginning-of-time-step).
You cannot move backwards in time, meaning negative and `0` time values are not permissible.
`Timer(0)` warns but does not raise because it has been used in many tests in the past.
It is only *potentially* valid while in the [beginning of time step](#beginning-of-time-step) state, effectively becoming a no-op.
Other uses result in undefined behavior (including simulator crashes!).
`Timer` cannot be used to move between delta cycles, only between time steps.

### `NextTimeStep`

`NextTimeStep` is like [`Timer`](#timer), except that it always leaves you at the [beginning of the *next* time step](#beginning-of-time-step).
The next time step could be at any simulation time thereafter, ***or never***.
It is only safe to use if there is a some scheduled behavior that will cause another time step to occur.
Using `NextTimeStep` in other situations will result in undefined behavior.

### `Edge` / `RisingEdge` / `FallingEdge`

The edge triggers (`Edge`, `RisingEdge`, and `FallingEdge`) allow the user to block a cocotb coroutine until a signal changes value at some point in the future.
An edge trigger leaves the user at the [beginning of a delta cycle](#value-change), *before* sympathetic signals change.
That point in the future *may* be in a different delta cycle in the same time step, in a different time step, ***or never***.
Using an edge trigger on a signal that will never change value will result in undefined behavior.
Using a flip-flop as example, after an `await RisingEdge(dut.clk)`, `dut.clk` will be `1`, but the output will remain the previous value.
If you want to see the updated output, wait until [`ReadWrite`](#readwrite) or [`ReadOnly`](#readonly) before reading the values.

### `ReadWrite`

`ReadWrite` allows the user to synchronize with the [end of the current delta cycle](#values-settle).
At the end of the delta cycle, all value changes will be in their fully resolved state since the last value change.
This can be useful when trying to react combinationally to a registered signal; see the example below

```python
while True:
    await RisingEdge(dut.clk)
    await ReadWrite()
    dut.valid.value = 0
    if dut.ready.value == 1:
        dut.valid.value = 1
```

As an alternative to the following, which is susceptible to glitches on `dut.ready`.

```python
while True:
    await RisingEdge(dut.ready)
    dut.valid.value = 1
    await FallingEdge(dut.ready)
    dut.valid.value = 0
```

**Note**: Waiting on `ReadWrite` again after a `ReadWrite` will result in undefined behavior and may one day result in a Python exception.

### `ReadOnly`

`ReadOnly` allows to user to jump to the [end of the time step](#end-of-time-step);
viewing the final values before simulation time is consumed.
This may be necessary if you wish to sample a signal whose value glitches (changes value in multiple delta cycles).

**Note**: Waiting on `ReadWrite` or `ReadOnly` after a `ReadOnly` will result in undefined behavior and may one day result in a Python exception.

## State Transitions

```
N := time step
M := delta cycle

BEGIN{N} ->
    BEGIN{>N} : Timer/NextTimeStep
    CHANGE{>=N}{M} : Edge/RisingEdge/FallingEdge
    SETTLE{N}{0} : ReadWrite
    END{N} : ReadOnly

CHANGE{N}{M} ->
    BEGIN{>N} : Timer/NextTimeStep
    CHANGE{N}{>M} : Edge/RisingEdge/FallingEdge
    CHANGE{>N}{M} : Edge/RisingEdge/FallingEdge
    SETTLE{N}{M} : ReadWrite
    END{N} : ReadOnly

SETTLE{N}{M} -> 
    BEGIN{>N} : Timer/NextTimeStep
    CHANGE{N}{>M} : Edge/RisingEdge/FallingEdge
    CHANGE{>N}{M} : Edge/RisingEdge/FallingEdge
    END{N} : ReadOnly

END{N} ->
    BEGIN{>N} : Timer/NextTimeStep
```

## `setimmediatevalue`

Normal writes in cocotb of the form `dut.handle.value = 1` are cached until the start of the [value change](#value-change) state, such that if you read the signal value immediately following a normal value set, you would read the previous value. Using `setimmediatevalue` to set a signal's value changes the value immediately, such that if you read the signal value immediately following a call to `setimmediatevalue`, you would read the value you just wrote. Using `setimmediatevalue` to set signal values can lead to race conditions and should be avoided in general. It is most useful at the beginning of a test to initialize signals with no initial value to prevent asserts or warnings associated with non-0/1 signal values.

## Verilator

__TODO Verilator is different. Expand on how that is...__