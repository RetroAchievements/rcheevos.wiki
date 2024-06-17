Releases memory associated to a `rc_api_fetch_game_titles_response_t` object.

### Syntax

```c
void rc_api_destroy_fetch_game_titles_response(
    rc_api_fetch_game_titles_response_t* response
);
```

### Parameters

`response`

The `rc_api_fetch_game_titles_response_t` to destroy.

### Remarks

`rc_api_fetch_game_titles_response_t` objects are initialized by the [[rc_api_process_fetch_game_titles_server_response]] function.

*Minimum version*: 11.4.0

### See also

[[rc_api_init_fetch_game_titles_request]]

[[rc_api_process_fetch_game_titles_server_response]]
