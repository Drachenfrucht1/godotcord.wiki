Discord Activities can be set using the `set_activity(GodotActivity act)` method of the `GodotActivityManager` class. This will set the given Activity for the current User.

```GDScript
var act = GodotcordActivity.new();
act.details = "Details";
act.state = "Testing";
GodotcordActivityManager.set_activity(act);
```
This result is the following:<br>
![Example picture](https://cdn.discordapp.com/attachments/618818228508164127/722742670157676544/example.png)

GodotcordActivity has many properties depending on their combination show different Activity designs. For more information check out the Rich Presence Visualizer in the Discord Developer Portal and [this](https://discord.com/developers/docs/game-sdk/activities#activity-action-field-requirements-requirements) table in the documentation.

When another player tries to join the local player's lobby via their profile card the Signal `activity_join_request(name, user_id)` is emitted.
When a player joins a lobby via a chat invite or a personal invite is accepted the Signal `activity_join(String activity_secret)` is emitted.
A join_request can be answered using the `send_request_reply(id, request_reply)` method.