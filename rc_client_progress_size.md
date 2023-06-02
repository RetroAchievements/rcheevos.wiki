Calculates how much space is required to store the current state of the runtime.

### Syntax

```c
size_t rc_client_progress_size(
    rc_client_t* client
);
```

### Parameters

`client`

The `rc_client_t` containing a loaded game.

### Return value

The number of bytes required for a buffer passed to [[rc_client_serialize_progress]].

### Remarks

*Minimum version*: 11.0.0

### See also

[[rc_client_serialize_progress]]
