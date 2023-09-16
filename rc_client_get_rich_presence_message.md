Gets the current rich presence message.

### Syntax

```c
size_t rc_client_get_rich_presence_message(
    rc_client_t* client,
    char buffer[],
    size_t buffer_size
);
```

### Parameters

`client`

The `rc_client_t` containing a loaded game.

`buffer`

A buffer to populate with the current rich presence message.

`buffer_size`

The number of characters that the buffer can hold.

### Return value

The number of characters written to buffer.

### Remarks

*Minimum version*: 11.0.0

### See also

[[rc_client_get_achievement_info]]

[[rc_client_get_game_info]]

[[rc_client_has_rich_presence]]
