Determines how much memory is required to call [[rc_runtime_serialize_progress]].

### Syntax

```c
uint32_t rc_runtime_progress_size(
    const rc_runtime_t* runtime,
    lua_State* L
);
```

### Parameters

`runtime`

Pointer to the runtime state object that will have its progress captured.

`L` (**NOT USED**)

A pointer to a `lua_State` that contains the LUA functions needed by the runtime. May be NULL if the runtime does not use LUA functions.

### Return value

The return value is a positive number indicating how many bytes are required to capture the state of the runtime.

### Remarks

*Minimum version*: 9.0.0

### See also

[[rc_runtime_serialize_progress]]

[[rc_runtime_deserialize_progress]]
