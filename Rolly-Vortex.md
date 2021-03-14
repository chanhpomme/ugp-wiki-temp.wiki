### Rolly Vortex
`"RollyVortex"` <br/>

Number player skins available: 48<br/>

GameParameters: <br/>
`{` <br/>
  `"PlayerMinSpeed": 0.75` <br/>
  `"PlayerMaxSpeed": 1.1` <br/>
  `"PlayerIncrementalSpeed": 0.01` <br/>
  `"BackgroundIndex": 0` <br/>

  /* Boosters */<br/>
  `"GemProbability": 0` <br/>
`}` <br/>
`PlayerMinSpeed`: Minimum ball speed<br/>
`PlayerMaxSpeed`: Maximum ball speed<br/>
`PlayerIncrementalSpeed`: Increment value of the ball speed<br/>
`GemProbability`: Probability to spawn a gem in between two obstacles (integer from 0 to 100)<br/>
`BackgroundIndex`: Index of the tube skin (from 0 to 19)

Gameplay Events:<br/>
`"GemCollected"`: a game has been collected, and the score has been incremented

In-Game Boosters:<br/>
`"GemProbability" { "GemProbability": 100, "Duration": 10 }`: change the gem probability for the given amount of time<br/>
`"BigBrother" { "Scale": 35, "Duration": 10 }`: change the scale of the player (24 is the default scale<br/>
`"SpeedBoost" { "SpeedMultiplier": 1.25, "Duration": 10 }`: multiply the current speed by the given multiplier for the given amount of time<br/>