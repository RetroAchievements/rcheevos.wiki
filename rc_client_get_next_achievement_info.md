Allows asking for the next achievement in a list without having to call [[rc_client_create_achievement_list]]. 

By calling this when an achievement is unlocked, the client can predict which achievement is most likely to unlock next and prefetch the image for it, without having to prefetch all the images. This relies on the achievement list being sorted more-or-less in the order they will be unlocked.

### Syntax

```c
const rc_client_achievement_t* rc_client_get_next_achievement_info(
    rc_client_t* client,
    const rc_client_achievement_t* achievement,
    int bucket
);
```

### Parameters

`client`

The `rc_client_t` containing a loaded game.

`achievement`

The achievement preceding the expected return value. If NULL, the first achievement matching the specified `bucket` will be returned.

`bucket`

The (bucket)[https://github.com/RetroAchievements/rcheevos/wiki/rc_client_create_achievement_list#rc_client_achievement_bucket_t] to match when looking for the next achievement.

### Return value

A pointer to the next achievement matching the specified bucket, or NULL if no more matches are found.

### Remarks

*Minimum version*: 12.3.0

### See also

[[rc_client_create_achievement_list]]

[[rc_client_get_achievement_info]]
