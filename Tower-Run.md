### Tower Run

`"TowerRun"`<br/>

Number player skins available: 18<br/>

GameParameters   
`{`<br/>
  `"StartSpeed": 3.0`<br/>
  `"SpeedIncrement": 0.05`<br/>
  `"StartLevel": 0`<br/>
  `"LevelIncrement" : 1`<br/>
  `"StartPointsPerLevel" : 5`<br/>
  `"PointsPerLevelIncrement" : 1`<br/>

  /* Boosters */<br/>
  `"StartSize" : 1`<br/>
  `"IsGiant": false`<br/>
  `"TargetSize": 1`<br/>
  `"BiggerTargetCount": 15`<br/>

`}`<br/>
`StartSpeed`: The initial speed of the player<br/>
`SpeedIncrement`: How much speed is added between each chunk. By default, 3 -> 3.05 -> 3.1...<br/>
`StartLevel`: Follow the main progression than the original game (easy to more difficult) and biome evolution (forest, red forest, beach, sky). To spice things up, we can start at a more advanced level<br/>
`LevelIncrement`: To have a faster progression between level, it's possible to skip some.<br/>
`StartPointsPerLevel`: Points you get after finishing the first level<br/>
`PointsPerLevelIncrement`: Increment of points for every consecutive level (6 points for level 2, 7 points for level 3...)<br/>

`StartSize`: The initial size of the tower (1 by default)<br/>
`IsGiant`: The initial characters in the tower are giants (can be combined with StartSize)<br/>
`TargetSize`: The size of the targets during the whole session. A good value for an oversized target is 1.8.<br/>
`BiggerTargetCount`: Limit the increase in size to the first targets<br/>

In-Game Boosters:<br/>
`Giant`: Transform every character in the tower into a giant

## Skins
From 0 to 17.