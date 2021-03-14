### Paper.io 2

"Paperio2"

Number player skins available: 25<br/>

GameParameters: <br/>
`{` <br/>
  `"KillCounter": false` <br/>
  `"Leaderboard": false` <br/>
  `"RespawnFromLastZone": false` <br/>
  `"BotCount": 14` <br/>
  `"StartSizeMultiplier": 1` <br/>
  `"SpeedMultiplier": 1` <br/>
`}` <br/>
`KillCounter`: display the kill counter UI<br/>
`Leaderboard`: display the leaderboard UI<br/>
`RespawnFromLastZone`: true: respawn from your last zone if possible. false: respawn from a fresh zone (0.655)<br/>
`BotCount`: number of bots to spawn<br/>
`StartSizeMultiplier`: multiplier for the start size of the player zone<br/>
`SpeedMultiplier`: speed multiplier of the player speed<br/>

GameplayEvents:<br/>
`"Kill"`: the player has eaten a bot

In-Game Boosters:<br/>
`"SpeedBoost" { "SpeedMultiplier": 2, "Duration": 10 }`: activate the speed boost<br/>
`"Invincible" { "Duration": 10 }`: activate the invincible booster for the given amount of time. While invincible, AIs eating your trail die instead