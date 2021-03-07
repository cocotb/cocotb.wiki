There are fundamentally 4 states in the cocotb timing model.
These states are usually repeated millions of times in a simulation.
They are a simplification of the VPI, VHPI, and FLI's timing model by choosing the common subset of the most important states in those models.

Like the VPI, VHPI, and FLI's timing model, cocotb's is organized around "time steps".
A time step is a point in simulation time where events occurs: things "happen".
For example, there is a time step that occurs on a rising clock edge, and the next time step is *typically* on the falling clock edge.
There are more time steps if you have delayed assignments.

Like the other timing models, each time step is comprised of multiple "delta cycles".
Delta cycles are are when values change and sympathetic values are updated; themselves causing sympathetic values to change.
Each step of this repeated value resolving loop is a delta cycle.

cocotb provides Python timing "triggers" allowing the user to traverse simulation time and the time steps.
These triggers will cause the current cocotb coroutine to block until the condition becomes true by using the `await` syntax.

## The Time Step

A visual description of the time step according to cocotb's timing model:
```
Beginning of Time Step ---> Value Change ---> Values Settle ---> End of Time Step
                            ^                            /
                             \__________________________/
```

The time step starts in the "beginning of time step" state and ends in the "end of time step" state.
There is a cycle between the "value change" and "value settle" states that are the delta cycles.
We will go into detail in the sections below about each stage of the time step.

### Beginning of Time Step

The state begins the time step *before* any values have changed.
This is the state is where [`NextTimestep`](#nexttimestep) and [`Timer`](#timer) leave you after they return.
From this state you can read the stable values from the previous end of time step.
Writing values will cache the write until the beginning of the first [`ReadWrite`](#readwrite) phase.
You can register [`NextTimeStep`](#nexttimestep) trigger to move you to the next time step;
[`Timer`](#timer) to move to any arbitrary later time step;
[`Edge`, `RisingEdge`, or `FallingEdge`](#edge--risingedge--fallingedge) to move you to the next value change state where the requested value changes;
[`ReadWrite`](#readwrite) to move to the end of the first delta cycle;
or [`Readonly`](#readonly) to move to the end of the current time step.

### Value Change

This is the state where [`Edge`, `RisingEdge`, or `FallingEdge`](#edge--risingedge--fallingedge) will leave the user after returning.
There are potentially many of these states in a time step and they are not distinguishable.
There is no way to jump to any particular one of these states in a time step.
In this stage, you can read and write values on any signal.
Writes are cached until the beginning of the *next* [`ReadWrite`](#readwrite) stage.
You can register [`NextTimeStep`](#nexttimestep) trigger to move you to the next time step;
[`Timer`](#timer) to move to any arbitrary later time step;
[`Edge`, `RisingEdge`, or `FallingEdge`](#edge--risingedge--fallingedge) to move you to the next value change state where the requested value changes;
[`ReadWrite`](#readwrite) to move to end of the first delta cycle;
or [`Readonly`](#readonly) to move to the end of the current time step.

### Values Settle

This is the state where [`ReadWrite`](#readwrite) will leave the user after returning.
At the beginning of this stage, before any user Python code is entered, cached writes are flushed.
These writes may cause a new wave of [value changes](#value-change), creating a new delta cycle.
There are potentially many of these states in a time step and they are not distinguishable.
There is no way to jump to any particular one of these states in a time step.
In this stage, you can read and write values on any signal.
__(TODO What happens to writes? Do they get cached for the next cycle, or are they applied immediately?)__
You can register [`NextTimeStep`](#nexttimestep) trigger to move you to the next time step;
[`Timer`](#timer) to move to any arbitrary later time step;
[`Edge`, `RisingEdge`, or `FallingEdge`](#edge--risingedge--fallingedge) to move you to the next value change state where the requested value changes;
or [`Readonly`](#readonly) to move to the end of the current time step.
Registering [`ReadWrite`](#readwrite) in this stage *is not* well defined behavior, and may result in a Python exception at some point in the future.

### End of Time Step

The state where the [`ReadOnly`](#readonly) trigger leaves the user after it returns.
It is more or less equivalent to the [values settle](#values-settle) state, except no writes are allowed in this state;
meaning no new delta cycles will occur in this time step.
You can still freely read in this state.
You can register [`NextTimeStep`](#nexttimestep) trigger to move you to the next time step;
[`Timer`](#timer) to move to any arbitrary later time step;
[`Edge`, `RisingEdge`, or `FallingEdge`](#edge--risingedge--fallingedge) to move you to the next value change state where the requested value changes;
Registering [`ReadWrite`](#readwrite) or [`ReadOnly`](#readonly) in this stage *is not* well defined behavior, and may result in a Python exception at some point in the future.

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

`NextTimeStep` is like [`Timer`](#timer), except that it always leaves you at the beginning of the *next* time step.
The next time step could be any time afterwards, ***or never***.
It is only safe to use if there is a some scheduled behavior that will cause another time step to occur.
Use in other situations will result in undefined behavior.

### `Edge` / `RisingEdge` / `FallingEdge`

### `ReadWrite`

* cached writes always occur before cocotb code is run

### `ReadOnly`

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

## Verilator

Verilator is different. Expand on how that is...