Constructs an `rc_api_request_t` for fetching all known hashes for a console.

### Syntax

```c
int rc_api_init_fetch_hash_library_request(
    rc_api_request_t* request,
    const rc_api_fetch_hash_library_request_t* api_params
);

int rc_api_init_fetch_hash_library_request_hosted(
    rc_api_request_t* request,
    const rc_api_fetch_hash_library_request_t* api_params,
    const rc_api_host_t* host
);
```

### Parameters

`request`

The `rc_api_request_t` to construct.

`api_params`

Pointer to a `rc_api_fetch_hash_library_request_t` object containing the parameters for the followed users request.

`host` (Minimum version: 12.0.0)

Pointer to a `rc_api_host_t` object containing custom host information.

-----

```c
struct rc_api_fetch_hash_library_request_t
{
  uint32_t console_id;
};
```

`console_id`

Unique identifier of the console to query.

### Return value

If the function succeeds, the return value is `RC_OK`. Otherwise, the error code can be converted to a string using [[rc_error_str]].

* `RC_INVALID_STATE` - one or more required parameters was not provided.
* `RC_OUT_OF_MEMORY` - enough memory could not be allocated to complete the operation.

### Remarks

The `rc_api_request_t` must be destroyed by [[rc_api_destroy_request]] after the HTTP request has been made.

*Minimum version*: 12.0.0

### See also

[[rc_api_destroy_request]]

[[rc_api_process_fetch_hash_library_server_response]]

[[rc_api_destroy_fetch_hash_library_response]]
