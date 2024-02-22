Provides a callback for getting the name of the currently loaded game.

### Syntax

```c
void rc_client_raintegration_set_get_game_name_function(
    rc_client_t* client,
    rc_client_raintegration_get_game_name_func_t handler
);
```

### Parameters

`client`

The `rc_client_t` to associate the `handler` to.

`handler`

Function to call to get the name of the currently loaded game.

-----

### rc_client_raintegration_get_game_name_func_t 

```c
void (*rc_client_raintegration_get_game_name_func_t )(
    char* buffer,
    uint32_t buffer_size,
    rc_client_t* client
);
```

`buffer`

A pointer to a buffer that should be filled with the game name.

`num_bytes`

The number of characters that can be written to `buffer`.

`client`

The `rc_client_t` that's requesting the data.

### Remarks

The game name returned is usually just the filename without the path or extension.

*Minimum version*: 11.2.0

### See also

[[rc_client_begin_load_raintegration]]
