Constructs an `rc_api_request_t` for fetching the games associated to a console.

### Syntax

```c
int rc_api_init_fetch_games_list_request(
    rc_api_request_t* request,
    const rc_api_fetch_games_list_request_t* api_params
);

// 12.0+ (alternate)
int rc_api_init_fetch_games_list_request_hosted(
    rc_api_request_t* request,
    const rc_api_fetch_games_list_request_t* api_params,
    const rc_api_host_t* host
);
```

### Parameters

`request`

The `rc_api_request_t` to construct.

`api_params`

Pointer to a `rc_api_fetch_games_list_request_t` object containing the parameters for the fetch game list request.

`host` (Minimum version: 12.0.0)

Pointer to a `rc_api_host_t` object containing custom host information.

-----

```c
struct rc_api_fetch_games_list_request_t
{
  unsigned console_id;
};
```

`console_id`

The unique identifier of the console to query for known games.

### Return value

If the function succeeds, the return value is `RC_OK`. Otherwise, the error code can be converted to a string using [[rc_error_str]].

* `RC_INVALID_STATE` - one or more required parameters was not provided.
* `RC_OUT_OF_MEMORY` - enough memory could not be allocated to complete the operation.

### Remarks

The `rc_api_request_t` must be destroyed by [[rc_api_destroy_request]] after the HTTP request has been made.

*Minimum version*: 10.2.0

### See also

[[rc_api_destroy_request]]

[[rc_api_process_fetch_games_list_response]]

[[rc_api_destroy_fetch_games_list_response]]
