Releases resources associated to a `rc_client_achievement_list_t` object (including the `rc_client_achievement_list_t` object) created by [[rc_client_create_achievement_list]].

### Syntax

```c
void rc_client_destroy_achievement_list(
    rc_client_achievement_list_t* list
);
```

### Parameters

`list`

The `rc_client_achievement_list_t` instance to destroy.

### Remarks

*Minimum version*: 11.0.0

### See also

[[rc_client_create_achievement_list]]
