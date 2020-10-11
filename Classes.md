# Classes

Current version for commit [56e60f9](https://github.com/Drachenfrucht1/godotcord/tree/56e60f90cdb60fb0a7c94b1ef61eb38f2df4c9ef)

### Godotcord
The Godotcord class is provided as a singleton named `Godotcord`. I recommend to use this instance and not create a new one.

`init(int clientId)`
- inits the Discord Game SDK
- returns an error when the discord client of the user is not open

`init_debug(int clientId, string instance_id)`
- used for testing with two clients locally
- read (discord docs)[https://discord.com/developers/docs/game-sdk/sdk-starter-guide#testing-locally-with-two-clients] for usage

`run_callbacks()`
- calls all callbacks of the Discord Game SDK
- best to call every frame (in `_process`)

`set_activity(GodotcordActivity activity)`
- sets the rich presence of the current discord user

`clear_activity()`
- clears the users activity

`get_lobbies(int limit)`
- lists up to `limit` lobbies 
- returns lobbies using the `search_result` signal

`search_lobbies(Array search_parameters, int limit)`
- for an explanation see [here](https://github.com/Drachenfrucht1/godotcord/wiki/Search-Lobbies)

`request_profile_picture(int user_id, int size)`
- possible values for size are 64, 128 and 256
- the profile picture is returned using the `profile_image` signal

`set_lobby_metadata(int lobby_id, String key, String value)`
- only callable as owner/creator of the lobby
- set a key-value pair that can be read by the other peers

`String get_lobby_metadata(int lobby_id, String key)`
- returns the value for the given key
- returns an empty string when an error occurs

`Array filter_relationships(Object o, String function_name)`
- filters the user's relationships using the callback `function_name` of Object `o`
- the callback should have a GodotcordRelationship as a parameter
- the callback should return `true` if the relationship should be included in the list and false if not
- the returned array contains all matching relationships as dictionaries

`Array get_relationshis()`
- should only be called after the relationships have been filtered (see above)
- returns all filtered relationships as dictionaries

**All properties of the local user will only return successfully after the first call of `run_callbacks`.
Otherwise, 0 or an empty string is returned.**

`String user_name`
- name of the local discord user

`String user_discriminator`
- discriminator of the local discord user

`int user_id`
- id of the local discord user

`Signal activity_join(String secret)`
- called when a user joins a chat party invite or a personal invite is accepted
- secret is the joinMatchSecret of the other person's activity

`Signal join_request(String name, int id)`
- called when a user wants to join the local user's lobby.
- name and id are both from the asking user

`Signal search_result(Array result)`
- called after a lobby search has been triggered using `get_lobbies()`
- array contains dictionaries wit the following entries:
  - id -> the lobby id
  - secret -> not the activitySecret
  - max_users -> the maximum amount of users
  - current_users -> the number of users currently in the lobby
  - onwer_id -> the user id of the owner (creator) of the lobby

`Signal profile_image(user_id, Array data)`
- called after a profile picture has been requested
- data is the image data in the RGBA_8 format
- see [this code](https://github.com/Drachenfrucht1/godotcord/wiki/Profile-Picture) for a conversion of the data to a texture

`Signal relationship_update(Dictionary relationship)`
- emitted when a filtered relationship changes
- relationship is a [`GodotcordRelationship`](https://github.com/Drachenfrucht1/godotcord/wiki/Classes#godotcordrelationship) as dictionary

### GodotcordActivity

`String state`<br>
`String details`<br>
`String largeImage`<br>
`String largeText`
- tooltip for the large image

`String smallImage`<br>
`String smallText`
- tooltip for the small image

`String partyID`
- the id of the lobby the user is in

`int partyMax`
- the max size of the party the user is in

`int partyCurrent`
- the current size of the party the user is in

`String matchSecret`<br>
`String joinSecret`
- secret used for chat invitations and ask to join
  
`String spectateSecret`<br>
`int start`
- unix starttime of the users activity

`int end`
- unix endtime of the users activity

### NetworkedMultiplayerGodotcord
 
`create_lobby(int size, bool public = false)`
- create a discord lobby and joins it

`join_lobby(int id, String secret)`
- join the given lobby with the given secret

`join_lobby_secret(String activitySecret)`
- joins the lobby with the given activity secret

`int get_lobby_id()`
- returns the lobby id of the lobby the player is currently in

`String get_lobby_secret()`
- returns the lobby secret of the lobby the player is currently in

`String get_lobby_activity_secret()`
- returns the activity secret of the lobby the player is currently in
- used for chat invites and ask to join
  
`int get_current_members()`
- returns the numbers of members currently in the lobby

`int get_max_members()`
- returns the maximum amount of players of the lobby

`int get_user_id_by_peer(int peer_id)`
- returns the peer id for the given discord user id

`int get_peer_id_user(int user_id)`
- returns the discord user id for the given peer id

`Signal created_server()`
- called when a lobby is created after `network_peer_connected` has been called for **every player (including the local one)**

The server_connected signal is, too, fired after `network_peer_connected` has been called for **every player (including the local one)**

### GodotcordRelationship

`RelationshipType type`
- see [discord docs(https://discord.com/developers/docs/game-sdk/relationships#data-models-relationshiptype-enum)
- possible values are constants of `GodotcordRelationship`

`int user_id`


`Dictionary Presence`
- status: see [discord docs](https://discord.com/developers/docs/game-sdk/relationships#data-models-status-enum)
- possible values are constants of `GodotcordRelationship`
- activity: `GodotcordActivity` as dictionary