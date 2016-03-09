Important functions for players.

`player_exists`
Pass [player] into player_exits to find if player is current on the server.

`player_human`
Pass [entity] (Ex: Cop1) into player_human to find if the entity is infant a player.

`player_ai_side`
Pass [entity] (Ex: Cop1) into player_ai_side to find the side of the AI.

`player_side`
Pass [player] into player_side to find the hard coded side of the player slot. (Will return east, west, civ See [Here](https://github.com/LexTheGreat/TLX.Takistan/blob/0ac13081659e6225c9e1c4f5099978074f9f89e1/Awesome/MyStats/functions.sqf#L187))

***

* `player_blufor`
* `player_opfor`
* `player_tnp`
* `player_terror`
* `player_civilian`

Pass [player] into each of the listed above functions to get wether the player is blufor, opfor, tnp, terror, or civ
> Note that player_civilian will return true for TNP, and Terror players.