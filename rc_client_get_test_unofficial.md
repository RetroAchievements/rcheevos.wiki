Gets whether unofficial achievements will be activated (off by default).

### Syntax

```c
void rc_client_get_test_unofficial(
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

[[rc_client_set_test_unofficial]]
