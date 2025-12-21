Releases resources associated to a `rc_client_all_user_progress_t` object (including the `rc_client_all_user_progress_t` object) created by [[rc_client_begin_fetch_all_user_progress]].

### Syntax

```c
void rc_client_destroy_all_user_progress(
    rc_client_all_user_progress_t* list
);
```

### Parameters

`list`

The `rc_client_all_user_progress_t` instance to destroy.

### Remarks

*Minimum version*: 12.0.0

### See also

[[rc_client_begin_fetch_all_user_progress]]
