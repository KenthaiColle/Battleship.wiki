SeaGrid.vb = The game grid

**AIHardPlayer**
This is a type of player with hard difficulty.

**AIMediumPlayer**
This is a type of player with medium difficulty.

**AIOption**
This is the function to choose the difficulty of the AI Player.

**AIPlayer**
This is a type of player with easy difficulty. It is the default AI Player.

**AttackResult**
This is a function that displays a textual description of a battleship attack.

**BattleShipsGame**
This is one of the main function of the game. This code adds two player into the game, and ensures that  both players' ships are all deployed before starting the game. It also allows the players to shoot and swap turns between players, and check if players' ships are destroyed.

**DeploymentController*
This is a function that controls the player's actions during the deployment phase.

**Direction**
This code creates two enumeration for the direction of the ship's orientation. LeftRight (horizontal) and UpDown (vertical).

**DiscoveryController**
This function handles input during the discovery phase of the game. Escape opens the menu, and clicking the mouse will attack a location.

**EndingGameController**
This function handles interaction at the end of a game. It shows the end result screen, shows the win/lose state.

**GameController**
This function handles most of the game. It manages user input, and display the current state of the game.

**GameLogic**
This code is used to open a new Graphics Window, load resources, and loop the game until the resources and audio are let free in the end.

**GameMain**
This code sets up the Graphics Window and runs the game loop.

**GameResources**
This code is used to use all the resources available for the game, such as fonts, images, sounds, music etc.

**GameState**
This code functions to call other codes to make sure that the game state progresses correctly.

**HighScoreController**
