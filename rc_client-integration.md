This page should help guide you through integrating the RetroAchievements runtime into an emulator. It's not meant to provide a 100% solution.

## Creating the client object

Before you can do anything, you need to [create](rc_client_create) a client object that can communicate with the server. Since the constructor requires a [read_memory](rc_client_set_read_memory_function) function too, we'll just provide a dummy.

This provides a simple implementation of the [rc_client_server_call](rc_client_create#rc_client_server_call_t) callback wrapping a non-existant HTTP library. The emulator is responsible for providing the actual HTTP/HTTPS code.

```
rc_client_t* g_client = NULL;

// This is the function the rc_client will use to read memory for the emulator. we don't need it yet,
// so just provide a dummy function that returns "no memory read".
static uint32_t read_memory(uint32_t address,  uint8_t* buffer, uint32_t num_bytes, rc_client_t* client)
{
  // TODO: implement later
  return 0;
}

// This is the callback function for the asynchronous HTTP call (which is not provided in this example)
static void http_callback(status_code, const char* content, size_t content_size, void* userdata)
{
  // Get the rc_client callback and call it
  async_callback_data* async_data = (async_callback_data*)userdata;
  async_data->callback(content, status_code, async_data->callback_data);

  // Release the captured rc_client callback data
  free(async_data);
}

// This is the HTTP request dispatcher that is provided to the rc_client. Whenever the client
// needs to talk to the server, it will call this function.
static void server_call(const rc_api_request_t* request,
    rc_client_server_callback_t callback, void* callback_data, rc_client_t* client)
{
  // RetroAchievements may not allow hardcore unlocks if we don't properly identify ourselves.
  const char* user_agent = "MyClient/1.2";

  // callback must be called with callback_data, regardless of the outcome of the HTTP call.
  // Since we're making the HTTP call asynchronously, we need to capture them and pass it
  // through the async HTTP code.
  async_callback_data* async_data = malloc(sizeof(async_callback_data));
  async_data->callback = callback;
  async_data->callback_data = callback_data;

  // If post data is provided, we need to make a POST request, otherwise, a GET request will suffice.
  if (request->post_data)
    async_http_post(request->url, request->post_data, user_agent, http_callback, async_data);
  else
    async_http_get(request->url, user_agent, http_callback, async_data);
}

// Write log messages to the console
static void log_message(const char* message)
{
  printf("%s\n", message);
}

void initialize_retroachievements_client()
{
  // Create the client instance (using a global variable simplifies this example)
  g_client = rc_client_create(read_memory, server_call);

  // Provide a logging function to simplify debugging
  rc_client_enable_logging(g_client, RC_CLIENT_LOG_LEVEL_VERBOSE, log_message);

  // Disable hardcore - if we goof something up in the implementation, we don't want our
  // account disabled for cheating.
  rc_client_set_hardcore_enabled(g_client, 0);
}

void shutdown_retroachievements_client()
{
  if (g_client)
  {
    // Release resources associated to the client instance
    rc_client_destroy(g_client);
    g_client = NULL;
  }  
}
```

At this point, you should be able to create and destroy an `rc_client_t` instance, but it's not doing anything yet.

## Login

The first thing we need to do is [log in the user](rc_client_begin_login_with_password). 

```
static void login_callback(int result, const char* error_message, rc_client_t* client)
{
  // If not successful, just report the error and bail.
  if (result != RC_OK)
  {
     show_message("Login failed: %s", message);
     return;
  }

  // Login was successful. Capture the token for future logins so we don't have to store the password anywhere.
  const rc_client_user_t* user = rc_client_get_user_info(client);
  store_retroachievements_credentials(user->username, user->token);

  // Inform user of successful login
  show_message("Logged in as %s (%u points)", user->display_name, user->score);
}

void login_retroachievements_user(const char* username, const char* password)
{
  // This will generate an HTTP payload and call the server_call chain above.
  // Eventually, login_callback will be called to let us know if the login was successful.
  rc_client_begin_login_with_password(g_client, username, password, login_callback);
}
```
It's up to you how you want to show the user's information on successful login. Here are some examples:

**RALibretro**

**RetroArch**

**PCSX2**
