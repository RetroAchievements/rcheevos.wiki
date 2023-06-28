Gets the URL for a game's badge image.

### Syntax

```c
int rc_client_game_get_image_url(
    const rc_client_game_t* game,
    char buffer[],
    size_t buffer_size
);
```

### Parameters

`game`

The `rc_client_game_t` retrieved from [[rc_client_get_game_info]].

`buffer`

A buffer to populate with the URL.

`buffer_size`

The number of characters that the buffer can hold.

### Return value

RC_OK on success, or RC_INVALID_STATE if `game` or `buffer` is not provided.

### Remarks

*Minimum version*: 11.0.0

### See also

[[rc_client_get_game_info]]
