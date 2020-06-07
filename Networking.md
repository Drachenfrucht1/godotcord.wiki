The Discord GameSDK provides a p2p like networking solution routed through Discords network.
Godotcord provides an interface for this networking solution with the NetworkedMultiplayerGodotcord.
It is set up similar to the Enet implementation shipped with the engine.<br>
Creating a lobby is simple:
```GDScript
var peer = NetworkedMultiplayerGodotcord.new()
peer.init_discord(your_godotcord_instance)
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
peer.init_discord(your_godotcord_instance)
peer.join_lobby(your_lobby_id, your_lobby_secret)
```
When connecting the signal `network_peer_connected` will be emitted for every player **including the local one** before the `connected_to_server` signal will be emitted.

The second method of joining a lobby involves Rich Presence. When the lobby's activity secret is set as a `joinSecret` for the user's activity (and all other necessary fields as described [here](https://discord.com/developers/docs/game-sdk/activities#activity-action-field-requirements)). The user is then able to send invites which other players can follow. Additionally, other players can ask to join the user by clicking on his/her profile. Either way the `activity_join` will be emitted by the Godotcord instance. This signal provides the activity secret that is used to join the lobby.

Join lobby using activity secret:
```GDScript
func _on_activity_join(secret):
  var peer = NetworkedMultiplayerGodotcord.new()
  peer.init_discord(your_godotcord_instance)
  peer.join_lobby_activity(secret)
```

One thing to keep in mind when using Godotcord are the different ids. There is the discord user id that is the same for one user on every client. And there is the peer id which can be accessed by `get_unique_networking_id()`. The peer id is different for every user on every client (except for the owner who has 1 everywhere). So naming player nodes after their peer id is a bad idea as those nodes won't be found on other clients. The current solution is to convert the peer id to the never-changing user id using the function `get_user_id_by_peer(peer_id)`. This way nodes are named the same on every client. (Another solution would be for me to change the implementation and get rid of all those different id types).