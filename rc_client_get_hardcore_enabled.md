Gets whether hardcore mode is enabled (on by default).

### Syntax

```c
void rc_client_get_hardcore_enabled(
    rc_client_t* client
);
```

### Parameters

`client`

The `rc_client_t` to modify.

### Returns

1 if hardcore mode is enabled, 0 if not.

### Remarks

*Minimum version*: 11.0.0

### See also

[[rc_client_set_hardcore_enabled]]
