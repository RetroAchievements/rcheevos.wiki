Gets a brief description of what the player is currently doing.

### Syntax

```c
const char* rc_runtime_get_richpresence(
    rc_runtime_t* runtime
);
```

### Parameters

`runtime`

Pointer to the `rc_runtime_t` state.

### Return value

Pointer to a string that can be displayed or logged.

### Remarks

The rich presence string is only updated by [[rc_runtime_do_frame]] every 60 frames (roughly once per second).

*Minimum version*: 9.0.0

### See also

[[rc_runtime_activate_richpresence]]

[[rc_runtime_do_frame]]