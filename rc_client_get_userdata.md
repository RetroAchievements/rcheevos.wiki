Gets external data previously attachedto the rc_client_t by [[rc_client_set_userdata]].

### Syntax

```c
void* rc_client_get_userdata(
    rc_client_t* client
);
```

### Parameters

`client`

The `rc_client_t` to modify.

### Returns

Pointer provided by a previous call to [[rc_client_set_userdata]].

### Remarks

*Minimum version*: 11.0.0

### See also

[[rc_client_set_userdata]]
