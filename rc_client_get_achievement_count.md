Gets the total number of achievements matching the specified category for the loaded game.

### Syntax

```c
uint32_t rc_client_get_achievement_count(
    const rc_client_t* client,
    int category
);
```

### Parameters

`client`

The `rc_client_t` containing a loaded game.

`category`

The category of achievements to count.

Valid values are `RC_CLIENT_ACHIEVEMENT_CATEGORY_CORE`, `RC_CLIENT_ACHIEVEMENT_CATEGORY_UNOFFICIAL`, and `RC_CLIENT_ACHIEVEMENT_CATEGORY_CORE_AND_UNOFFICIAL`.

### Return value

The number of matching achievements found, including inactive and disabled achievements.

### Remarks

*Minimum version*: 11.0.0

### See also

[[rc_client_create_achievement_list]]

[[rc_client_get_user_game_summary]]