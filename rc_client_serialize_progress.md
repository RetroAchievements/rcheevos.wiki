Serializes the current state of the runtime into a buffer.

### Syntax

```c
int rc_client_serialize_progress(
    rc_client_t* client,
    uint8_t* buffer
);
```

### Parameters

`client`

The `rc_client_t` containing a loaded game.

`buffer`

The buffer to write the serialized data into. It must hold at least as many bytes as specified by the return value of [[rc_client_progress_size]].

### Return value

RC_OK on success, or an error code indicating failure.

| result | description |
| ------ | ----------- |
| RC_OK | The runtime data was successfully serialized into `buffer`. |
| RC_NO_GAME_LOADED | No game is loaded. |
| RC_INVALID_STATE | No buffer was provided. |

### Remarks

The runtime state must be captured any time the emulator captures its own state (i.e. save states, rewind buffers, and network synchronization). Similarly, it must be restored whenever the emulator state is restored.

After the game has been fully loaded (the callback of [[rc_client_begin_load_game]] or [[rc_client_begin_identify_and_load_game]] has been called), the required buffer size is guaranteed not to go up unless additional achievements are enabled by disabling hardcore. This assertion can be used to preallocate a number of internal save state buffers for functionality like rewind.

The value may go down as achievements are unlocked. The extra space is simply ignored when serializing.

*Minimum version*: 11.0.0

### See also

[[rc_client_deserialize_progress]]

[[rc_client_progress_size]]
