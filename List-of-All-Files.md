* Model files
* AIHardPlayer.cs           # AI difficulty of Hard - Smart enough to destroy ships
* AIMediumPlayer.cs         # AI difficulty of Medium - Will try to destroy ships
* AIOption.cs               # AI difficulty options where it can be changed
* AIPlayer.cs               # AI difficulty of Normal - Randomly shoots
* AttackResult.cs           # Announce a the result attack
* BattleShipsGame.cs        # Main class of the game
* Direction.cs              # Direction of the ship
* ISeaGrid.cs               # Interface of the grid
* Player.cs                 # The player himself
* ResultOfAttack.cs         # Result of an attack
* SeaGrid.cs                # The sea grid for the game
* SeaGridAdapter.cs         # Allows the change from ship tile to sea tile
* Ship.cs                   # Properties/Details of a ship
* ShipName.cs               # Name of all ships in the game
* Tile.cs                   # Tile remembers its location on the grid; either a dead/alive ship
* TileView.cs               # Visible values for a given tile

* **Source files**
* DeploymentController.cs     # Controls actions during game
* DiscoveryController.cs      # Handles the game action(E.g Attack)
* EndingGameController.cs     # Manage the interaction at the end of a game
* GameController.cs           # Functional controller to play the game
* GameLogic.cs                # Contains the logic for the game
* GameResources.cs            # Fonts,Images,Music and Sounds are used to process in the game
* GameState.cs                # State of the game play
* HighScoreController.cs      # Displays high score data
* MenuController.cs           # Handles drawing of the game and user interaction from menu
* UtilityFunctions.cs         # Utility methods for drawing/interacting with a mouse