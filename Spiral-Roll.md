### Spiral Roll
`"SpiralRoll"` <br/>

Number player skins available: 26<br/>

GameParameters: <br/>
`{` <br/>
  `"LevelLength": 1000` <br/>
  `"InitialSpeed": 18.0` <br/>
  `"PlayerIncrementalSpeed": 1.0` <br/>
  `"ChunkCount": 4` <br/>
  `"LevelTheme": 0` <br/>

  /* Boosters */<br/>
  `"Magnet": 30` <br/>
`}`<br/>
`LevelLength`: Length of the level<br/>
`InitialSpeed`: Chisel speed at launch<br/>
`PlayerIncrementalSpeed`: Increment value of the chisel speed<br/>
`ChunkCount`: Number of chunk of the level<br/>
`LevelTheme`: Index of the theme (from 0 to 8)<br/>
`Magnet`: Duration of the bonus. Activate the magnet bonus if > 0, coins are attracted by the chisel <br/>

In-Game Boosters:<br/>
`"Magnet" { "Duration": 30 }`: activate the magnet bonus, coins are attracted by the chisel (Duration: duration of the booster)<br/>