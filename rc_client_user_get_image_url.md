Gets the URL for a user's profile picture.

### Syntax

```c
int rc_client_user_get_image_url(
    const rc_client_user_t* user,
    char buffer[],
    size_t buffer_size
);
```

### Parameters

`user`

The `rc_client_user_t` retrieved from [[rc_client_get_user_info]].

`buffer`

A buffer to populate with the URL.

`buffer_size`

The number of characters that the buffer can hold.

### Return value

RC_OK on success, RC_INVALID_STATE if `user` or `buffer` is not provided, or RC_INSUFFICIENT_BUFFER if `buffer_size` is not large enough.

### Remarks

*Minimum version*: 11.0.0

NOTE: As of 12.0.0, this function just copies the string from the `avatar_url` field of the [[rc_client_get_user_info]] structure. As such, you can just use that directly instead of calling this function.

### See also

[[rc_client_get_user_info]]
