Parses the response for determining which achievements a user has previously unlocked.

### Syntax

```c
// 11.0+
int rc_api_process_fetch_user_unlocks_server_response(
    rc_api_fetch_user_unlocks_response_t* response,
    const rc_api_server_response_t* server_response
);

// [deprecated]
int rc_api_process_fetch_user_unlocks_response(
    rc_api_fetch_user_unlocks_response_t* response,
    const char* server_response
);
```

### Parameters

`response`

The `rc_api_fetch_user_unlocks_response_t` to construct.

`server_response`

The body of the HTTP response received from the server.

-----

```c
struct rc_api_fetch_user_unlocks_response_t
{
  unsigned* achievement_ids;
  unsigned num_achievement_ids;
  rc_api_response_t response;
};
```

`achievement_ids`

An array of achievement IDs previously unlocked by the user.

`num_achievement_ids`

The number of items in the `achievement_ids` array.

`response`

Common server-provided response information. Contains a `succeeded` flag, and an `error_message` field.

### Return value

If the function succeeds, the return value is `RC_OK`. Otherwise, the error code can be converted to a string using [[rc_error_str]].

* `RC_INVALID_JSON` - the response was not valid JSON.
* `RC_MISSING_VALUE` - one or more required fields was not found in the response.

### Remarks

The `rc_api_fetch_user_unlocks_response_t` must be destroyed by [[rc_api_destroy_fetch_user_unlocks_response]] when the caller is done with it.

*Minimum version*: 10.0.0

### See also

[[rc_api_init_fetch_user_unlocks_request]]

[[rc_api_destroy_fetch_user_unlocks_response]]