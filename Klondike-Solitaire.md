### Klondike Solitaire

`"KlondikeSolitaire"` <br/>

GameParameters: <br/>
`{` <br/>
  `"WinningGame": false,` <br/>
  `"NumberOfFreeDraws": 3,` <br/>
  `"ExtraDrawMalusPoints": 20,` <br/>
  `"Time": 300,` <br/>
`}` <br/>
`WinningGame`: is the game winnable or not<br/>
`NumberOfFreeDraws`: number of time you can turn the deck before losing points<br/>
`ExtraDrawMalusPoints`: number of points you lose when you turn the deck after `NumberOfFreeDraws`<br/>
`Time`: duration of the game

GameplayEvents:<br/>
`"TimeLeft"`: number of seconds left in the game<br/>
`"TimeBonus"`: number of points given by the time left on the clock<br/>
`"Win"`: the player has completed the game entirely<br/>
`"FinishClicked"`: the player has clicked on the finish button<br/>
`"ShiftDeck"`: the player has clicked on the deck to reveal the next 3 cards<br/>
`"UndoShiftDeck"`: the player has clicked on the deck to reveal the next 3 cards<br/>
`"TurnDeck"`: the deck had no cards left and the player has turned the deck around<br/>
`"UndoTurnDeck"`:
`"ScoreFrom{MoveType}"`: the player has earned points from `Deck`, `Foundation` or `Tableau`
`"UndoScoreFrom{MoveType}"`: