Gets whether spectator mode is enabled (off by default).

### Syntax

```c
void rc_client_get_spectator_mode_enabled(
    rc_client_t* client
);
```

### Parameters

`client`

The `rc_client_t` to modify.

### Returns

1 if spectator mode is enabled, 0 if not.

### Remarks

*Minimum version*: 11.0.0

### See also

[[rc_client_set_spectator_mode_enabled]]
