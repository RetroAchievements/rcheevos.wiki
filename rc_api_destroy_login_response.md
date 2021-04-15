Releases memory associated to a `rc_api_login_response_t` object.

### Syntax

```c
void rc_api_destroy_login_response(
    rc_api_login_response_t* response
);
```

### Parameters

`response`

The `rc_api_login_response_t` to destroy.

### Remarks

`rc_api_login_response_t` objects are initialized by the [[rc_api_process_login_response]] function.

*Minimum version*: 10.0.0

### See also

[[rc_api_init_login_request]]

[[rc_api_process_login_response]]
