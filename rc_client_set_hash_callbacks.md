Allows the `rc_client_t` to provide custom functions for interacting with the file system or support custom media formats.

### Syntax

```c
void rc_client_set_hash_callbacks(
    rc_client_t* client,
    rc_hash_callbacks_t* callbacks
);
```

### Parameters

`client`

The `rc_client_t` to modify.

`callbacks`

The callback functions to pass to the `rc_hash_iterator_t` (see [rc_hash_callbacks_t](rc_hash_initialize_iterator#rc_hash_callbacks_t)).

### Remarks

*Minimum version*: 12.0.0

### See also

[[rc_client_begin_identify_and_load_game]]