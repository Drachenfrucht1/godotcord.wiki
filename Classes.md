# Classes

### Godotcord
The Godotcord class is provided as a singleton named `Godotcord`. I recommend to use this instance and not create a new one.

`init(int clientId)`
- inits the Discord Game SDK

`run_callbacks()`
- calls all callbacks of the Discord Game SDK
- best to call every frame (in `_process`)

`set_activity(GodotcordActivity activity)`
- sets the rich present of the current discord user

`clear_activity()`
- clears the users activity

`String user_name`
- name of the local discord user

`String user_discriminator`
- discriminator of the local discord user

`int user_id`
- id of the local discord user

`Signal activity_join(secret)`
- called when a user joins a chat party invite or a personal invite is accepted
- secret is the joinMatchSecret of the other persons activity

### Godotcordactivity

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
- returns the *local* peer id for the given discord user id

`int get_peer_id_user(int user_id)`
- returns the discord user id for the given *local* peer id

Because of the internal workings of the Discord GameSDK and 

`Signal created_server()`
- called when a lobby is created after `network_peer_connected` has been called for **every player (including the local one)**

The server_connected signal is, too, fired after `network_peer_connected` has been called for **every player (including the local one)**