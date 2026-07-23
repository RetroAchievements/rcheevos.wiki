Fetches a list of games for a system.

### Syntax

```c
rc_client_async_handle_t* rc_client_begin_fetch_game_list(
    rc_client_t* client,
    uint32_t console_id,
    rc_client_fetch_game_list_callback_t callback,
    void* callback_userdata
);
```

### Parameters

`client`

The `rc_client_t` to use to fetch the leaderboard entries.

`console_id`

Unique identifier of the system to query.

`callback`

Function to call when the list is available.

`callback_userdata`

Additional information to pass to the `callback` function.

### Returns

Pointer to an `rc_client_async_handle_t` that can be passed to [[rc_client_abort_async]] to cancel the user progress query request. The `rc_client_async_handle_t` is invalid after `callback` has been called.

-----

### rc_client_fetch_game_list_callback_t

```c
void (*rc_client_fetch_game_titles_callback_t)(
    int result,
    const char* error_message,
    rc_client_game_list_t* list,
    rc_client_t* client,
    void* userdata
);
```

`result`

RC_OK on success, or an error code indicating the failure.

| result | problem |
| ------ | ------- |
| RC_OK | Game list entries were successfully retrieved. |
| RC_INVALID_STATE | Generic failure. See `error_message` for details. |
| RC_INVALID_JSON | Server response could not be processed. |
| RC_MISSING_VALUE | Server response was not complete. |
| RC_API_FAILURE | Error occurred on the server. See `error_message` for details. |
| RC_OUT_OF_MEMORY | Memory could not be allocated to hold the response. |

`error_message`

NULL on success, or a message related to a non-successful result.

`list`

Pointer to a `rc_client_game_list_t` object containing the requested game information.

It must be released by calling [[rc_client_destroy_game_list]].

Will be NULL if an error occurred.

`client`

The `rc_client_t` that was handling the load game attempt.

`userdata`

A client provided pointer passed to the begin function as `callback_userdata`.

-----

### rc_client_game_list_t

```c
typedef struct rc_client_game_list_t{
  rc_client_game_list_entry_t* entries;
  uint32_t num_entries;
} rc_client_game_list_t;
```

`entries`

An array of game entries.

`num_entries`

The number of entries in the `entries` array.

-----

### rc_client_game_list_entry_t

```c
typedef struct rc_client_game_list_entry_t{
  uint32_t id;
  uint32_t num_achievements;
  uint32_t num_leaderboards;
  uint32_t points;
  const char* name;
  const char* image_name;
  const char* image_url;
  const char** supported_hashes;
  const char** unsupported_hashes;
  uint32_t num_supported_hashes;
  uint32_t num_unsupported_hashes;
} rc_client_game_list_entry_t;
```

`id`

The unique identifier of the game.

`num_achievements`

The number of promoted achievements for the game.

`num_leaderboards`

The number of promoted achievements for the game.

`points`

The number of points the player can earn for completing all of the achievements for the game.

`name`

The title of the game.

`image_name`

The image name to pass to [rc_api_init_fetch_image_request](https://github.com/RetroAchievements/rcheevos/wiki/rc_api_init_fetch_image_request) for the game.

`image_url`

The URL to download the game image from.

`supported_hashes`

An array of RetroAchievement hashes that can be used to load and earn the achievements for the game.

`unsupported_hashes`

An array of RetroAchievement hashes that are associated to the game, but cannot be used to load and earn the achievements for the game.

`num_supported_hashes`

The number of items in the `supported_hashes` array.

`num_unsupported_hashes`

The number of items in the `unsupported_hashes` array.

### Remarks

The `rc_client_game_title_list_t` instance created by this function must be released by calling [[rc_client_destroy_game_title_list]].

*Minimum version*: 12.4.0

### See also

[[rc_client_destroy_game_list]]
