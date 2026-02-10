Gets the URL for an achievement's image.

### Syntax

```c
int rc_client_achievement_get_image_url(
    const rc_client_achievement_t* achievement,
    int state,
    char buffer[],
    size_t buffer_size
);
```

### Parameters

`achievement`

The `rc_client_achievement_t` retrieved from [[rc_client_get_achievement_info]] or [[rc_client_create_achievement_list]].

May be NULL to retrieve the URL for the placeholder badge image.

`state`

The state of the achievement badge to generate a URL for (usually `achievement->state`). 

RC_ACHIEVEMENT_STATE_UNLOCKED will generate the URL for the unlocked (colorized) version of the badge. Any other state will generate the URL for the locked (greyscale) version of the badge.

`buffer`

A buffer to populate with the URL.

`buffer_size`

The number of characters that the buffer can hold.

### Return value

RC_OK on success, RC_INVALID_STATE if `achievement` or `buffer` is not provided, or RC_INSUFFICIENT_BUFFER if `buffer_size` is not large enough.

### Remarks

*Minimum version*: 11.0.0

NOTE: As of 12.0.0, this function just copies the string from the `badge_url` field of the [[rc_client_get_achievement_info]] structure. As such, you can just use that directly instead of calling this function.

### See also

[[rc_client_get_achievement_info]]
