# 13.0

### Renamed/relocated files

| Before | After |
| ------ | ----- |
| `include/rc_consoles.h` | `include/rc_systems.h` |
| `src/rapi/*` | `src/api/*` |
| `src/rc_client*` | `src/client/rc_client*` |
| `src/compat.c` | `src/util/rc_compat.c` |
| `src/rc_util.c` | `src/util/rc_util.c` |
| `src/rc_version.c` | `src/util/rc_version.c` |
| `src/rhash/md5.c` | `src/util/md5.c` |
| `src/rhash/*` | `src/hash/rc_*` |
| `src/rc_libretro.c` | `src/libretro/rc_libretro.c` |
| `src/rcheevos/consoleinfo.c` | `src/runtime/rc_system_names.c` and `src/runtime/rc_system_memory.c` |
| `src/rcheevos/*` | `src/runtime/rc_*` |

### Renamed functions

| Before | After |
| ------ | ------|
| `rc_client_get_unofficial_enabled` | `rc_client_get_unpromoted_enabled` |
| `rc_client_set_unofficial_enabled` | `rc_client_set_unpromoted_enabled` |
| `rc_client_raintegration_set_console_id` | `rc_client_raintegration_set_system_id` |
| `rc_console_name` | `rc_system_name` |
| `rc_console_memory_regions` | `rc_system_memory_regions` |

### Renamed structures and enums

| Before | After |
| ------ | ----- |
| `rc_api_award_achievement_response_t.new_player_score_softcore` | `rc_api_award_achievement_response_t.new_player_score_casual` |
| `rc_api_fetch_all_user_progress_request_t.console_id` | `rc_api_fetch_all_user_progress_request_t.system_id` |
| `rc_api_fetch_game_data_response_t.console_id` | `rc_api_fetch_game_data_response_t.system_id` |
| `rc_api_fetch_game_sets_response_t.console_id` | `rc_api_fetch_game_sets_response_t.system_id` |
| `rc_api_fetch_games_list_request_t.console_id` | `rc_api_fetch_games_list_request_t.system_id` |
| `rc_api_fetch_hash_library_request_t.console_id` | `rc_api_fetch_hash_library_request_t.system_id` |
| `rc_api_login_response_t.score_softcore` | `rc_api_login_response_t.score_casual` |
| `rc_client_external_t.get_unofficial_enabled` | `rc_client_external_t.get_unpromoted_enabled` |
| `rc_client_external_t.set_unofficial_enabled` | `rc_client_external_t.set_unpromoted_enabled` |
| `rc_client_user_game_summary_t.num_core_achievements` | `rc_client_user_game_summary_t.num_promoted_achievements` |
| `rc_client_user_game_summary_t.num_unofficial_achievements` | `rc_client_user_game_summary_t.num_unpromoted_achievements` |
| `rc_client_user_game_summary_t.points_core` | `rc_client_user_game_summary_t.points_available` |
| `rc_client_user_t.score_softcore` | `rc_client_user_t.score_casual` |
| `RC_ACHIEVEMENT_CATEGORY_CORE` | `RC_ACHIEVEMENT_CATEGORY_PROMOTED` |
| `RC_ACHIEVEMENT_CATEGORY_UNOFFICIAL` | `RC_ACHIEVEMENT_CATEGORY_UNPROMOTED` |
| `RC_CLIENT_ACHIEVEMENT_BUCKET_UNOFFICIAL` | `RC_CLIENT_ACHIEVEMENT_BUCKET_UNPROMOTED` |
| `RC_CLIENT_ACHIEVEMENT_CATEGORY_CORE` | `RC_CLIENT_ACHIEVEMENT_CATEGORY_PROMOTED` |
| `RC_CLIENT_ACHIEVEMENT_CATEGORY_CORE_AND_UNOFFICIAL` | `RC_CLIENT_ACHIEVEMENT_CATEGORY_PROMOTED_AND_UNPROMOTED` |
| `RC_CLIENT_ACHIEVEMENT_CATEGORY_UNOFFICIAL` | `RC_CLIENT_ACHIEVEMENT_CATEGORY_UNPROMOTED` |
| `RC_CLIENT_ACHIEVEMENT_UNLOCKED_SOFTCORE` | `RC_CLIENT_ACHIEVEMENT_UNLOCKED_CASUAL` |

### Replacements more complicated than just a rename

| Before | After | Change |
| ------ | ----- | ------ |
| `rc_peek_t` | `rc_read_memory_func_t` | Callback is passed a buffer to fill and returns the number of bytes read instead of returning a single 32-bit value |
| `rc_runtime_peek_t` | `rc_runtime_read_memory_func_t` | Callback is passed a buffer to fill and returns the number of bytes read instead of returning a single 32-bit value |
| `rc_runtime_types.h` | [multiple files] | Runtime types have been made internal. Clients should not be using them directly. If a valid need still exists, there are type-specific header files in the `src/runtime` folder |
| `src/rcheevos/value.c` | `src/runtime/rc_value.c`<br/>`src/runtime/rc_typed_value.c` | File was split |
| `src/rc_client.c` | `src/client/rc_client.c`<br/>`src/client/rc_client_async.c`<br/>`src/client/rc_client_do_frame.c`<br/>`src/client/rc_client_game.c`<br/>`src/client/rc_client_info.c`<br/>`src/client/rc_client_load.c`<br/>`src/client/rc_client_server.c`<br/>`src/client/rc_client_user.c` | File was split |


### Rebranding

If any of these terms appear in your UI related to achievements, you should update them.

| Before | After |
| ------ | ----- |
| Core/Unofficial | Promoted/Unpromoted |
| Softcore | Casual Mode |
| Console | System |