Releases memory associated to an `rc_api_request_t` object.

### Syntax

```c
void rc_api_destroy_request(
    rc_api_request_t* request
);
```

### Parameters

`request`

The `rc_api_request_t` to destroy.

### Remarks

`rc_api_request_t` objects are initialized by the `rc_api_init_XXX_request` functions.

*Minimum version*: 10.0.0

### See also

[[rc_api_init_award_achievement_request]]

[[rc_api_init_fetch_game_data_request]]

[[rc_api_init_fetch_image_request]]

[[rc_api_init_fetch_user_unlocks_request]]

[[rc_api_init_login_request]]

[[rc_api_init_ping_request]]

[[rc_api_init_resolve_hash_request]]

[[rc_api_init_submit_lboard_entry_request]]