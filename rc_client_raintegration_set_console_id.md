Specifies the console to use for the Unknown Game dialog and memory maps when a game cannot be identified.

### Syntax

```c
void rc_client_raintegration_set_console_id(
    rc_client_t* client,
    uint32_t console_id
);
```

### Parameters

`client`

The `rc_client_t` to associate the `console_id` to.

`console_id`

The unique identifier of the console associated to the game.

### Remarks

Should be called before attempting to load a game. If the game being loaded cannot be identified, the specified `console_id` will be used to populate the Unknown Game dialog and initialize the memory map. See [example](https://github.com/RetroAchievements/rcheevos/wiki/rc_client_raintegration#handling-unrecognized-games) in integration guide.

*Minimum version*: 11.3.0

### See also

[[rc_client_begin_load_game]]

[[rc_client_begin_load_raintegration]]
