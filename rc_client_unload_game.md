Releases resources associated to an active game.

### Syntax

```c
void rc_client_unload_game(
    rc_client_t* client
);
```

### Parameters

`client`

The `rc_client_t` managing the game.

### Remarks

Also destroys any nested objects (achievements, leaderboards, etc).

*Minimum version*: 11.0.0

### See also

[[rc_client_begin_identify_and_load_game]]

[[rc_client_begin_load_game]]

[[rc_client_get_game_info]]
