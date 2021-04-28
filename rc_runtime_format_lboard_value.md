Converts a score returned by one of the `RC_RUNTIME_EVENT_LBOARD_` events into a displayable string.

### Syntax

```c
int rc_runtime_format_lboard_value(
    void* buffer,
    int size,
    int value,
    int format
);
```

### Parameters

`buffer`

A block of memory where the display string should be written.

`size`

The size of the block of memory pointed at by `buffer`.

`value`

The unformatted value

`format`

The format to apply to the value. This is provided by the server in the [`rc_api_leaderboard_definition_t`](rc_api_process_fetch_game_data_response) structure.

### Return value

If the function succeeds, the return value is `RC_OK`. Otherwise, the error code can be converted to a string using [[rc_error_str]].

*Minimum version*: 10.0.0

### See also

[[rc_api_process_fetch_game_data_response]]

[[rc_runtime_do_frame]]