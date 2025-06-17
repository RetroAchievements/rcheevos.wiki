Gets information about the active game.

### Syntax

```c
const rc_client_game_t* rc_client_get_game_info(
    const rc_client_t* client
);
```

### Parameters

`client`

The `rc_client_t` managing the game.

### Return value

Pointer to a `rc_client_game_t` object containing information about the game, or NULL if no game is loaded.

May also point to a dummy record if a load attempt failed because the game could not be identified.

---

### rc_client_game_t

```c
typedef struct rc_client_game_t {
  uint32_t id;
  uint32_t console_id;
  const char* title;
  const char* hash;
  const char* badge_name;
  const char* badge_url;
} rc_client_game_t;
```

`id`

The unique identifier of the game.

`console_id`

The unique identifier of the console that the game belongs to.

`title`

The title of the game.

`hash`

The hash that resolved to the game.

`badge_name`

The unique identifier of the image that should be shown when loading or completing the game. See also [[rc_client_game_get_image_url]].

`badge_url`(Minimum version: 12.0.0)

A URL to the game's badge image.

### Remarks

*Minimum version*: 11.0.0

### See also

[[rc_client_begin_identify_and_load_game]]

[[rc_client_begin_load_game]]

[[rc_client_game_get_image_url]]

[[rc_client_get_achievement_info]]

[[rc_client_get_leaderboard_info]]

[[rc_client_unload_game]]
