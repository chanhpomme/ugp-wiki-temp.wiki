### Cube Surfer

`"CubeSurfer"` <br/>

GameParameters: <br/>
`{` <br/>
  `StartSpeed`: 3.0, <br/>
  `SpeedIncrement`: 0.5, <br/>
  `MaxSpeed`: 7.0, <br/>
  `BackgroundTheme`: 0 [0-4], <br/>
  `NumberOfEasyChunks`: 2, <br/>
  `NumberOfMediumChunks`: 2 <br/>
  /* Boosters */<br/>
`}` <br/>

`StartSpeed`: starting speed of the player<br/>
`SpeedIncrement`: speed increment (addition) at the end of each chunk<br/>
`MaxSpeed`: it is important to limit the speed to not have unwanted behaviour caused by excessive speed<br/>
`BackgroundTheme`: color of the sky and the ground<br/>
`NumberOfEasyChunks`: the game will start by randomly choosing this amount of easy chunks<br/>
`NumberOfMediumChunks`: then the game will randomly choose this amount of medium chunks, then will only use hard chunks<br/>
