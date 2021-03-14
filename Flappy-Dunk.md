### Flappy Dunk
`"FlappyDunk"` <br/>

Number player skins available: 31<br/>

GameParameters: <br/>
`{` <br/>
  `"HoopStart": 0` <br/>

  /* Boosters */<br/>
  `"GiantHoopsNumber": 0` <br/>
  `"GiantHoopsMultiplier": 1.5` <br/>
  `"StartMultiplier": 1` <br/>
  `"DontResetHoopsOnRespawn"`: false <br/>
`}` <br/>
`HoopStart`: Starting value for the hoop spawner<br/>

`GiantHoopsNumber`: Number of giant hoops to start the game<br/>
`GiantHoopsMultiplier`: Size multiplier for the giant hoops (1.5 is a good value, 2 will deform the hoops too much)<br/>
`StartMultiplier`: Value to start the fever mode with (at 3 and above, the ball will start directly in fire)<br/>
`DontResetHoopsOnRespawn`: Don't reset the difficulty if you die and respawn<br/>

GameplayEvents:<br/>
`"Swish"`: the player has passed a hoop without touching the rim (value is the current bonus multiplier)<br/>

In-Game Boosters:<br/>
`"Gravity" { "Gravity": -40, "Duration": 10 }`: change the gravity for the given amount of time (-40 is the default gravity, -80 and -25 are the default value for high and low gravity)<br/>
`"ScoreMultiplicator" { "MultiplicatorToAdd": 5 }`: add the given value to the current score multiplicator