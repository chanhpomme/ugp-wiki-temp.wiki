### Hole.io

`"Holeio"` <br/>

Number player skins available: 37<br/>

GameParameters: <br/>
`{` <br/>
  `"Level": 0, 1 or 2` <br/>
  `"Timer": 0` <br/>
  `"Leaderboard": false` <br/>
  `"BotCount": 6` <br/>

  /* Boosters */<br/>
  `"StartSize": 1`<br/>
  `"SpeedMultiplier": 1`<br/>
`}` <br/>
`Level`: Index of the level to load (0, 1 or 2)<br/>
`Timer`: Duration of the game. 0 for infinite game duration, otherwise, `Proxy.GameEnded` will be called automatically at the end of the timer<br/>
`Leaderboard`: display the leaderboard UI<br/>
`BotCount`: number of bots to spawn<br/>

`StartSize`: start size of the hole
`SpeedMultiplier`: speed multiplier of the player speed<br/>

In-Game Boosters:<br/>
`"SpeedBoost" { "SpeedMultiplier": 2, "Duration": 10 }`: activate the speed boost<br/>
`"HoleSize: { "SizeToAdd": 1 }`: add or subtract the given value to the current hole size<br/>