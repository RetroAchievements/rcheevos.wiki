Releases memory associated to a `rc_api_fetch_all_user_progress_response_t` object.

### Syntax

```c
void rc_api_destroy_fetch_all_user_progress_response(
    rc_api_fetch_all_user_progress_response_t* response
);
```

### Parameters

`response`

The `rc_api_fetch_all_user_progress_response_t` to destroy.

### Remarks

`rc_api_fetch_all_user_progress_response_t` objects are initialized by the [[rc_api_process_fetch_all_user_progress_server_response]] function.

*Minimum version*: 12.0.0

### See also

[[rc_api_init_fetch_all_user_progress_request]]

[[rc_api_process_fetch_all_user_progress_server_response]]
