There are fundamentally 4 states in the cocotb timing model. These states are usually repeated millions of times in a simulation. They are a simplification of the VPI, VHPI, and FLI's timing model by choosing the common subset of the most important states in those models. Like the VPI, VHPI, and FLI's timing model, cocotb's is organized around "time steps". A time step is a point in simulation time where events occurs: things "happen". For example, there is a time step that occurs on a rising clock edge, and the next time step is *typically* on the falling clock edge. There are more time steps if you have delayed assignments.

The states in order of appearance in a time step goes:
```
Beginning of Time Step ---> Value Change ---> Values Settle ---> End of Time Step
                               ^                            /
                                \__________________________/
```

cocotb provides timing triggers allowing the user to traverse simulation time and the time steps. 

### Beginning of Time Step

### Value Change

### Values Settle

### End of Time Step

### `Timer`

### `NextTimeStep`

### `Edge` / `RisingEdge` / `FallingEdge`

### `ReadWrite`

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