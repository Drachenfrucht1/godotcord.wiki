Searching Lobbies
=================

`search_lobbies(Array search_parameters, int limit)` enables you to search all lobbies with custom search parameters. `get_lobbies(int limit)` just lists all lobbies but doesn't filter them according to your criteria. The results will, too, be accessible via the `search_result(Array result)` signal.

The `search_parameters` array is made up of dictionaries with 4 fields each. The fields are `property`, `comparison`, `cast`, and `value`.<br>

### property:
The property that should be compared. Built-in ones are `owner_id`, `capacity`, and `slots`. Custom metadata can be selected by writing `metadata.custom_data`.

### comparison:
The way the property should be compared. Applicable values are `LESS_THAN_OR_EQUAL`, `LESS_THAN`, `EQUAL`, `GREATER_THAN`, `GREATER_THAN_OR_EQUAL`, and `NOT_EQUAL`.

### cast:
Selects the type the values are compared as. STRING and INT are available.

### value:
The value to filter against. Has to be a string, but is casted by Discord according to `cast`.

A special filter is the property `distance`. Only value is required for this property. It can be one of `LOCAL`, `DEFAULT`, `EXTENDED`, `GLOBAL`.

For more info about lobby searching see the [Discord docs](https://discord.com/developers/docs/game-sdk/lobbies#lobbysearchqueryfilter) on this topic.

Example:
--------
A lobby search could look like this.
```gdscript
func search_lobby():
    #filter by custom metadata elo
    var elo = {};
    elo["property"] = "metadata.elo";
    elo["comparison"] = Godotcord.GREATER_THAN_OR_EQUAL;
    elo["cast"] = Godotcord.INT;
    elo["value"] = "10"; #has to be string

    #filter by location
    var distance = {};
    distance["property"] = "distance";
    distance["value"] = Godotcord.GLOBAL;

    var params = [elo, distance];

   Godotcord.search_lobbies(params, 10);
```