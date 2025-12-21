Releases resources associated to a `rc_client_game_title_list_t` object (including the `rc_client_game_title_list_t` object) created by [[rc_client_fetch_game_titles_callback_t]].

### Syntax

```c
void rc_client_destroy_game_title_list(
    rc_client_game_title_list_t* list
);
```

### Parameters

`list`

The `rc_client_game_title_list_t` instance to destroy.

### Remarks

*Minimum version*: 12.2.0

### See also

[[rc_client_fetch_game_titles_callback_t]]
