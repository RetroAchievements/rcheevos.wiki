Releases resources associated to a `rc_client_t` object (including the `rc_client_t` object) created by [[rc_client_create]].

### Syntax

```c
void rc_client_destroy(
    rc_client_t* client
);
```

### Parameters

`client`

The `rc_client_t` instance to destroy.

### Remarks

Also destroys any nested objects (user data, game data, etc). The pointer (and any nested object pointers) are invalid after this call and should not be used.

*Minimum version*: 11.0.0

### See also

[[rc_client_create]]
