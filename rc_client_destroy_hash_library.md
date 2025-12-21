Releases resources associated to a `rc_client_hash_library_t` object (including the `rc_client_hash_library_t` object) created by [[rc_client_begin_fetch_hash_library]].

### Syntax

```c
void rc_client_destroy_hash_library(
    rc_client_hash_library_t* list
);
```

### Parameters

`list`

The `rc_client_hash_library_t` instance to destroy.

### Remarks

*Minimum version*: 12.0.0

### See also

[[rc_client_begin_fetch_hash_library]]
