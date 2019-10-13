## AIHardPlayer.cs 
### AIHardPlayer : AIPlayer 
AIHardPlayer is a type of player. This AI will know directions of ships. > When it has found 2 ship tiles and will try to destroy that ship. If that ship is not destroyed it will shoot the other way. Ship still not destroyed, then the AI knows it has hit multiple ships. Then will try to destoy all around tiles that have been hit.

### Target() 
Target allows the AI to know more things, for example the source of a shot target 

### Location ShotAt() 
The target shot at.

### Location Source() 
The source that added this location as a target.

### bool SameRow() 
If source shot and shootat shot are on the same row then give a boolean true
 
### bool SameColumn() 
If source shot and shootat shot are on the same column then give a boolean true

### enum AIStates 
Private enumarator for AI states. currently there are two states, the AI can be 
searching for a ship, or if it has found a ship it will target the same ship

### GenerateCoords(ref int row, ref int column) 
GenerateCoords will call upon the right methods to generate the appropriate 
shooting coordinates

### TargetCoords(ref int row, ref int column) 
TargetCoords is used when a ship has been hit and it will try and destroy this ship 

### SearchCoords(ref int row, ref int column) 
SearchCoords will randomly generate shots within the grid if its not hit that tile already 

### ProcessShot(int row, int col, AttackResult result) 
ProcessShot is able to process each shot that is made and call the right methods 
Belonging to that shot. For example, if its a miss = do nothing, if it's a hit = process that hit location 

### ProcessDestroy(int row, int col, Ship ship) 
ProcessDetroy is able to process the destroyed ships targets and remove _LastHit 
targets.will also call RemoveShotsAround to remove targets that it was going to shoot

### RemoveShotsAround(Location toRemove) 
RemoveShotsAround will remove targets that belong to the destroyed shipChecking the source of the targets belongs to the destroyed ship. If they don't put them on a stack. Clear the targets stack and move all the targets that still need to be shot at back onto the targets stack.

### ProcessHit(int row, int col) 
ProcessHit gets the last hit location coordinates and will ask AddTarget to create targets around that location by calling the method four times each time with a new location around the last hit location. It will then set the state of the AI and if it's not Searching or targetingShip then start ReOrderTargets. 

### ReOrderTargets() 
ReOrderTargets will optimise the targeting by reorderin the stack that the targets are in.By putting the most important targets at the top they are the ones that will be shot at first. 

### MoveToTopOfStack(int row, int column) 
MoveToTopOfStack will re-order the stack by checkin the coordinates of each target. If they have the right column or row values it will be moved to the _Match stack else
put it on the _NoMatch stack. Then move all the targets from the _NoMatch stack 
back on .
The_Targets stack, these will be at the bottom making them less important. The move all the targets from the _Match stack on the _Targets stack, these will be on the 
top nd will there for be shot at first 

### AddTarget(int row, int column) 
AddTarget will add the targets it will shoot onto a stack 

## AIOption.cs
### enum AIOption
The different AI levels. 

### class Location
Location can store the location of the last hit made by an AI Player. The use of which determines the difficulty.
### bool operator ==(Location @this, Location other)
Check if two locations are equal
### Location(int row, int column)
Sets the last hit made to the local variables
### AttackResult Attack()
The AI takes its attacks until its go is over.
### Delay()
Wait a short period to simulate the think time.

## BattleShipsGame.cs
### class BattleShipsGame
The BattleShipsGame controls a big part of the game. It will add the two players to the game and make sure that both players ships are all deployed before starting the game. It also allows players to shoot and swap turns between player. It will also check if players are destroyed.
### AttackCompletedHandler(object sender, AttackResult result)
The attack delegate type is used to send notifications of the end of an attack by a player or the AI.
### event AttackCompletedHandler AttackCompleted
The AttackCompleted event is raised when an attack has completed. This is used by the UI to play sound effects etc.
### AddDeployedPlayer(Player p)
AddDeployedPlayer adds both players and will make sure that the AI player deploys all ships.
### CompleteDeployment() 
Assigns each player the other's grid as the enemy grid. This allows each player to examine the details visible on the other's sea grid.
### AttackResult Shoot(int row, int col)
Shoot will swap between players and check if a player has been killed. It also allows the current player to hit on the enemygrid.

## Direction.cs
### enum Direction
The direction the ship can be oriented.

## ISeaGrid.cs
### interface ISeaGrid
The ISeaGrid defines the read only interface of a Grid. This allows each player to see and attack their opponents grid.

## Player.cs
### class Player : IEnumerable<Ship> 
Player has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if all ships are deployed and if all ships are detroyed. A Player can also attach.

### IEnumerator<Ship> GetShipEnumerator()
Makes it possible to enumerate over the ships the player has.
### AttackResult Attack()
Vital Attack allows the player to shoot.
### AttackResult Shoot(int row, int col)
Shoot at a given row/column. Return the result of the attack.
### RandomizeDeployment() 
Generate random position until the ship can be placed. Check if the position have ship, if position unplaceable, generate new coordinates.


## ResultsOfAttack.cs
### enum ResultOfAttack
The result of an attack. For example, the player hit something, player missed or player destroyed a ship.

## SeaGrid.cs
### class SeaGrid : ISeaGrid
The SeaGrid is the grid upon which the ships are deployed. The grid is viewable via the ISeaGrid interface as a read only grid. This can be used in conjuncture with the SeaGridAdapter to mask the position of the ships.
### SeaGrid(Dictionary<ShipName, Ship> ships)
SeaGrid constructor, a seagrid has a number of tiles stored in an array
### MoveShip(int row, int col, ShipName ship, Direction direction)
MoveShips allows for ships to be placed on the seagrid
### AddShip(int row, int col, Direction direction, Ship newShip)
AddShip add a ship to the SeaGrid
### AttackResult HitTile(int row, int col)
HitTile hits a tile at a row/col, and whatever tile has been hit, result will be displayed.
SeagGridAdapter.cs
### MyGrid_Changed(object sender, EventArgs e)
MyGrid_Changed causes the grid to be redrawn by raising a changed event
### AttackResult HitTile(int row, int col)
HitTile calls oppon _MyGrid to hit a tile at the row, col

## Ship.cs
### Deployed(Direction direction, int row, int col)
Record that the ship is now deployed.

## ShipName.cs
### enum ShipName
The names of all of the ships in the game.

## Tile.cs
### class Tile
Tile knows its location on the grid, if it is a ship and if it has been shot before.
### Tile(int row, int col, Ship ship)
The tile constructor will know where it is on the grid and is it a ship.
### ClearShip()
Clearship will remove the ship from the tile.
### TileView View
View is able to tell the grid what the tile is.
### Shoot()
Shoot allows a tile to be shot at, and if the tile has been hit before it will give an error.

## TileView.cs
### enum TileView 
The values that are visable for a given tile.

## DeploymentController.cs
### static class DeploymentController
The DeploymentController controls the players actions during the deployment phase.
### HandleDeploymentInput()
Handles user input for the Deployment phase of the game. Involves selecting the ships, deploying ships, changing the direction of the ships to add, randomizing deployment, end then ending deployment.
### DoDeployClick()
The user has clicked somewhere on the screen, check if its is a deployment and deploy the current ship if that is the case. If the click is in the grid it deploys to the selected location with the indicated direction.
### DrawDeployment()
Draws the deployment screen showing the field and the ships that the player can deploy.
### GetShipMouseIsOver()
Gets the ship that the mouse is currently over in the selection panel.

## DiscoveryController.cs
### class DiscoveryController
The battle phase is handled by the DiscoveryController.
### HandleDiscoveryInput()
Handles input during the discovery phase of the game.
### DoAttack()
Attack the location that the mouse if over.
### DrawDiscovery()
Draws the game during the attack phase.

## EndingGameController.cs
### class EndingGameController
The EndingGameController is responsible for managing the interactions at the end of a game.
### HandleEndOfGameInput()
Handle the input during the end of the game. Any interaction will result in it reading in the highsSwinGame.

## GameController.cs
### class GameController
The GameController is responsible for controlling the game, managing user input, and displaying the current state of the game.
### StartGame()
Starts a new game. Creates an AI player based upon the _aiSetting.
### EndGame()
Stops listening to the old game once a new game is started
### GridChanged(object sender, EventArgs args)
Listens to the game grids for any changes and redraws the screen when the grids change.
### AttackCompleted(object sender, AttackResult result)	
Listens for attacks to be completed. Displays a message, plays sound and redraws the screen
### EndDeployment()
Completes the deployment phase of the game and switches to the battle mode (Discovering state). This adds the players to the game before switching state.
### Attack(int row, int col)
Gets the player to attack the indicated row and column.
### AIAttack()
Gets the AI to attack. Checks the attack result once the attack is complete.
### CheckAttackResult(AttackResult result)
Checks the results of the attack and switches to Ending the Game if the result was game over. 
### DrawScreen()
Draws the current state of the game to the screen. What is drawn depends upon the state of the game.
### AddNewState(GameState state)
Move the game to a new state.
### SwitchState(GameState newState)
End the current state and add in the new state.
### EndCurrentState()
Ends the current state, returning to the prior state
### SetDifficulty(AIOption setting)
Sets the difficulty for the next level of the game.

## GameResources.cs
### LoadResources()
The Resources Class stores all of the Games Media Resources, such as Sounds, Music.

## GameState.cs
### enum GameState
The GameStates represent the state of the Battleships game play. This is used to control the actions and view displayed to the player.

## HighScoreController.cs
### class HighScoreController
Controls displaying and collecting high score data.
### SaveScores()
Saves the scores back to the highscores text file.
### DrawHighScores()
Draws the high scores to the screen.
### HandleHighScoreInput()
Handles the user input during the top score screen.
### ReadHighScore(int value)
Read the user's name for their highsSwinGame.

## MenuController.cs
### class MenuController
The menu controller handles the drawing and user interactions from the menus in the game. These include the main menu, game menu and the settings menu.
### HandleMainMenuInput()
Handles the processing of user input when the main menu is showing.
### HandleSetupMenuInput()
Handles the processing of user input when the main menu is showing
### HandleGameMenuInput()
Handle input in the game menu.
### HandleMenuInput(int menu, int level, int xOffset)
Handles input for the specified menu.
### DrawGameMenu()
Draws the Game menu to the screen
### DrawMainMenu()
Draws the main menu to the screen.
### DrawSettings()
Draws the settings menu to the screen.
### DrawButtons(int menu)
Draw the buttons associated with a top level menu. 
### bool IsMouseOverButton(int button)
Determined if the mouse is over one of the button in the main menu.
### bool IsMouseOverMenu(int button, int level, int xOffset)
Checks if the mouse is over one of the buttons in a menu.
### PerformMenuAction(int menu, int button)
A button has been clicked, perform the associated action.
### PerformSetupMenuAction(int button)
The setup menu was clicked, perform the button's action.
### PerformGameMenuAction(int button)
The game menu was clicked, perform the button's action.

## UtilityFunctions.cs
This includes a number of utility methods for drawing and interacting with the Mouse.
### bool IsMouseInRectangle(int x, int y, int w, int h)
Determines if the mouse is in a given rectangle.
### void DrawField(ISeaGrid grid, Player thePlayer, bool showShips)
Draws a large field using the grid and the indicated player's ships.
### DrawCustomField()
Draws the player's grid and ships.
### DrawMessage()
Draws the message to the screen
### DrawBackground()
Draws the background for the current state of the game




	






 









