Fetches a list of leaderboard entries from the server centered around the logged in user.

### Syntax

```c
void rc_client_begin_fetch_leaderboard_entries_around_user(
    rc_client_t* client,
    uint32_t leaderboard_id,
    uint32_t count,
    rc_client_fetch_leaderboard_entries_callback_t callback
);
```

### Parameters

`client`

The `rc_client_t` to use to fetch the leaderboard entries.

`leaderboard_id`

The unique identifier of the leaderboard to query.

`count`

The number of entries to retrieve.

`callback`

Function to call when the list is available.

-----

### rc_client_callback_t

```c
void (*rc_client_fetch_leaderboard_entries_callback_t)(
    int result,
    const char* error_message,
    rc_client_leaderboard_entry_list_t* list,
    rc_client_t* client
);
```

`result`

RC_OK on success, or an error code indicating the failure.

| result | problem |
| ------ | ------- |
| RC_OK | Game was successfully loaded. |
| RC_LOGIN_REQUIRED | A user must be logged in. |
| RC_INVALID_STATE | Generic failure. See `error_message` for details. |
| RC_INVALID_JSON | Server response could not be processed. |
| RC_MISSING_VALUE | Server response was not complete. |
| RC_API_FAILURE | Error occurred on the server. See `error_message` for details. |
| RC_OUT_OF_MEMORY | Memory could not be allocated to hold the response. |

`error_message`

NULL on success, or a message related to a non-successful result.

`list`

Pointer to a `rc_client_leaderboard_entry_list_t` object containing the requested entries for the leaderboard.

It must be released by calling [[rc_client_destroy_leaderboard_entry_list]].

`client`

The `rc_client_t` that was handling the load game attempt.

### Remarks

The `rc_client_leaderboard_list_t` instance created by this function must be released by calling [[rc_client_destroy_leaderboard_entry_list]].

The user's entry should be centered in the returned list unless the user is very near the top or bottom of the list. If 10 entries are requested, the user should be the fifth entry unless they are in the top five or bottom five users for the leaderboard.

*Minimum version*: 11.0.0

### See also

[[rc_client_begin_fetch_leaderboard_entries]]

[[rc_client_destroy_leaderboard_entry_list]]

[[rc_client_leaderboard_entry_get_user_image_url]]
