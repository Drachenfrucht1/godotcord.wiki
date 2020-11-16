# Classes

Current version for commit [751acbd](https://github.com/Drachenfrucht1/godotcord/tree/751acbdcd06d3f9729f812ff7e980bb5be351a7c)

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

**All properties of the local user will only return successfully after the first call of `run_callbacks`.
Otherwise, 0 or an empty string is returned.**

`String user_name`
- name of the local discord user

`String user_discriminator`
- discriminator of the local discord user

`int user_id`
- id of the local discord user

### GodotcordActivityManager
This class handles everything around Rich Presence and game inites

`set_activity(GodotcordActivity activity)`
- sets the rich presence of the current discord user

`clear_activity()`
- clears the users activity

`send_request_reply(int user_id, RequestReply request_reply)`
- used to answer a join request
- possible values for `request_reply` are `YES`, `NO` and `IGNORE`

`send_invite(int user_id, ActionType action_type, String message)`
- invites someone to your lobby
- possible values for `action_type` are `JOIN` and `SPECTATE`

`accept_invite(int user_id)` 
- accepts a game invite by another user

`Signal activity_join(String secret)`
- called when a user joins a chat party invite or a personal invite is accepted
- secret is the joinMatchSecret of the other person's activity

`Signal activity_spectate(String secret)`
- called when a personal spectate invite is accepted
- secret is the spectateMatchSecret of the other person's activity

`Signal activity_invite(ActionType action_type, String user_name, int user_id, Dictionary activity)`
- emitted when the local user receives an invite from someone

`Signal activity_join_request(String name, int id)`
- called when a user wants to join the local user's lobby.
- name and id are both from the asking user

### GodotcordImageManager

`get_profile_picture(int user_id, int size, Object object, String funcname)`
- requests the profile picture of the user `user_id` in the size `size`
- the user_id and the image data are returned to the callback function `funcname`
- read [here](https://github.com/Drachenfrucht1/godotcord/wiki/Profile-Picture) to learn how to convert the image data into a texture

### GodotcordLobbyManager
this class is used to search for lobbies and manage them

`search_lobbies(Array search_parameters, int limit)`
- for an explanation see [here](https://github.com/Drachenfrucht1/godotcord/wiki/Search-Lobbies)

`set_lobby_metadata(int lobby_id, String key, String value)`
- only callable as owner/creator of the lobby
- set a key-value pair that can be read by the other peers

`String get_lobby_metadata(int lobby_id, String key)`
- returns the value for the given key
- returns an empty string when an error occurs

### GodotcordRelationshipManager

`Array filter_relationships(Object o, String function_name)`
- filters the user's relationships using the callback `function_name` of Object `o`
- the callback should have a GodotcordRelationship as a parameter
- the callback should return `true` if the relationship should be included in the list and false if not
- the returned array contains all matching relationships as dictionaries

`Array get_relationshis()`
- should only be called after the relationships have been filtered (see above)
- returns all filtered relationships as dictionaries

### GodotcordStoreManager
- fetches all skus and entitlements at startup
- refetches entitlements on update

`fetch_skus(Object o, String function_name)`
- refetches skus and returns them as array to callback function `function_name`
- skus are returned as Dictionaries. See `get_skus` for structure of Dictionaries

`Array get_skus()`
- returns the skus as array of Dictionaries
- Dictionaries include the fields `id`, `name`, `type`, `price`
- `price` is a Dictionary with the fields `amount` and `currrency`


`fetch_entitlements(Object o, String function_name)`
- refetches entitlements and returns them as array to callback function `function_name`
- entitlements are returned as Dictionaries. See `get_entitlements` for structure of Dictionaries

`Array get_entitlements()`
- returns the entitlements as array of Dictionaries
- Dictionaries include the fields `id`, `sku_id` and `type`

`bool has_local_user_entitlement(int sku_id)`
- returns whether the local user is entitled for the `sku_id`

`start_purchase(int sku_id)`
- opens the overlay or discord client and enabled the user to buy the sku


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
- see [discord docs](https://discord.com/developers/docs/game-sdk/relationships#data-models-relationshiptype-enum)
- possible values are constants of `GodotcordRelationship`

`int user_id`


`Dictionary Presence`
- status: see [discord docs](https://discord.com/developers/docs/game-sdk/relationships#data-models-status-enum)
- possible values are constants of `GodotcordRelationship`
- activity: `GodotcordActivity` as dictionary