### Pokey Ball

`"PokeyBall"`<br/>

Number player skins available: 32

GameParameters   
`{`<br/>
  `"WaterStartSpeed": 2`<br/>
  `"WaterAcceleration": 0.12`<br/>
  `"WaterDistanceThreshold": 30`<br/>
  `"WaterCatchUpSpeedFactor" : 2`<br/>
  `"Sequences" : [` <br/>
      `[ 0, 1 ],` <br/>
      `[ 1, 6 ],` <br/>
      `[ 2, 7 ],` <br/>
      `[ 1, 3 ],` <br/>
      `[ 3, 5 ],` <br/>
      `[ 2, 4 ],` <br/>
      `[ 3, 9 ]` <br/>
    `],` <br/>

  /* Boosters */ <br/>
  `"TargetSize" : 1.5`<br/>
  `"BiggerTargetCount" : 15`<br/>
`}`<br/>
`WaterStartSpeed`: Initial speed of the water<br/>
`WaterAcceleration`: Constant acceleration of the water<br/>
`WaterDistanceThreshold`: Over this distance from the player the speed is multiplied by WaterCatchUpSpeedFactor<br/>
`WaterCatchUpSpeedFactor`: To keep some pressure, the water rises faster when further from player: multiplied by this parameter<br/>
`Sequences`: Similar to Platforms in Helix Jump, gives the sequence of blocks wanted with the difficulty (0:None, 1:Easy, 2:Medium, 3:Hard) and the number wanted. Then loops on the last sequence.<br/> 

`TargetSize`: Booster to increase the size of the targets<br/>
`BiggerTargetCount`: Limit the increase in size to the first targets<br/>

In-Game Boosters:<br/>
`"Invincible" { "SpeedBoost": 30 }`: When activated, on the next jump the player becomes invincible (breaks obstacles + fire particle and gets a boost in speed according to the parameter SpeedBoost.

## Skins
From 0 to 31.