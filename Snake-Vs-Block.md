### Snake Vs Block

`"SnakeVsBlock"` <br/>

Number player skins available: 13<br/>

GameParameters: <br/>
`{` <br/>
  `"UseCustomColor": false`<br/>
  `"BlockColorBegin": "#000000"`<br/>
  `"BlockColorEnd": "#000000"`<br/>
  `"BackgroundColor": "#000000"`<br/>
  `"WhiteBlockText": false`<br/>
  `"VerticalSpeed": 3.0`<br/>
  `"VerticalSpeedMax": 10.0`<br/>
  `"VerticalSpeedAccelerationStepValue": 50`<br/>
  `"VerticalSpeedAccelerationStepCount": 10`<br/>

  /* Boosters */<br/>
  `"SnakeStartSize": 5` <br/>
`}` <br/>
`UseCustomColor`: use custom color instead of the default blue > green > yellow > orange > red pattern<br/>
`BlockColorBegin`: color of the lowest block value<br/>
`BlockColorEnd`: color of the highest block value<br/>
`BackgroundColor`: color of the background<br/>
`WhiteBlockText`: use white text inside the block instead of the default black text
`VerticalSpeed`: initial speed of the snake (float)<br/>
`VerticalSpeedMax`: maximum speed of the snake (float)<br/>
`VerticalSpeedAccelerationStepValue`: how much the snake accelerate, or something like that (integer)<br/>
`VerticalSpeedAccelerationStepCount`: how frequently the snake accelrate, or something like that (integer)<br/>

`SnakeStartSize`: Snake ball count on start

Gameplay Events:<br/>
`"BallCollected"`: the user has collected a yellow ball, incrementing the snake size (the given value is the value of the yellow ball)<br/>
`"BlockDestroyed"`: the user has destroyed a block (the given value is the initial value of the block)<br/>
`"FuryBlockDestroyed"`: the user has destroyed a fury block, and the fury mode has started (the given value is the initial value of the block)<br/>
`"FuryStopped"`: the fury mode has expired

In-Game Boosters:<br/>
`"Fury { }`": immediately activate the fury mode (invincible mode)<br/>
`"SpeedBoost" { "SpeedMultiplier": 1.5, "Duration": 10 }`: multiply the current speed by the given multiplier and for the given amount of time<br/>