### Ball Blast
`"BallBlast"` <br/>

Number player skins available: 22<br/>

GameParameters: <br/>
`{` <br/>
  `"ThemeIndex": -1`<br/>
  `"Level": 14`<br/>
  `"CannonPower": 26`<br/>
  `"CannonFireSpeed": 20`<br/>
  `"PowerUpProbability": 22`<br/>
`}` <br/>
`ThemeIndex`: Index of the background theme. -1 means random. There are 22 themes<br/>
`Level`: current level (used to tweak difficulty)<br/>
`CannonPower`: number of power upgrades of the cannon<br/>
`PowerUpProbability`: probability to spawn a power-up ball when spawning a new ball(in percentage from 0 to 100)<br/>

GameplayEvents:<br/>
`"PowerUpFreeze"`: a freeze booster has been activated<br/>
`"PowerUpShield"`: a shield booster has been activated<br/>
`"PowerUpSplit"`: a split booster has been activated<br/>
`"BallDestroyed"`: a ball has been destroyed (the value is the initial value of the ball)

In-Game Boosters:<br/>
`"Freeze { "Duration": 12 }`": activate the freeze coin pickup bonus<br/>
`"Shield { "Duration": 20 }`": activate the shield coin pickup bonus<br/>
`"Split { "Duration": 20 }`": activate the split coin pickup bonus<br/>