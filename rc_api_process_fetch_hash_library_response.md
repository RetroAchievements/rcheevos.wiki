Parses the response for the fetched hash library request.

### Syntax

```c
int rc_api_process_fetch_hash_library_server_response(
    rc_api_fetch_hash_library_response_t* response,
    const rc_api_server_response_t* server_response
);
```

### Parameters

`response`

The `rc_api_fetch_hash_library_response_t` to construct.

`server_response`

The body of the HTTP response received from the server.

-----

```c
struct rc_api_fetch_hash_library_response_t
{
  rc_api_hash_library_entry_t* entries;
  uint32_t num_entries;
  rc_api_response_t response;
};
```

`entries`

An array of hash mappings.

`num_entries`

The number of items in the `entries` array.

`response`

Common server-provided response information. Contains a `succeeded` flag, and an `error_message` field.

-----

```c
struct rc_api_hash_library_entry_t
{
  const char* hash;
  uint32_t game_id;
};
```

`hash`

The RetroAchievements hash for the game.

`game_id`

The unique identifier of the game associated to the hash.

### Return value

If the function succeeds, the return value is `RC_OK`. Otherwise, the error code can be converted to a string using [[rc_error_str]].

* `RC_INVALID_JSON` - the response was not valid JSON.
* `RC_MISSING_VALUE` - one or more required fields was not found in the response.

### Remarks

The `rc_api_fetch_hash_library_response_t` must be destroyed by [[rc_api_destroy_fetch_hash_library_response]] when the caller is done with it.

*Minimum version*: 12.0.0

### See also

[[rc_api_init_fetch_hash_library_request]]

[[rc_api_destroy_fetch_hash_library_response]]