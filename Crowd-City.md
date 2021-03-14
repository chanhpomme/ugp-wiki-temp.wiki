### Crowd City

`"CrowdCity"` <br/>

Number player skins available: 47<br/>

GameParameters: <br/>
`{` <br/>
  `"Timer": 0` <br/>
  `"Level": 0` <br/>
  `"Leaderboard": false` <br/>
  `"BotCount": 10` <br/>

  `/* Boosters */`<br/>
  `"CrowdStartSize": 1` <br/>
`}` <br/>
`Timer`: Duration of the game. 0 for infinite game duration, otherwise, `Proxy.GameEnded` will be called automatically at the end of the timer<br/>
`Level`: Index of the level [0, 3]<br/>
`CrowdStartSize`: size of the starting crowd (default is 1)<br/>
`Leaderboard`: display the leaderboard UI<br/>
`BotCount`: number of bots to spawn (from 1 to 15)<br/>

GameplayEvents:<br/>
`"Kill"`: the player has killed a bot

In-Game Boosters:<br/>
`"Magnet" { "Duration": 10 }`: activate the magnet bonus, white minions are attracted by the player (Duration: duration of the booster)<br/>
`"Speed" { "Speed": 3, "Size": 1.5, "Duration": 10 }`: activate the speed bonus (Speed: speed multiplier, Size: size multiplier for all the player minions (giant effect), Duration: duration of the booster)<br/>
`"FreeMinion" { "Duration": 10 }`: when the player enroll a new minion, he is awarded a free minion, the booster last for the given amount of time<br/>