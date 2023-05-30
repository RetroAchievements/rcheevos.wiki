Associates external data to the `rc_client_t` object that can be retrieved via [[rc_client_get_userdata]] in the various callbacks.

### Syntax

```c
void rc_client_set_userdata(
    rc_client_t* client,
    void* userdata
);
```

### Parameters

`client`

The `rc_client_t` to modify.

`userdata`

A pointer to custom data that can be retrieved in callbacks.

### Remarks

The `rc_client_t` only holds the pointer reference. The caller is responsible for ensuring the data is scoped such that it will be available when the callback is called. The caller is also responsible for allocating/deallocating the data if necessary.

*Minimum version*: 11.0.0

### See also

[[rc_client_get_userdata]]