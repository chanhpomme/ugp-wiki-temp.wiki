### Helix Jump

`"HelixJump"` <br/>

Number player skins available: 24<br/>

How are the platforms generated ?<br/>
The first platforms are described (see below) in the game parameters. When the player has passed all the described platforms, the game will infinity spawn hard platforms. But the game will speed up to a certain point (`HardSpeedMax`), and the speed will be multiplied by `HardAcceleration` every time the player passes a platform.

GameParameters: <br/>
`{` <br/>
  `"Platforms": [` <br/>
      `[ 0, 10 ],` <br/>
      `[ 1, 10 ],` <br/>
      `[ 3, 10 ],` <br/>
      `[ 2, 10 ]` <br/>
    `],` <br/>
  `"HardAcceleration": 1.025,` <br/>
  `"HardSpeedMax": 4,` <br/>
  `"ColorScheme": -1` <br/>

  /* Boosters */<br/>
  `"BoostProbability": 5` <br/>
`}` <br/>
`Platforms`: list of tuples describing the platforms and their number: <br/>
0 = easy, 1 = medium, 2 = hard, 3 = reward (no obstacles, just smooth curves) <br/>
`HardAcceleration`: speed multiplicator to apply to the hard obstacles animation (once the `Platforms` are all passed) <br/>
`HardSpeedMax`: max speed the obstacles animation can reach<br/>
`ColorScheme`: color scheme of the level (impacts the ball, platforms, the background and the column) (-1 = random, can go from 0 to 11)

`BoostProbability`: probability to spawn a boost power up (5% chance by default)

Gameplay Events:<br/>
`"GreenArrowBoost"`: the green arrow boost has been activated or picked up

In-Game Boosters:<br/>
`"GreenArrowBoost" { }`: immediately activate the effect of picking up a green arrow boost<br/>