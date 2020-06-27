The Discord GameSDK provides a p2p like networking solution routed through Discords network.
Godotcord provides an interface for this networking solution with the NetworkedMultiplayerGodotcord.
It is set up similar to the Enet implementation shipped with the engine.<br>
Creating a lobby is simple:
```GDScript
var peer = NetworkedMultiplayerGodotcord.new()
peer.create_lobby(MAX_USER, PUBLIC)
get_tree().network_peer = peer
```
After the lobby has been created the `created_server` signal will be emitted by the network peer.
The creator (and owner) of the lobby is set to peer id 1 and will return true for `is_server()`.
After the lobby has been created you can join it using two different methods:
The first one is using the lobby id and secret. They can be retrieved using the `get_lobby_id()` and `get_lobby_secret()` methods.<br>
Connecting to lobby with id and secret:
```GDScript
var peer = NetworkedMultiplayerGodotcord.new()
peer.join_lobby(your_lobby_id, your_lobby_secret)
```
When connecting the signal `network_peer_connected` will be emitted for every player **including the local one** before the `connected_to_server` signal will be emitted.

The second method of joining a lobby involves Rich Presence. When the lobby's activity secret is set as a `joinSecret` for the user's activity (and all other necessary fields as described [here](https://discord.com/developers/docs/game-sdk/activities#activity-action-field-requirements)). The user is then able to send invites which other players can follow. Additionally, other players can ask to join the user by clicking on his/her profile. Either way the `activity_join` will be emitted by the Godotcord instance. This signal provides the activity secret that is used to join the lobby.

Join lobby using activity secret:
```GDScript
func _on_activity_join(secret):
  var peer = NetworkedMultiplayerGodotcord.new()
  peer.join_lobby_activity(secret)
```

One thing to keep in mind when using Godotcord are the different ids. There is the discord user id and the godotcord peer id. Those are unique per user. You can convert from one to the other using `get_user_id_by_peer(peer_id)` and `get_peer_id_by_user(user_id)`. Both methods have to be accessed from the currently active network peer using `get_tree().network_peer`