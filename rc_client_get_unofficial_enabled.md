Gets whether unofficial achievements will be activated (off by default).

### Syntax

```c
int rc_client_get_unofficial_enabled(
    rc_client_t* client
);
```

### Parameters

`client`

The `rc_client_t` to modify.

### Returns

1 if unofficial achievements are enabled, 0 if not.

### Remarks

*Minimum version*: 11.0.0

### See also

[[rc_client_set_unofficial_enabled]]
