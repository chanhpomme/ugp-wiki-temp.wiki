### 2048 Balls 3D
`"2048Balls3D"` <br/>

Number player skins available: 6<br/>

GameParameters: <br/>
`{` <br/>
  `"Timer": 90` <br/>
  `"NumberOfBalls": 50` <br/>
  `"BoardLevel": 3` <br/>
  `"BallsTheme": 0` <br/>
`}`<br/>
`Timer`: Duration of the game. 0 for infinite game duration. Otherwise, Proxy.GameEnded will be called automatically at the end of the timer <br/>
`NumberOfBalls`: Limit of generables balls. 0 for infinite balls. Otherwise, Proxy.GameEnded will be called automatically when the number of balls reaches 0 <br/>
`BoardLevel`: Goal to reach. 0 for 256, 1 for 512, ... 3 for 2048 ... <br/>
`BallsTheme`: Index of the ball's theme (from 0 to 17)<br/>

In-Game Boosters:<br/>
`"Bomb" { }`: replace the ball by a bomb. This last explode when it touchs another ball<br/>
`"Double" { }`: double the ball value in the shooter <br/>