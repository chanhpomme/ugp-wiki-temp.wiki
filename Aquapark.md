### Aquapark

`"Aquapark"` <br/>

Number player skins available: 23<br/>

GameParameters: <br/>
`{` <br/>
  `"KillCounter": false` <br/>
  `"Position": false` <br/>
  `"Progress": false` <br/>
  `"Crown": false` <br/>
  `"ScoreInPoints": false` <br/>
  `"ScoreReference": 1000` <br/>
  `"TimeReference": 120` <br/>
  `"GameplayStartOnStart": false` <br/>

  `/* Boosters */`<br/>
  `"BoosterFrequencyMultiplier": 1`<br/>
`}` <br/>
`KillCounter`: display the kill counter<br/>
`Position`: display the position label<br/>
`Progress`: display the race progress bar<br/>
`Crown`: show the crown on top of the player's head when he's first<br/>
`ScoreInPoints`: send the score as points not as time<br/>
`ScoreReference`: reference score if you theoretically finish the race in 0 seconds<br/>
`TimeReference`: time reference to calculate the score in points<br/>
`StartGameplayOnStart`: the actual gameplay start without a user action when `StartGame` is called<br/><br/>

`BoosterFrequencyMultiplier`: speed booster are spawned by default every 10 to 15 seconds. This value is divided by BoosterFrequencyMultiplier. 2 means 2 times more speed booster, 0.5 means 2 times less speed booster.

GameplayEvents:<br/>
`"Kill"`: the player has ejected a bot<br/>
`"Progress"`: progression of the player in the level from 0 to 100<br/>
`"PlayerJumped"`: the player has jump off a tube<br/>
`"PlayerLanded"`: the played has landed on a tube<br/>
`"GliderOpen"`: the player has activated a glider pickup<br/>
`"RacePosition"`: gives the position of the player once the race is finished

In-Game Boosters:<br/>
`"Glider { }`": activate the glider bonus