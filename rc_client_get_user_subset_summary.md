Gets a breakdown of the number of achievements in a loaded subset, and how many the user has unlocked in the current [hardcore mode](rc_client_get_hardcore_enabled).

### Syntax

```c
void rc_client_get_user_subset_summary(
    const rc_client_t* client,
    uint32_t subset_id,
    rc_client_user_game_summary_t* summary
);
```

### Parameters

`client`

The `rc_client_t` containing a loaded game.

`subset_id`

The unique identifier of the subset to get additional information about.

`summary`

A pointer to a [`rc_client_user_game_summary_t`](rc_client_get_user_game_summary#rc_client_user_game_summary_t) to populate.

### Remarks

*Minimum version*: 12.1.0

### See also

[[rc_client_get_user_game_summary]]
