**The following files are part of the Battleship game and what each file does:**

src code folder	Description
**Utility Functions**	This file includes a number of utility methods for drawing and interacting with the mouse:
•	Determines if the mouse is in given rectangle
•	Draws a large field using the grid and the indicated players ships
•	Draws a small field, showing the attacks made and the locations of the players ship
•	Draws the player's grid and ships.
•	Draws the message to the screen
•	Draws the background for the current state of the game
**Menu Controller**	The menu controller handles the drawing and user interactions from the menus in the game. These include the main menu, game menu and the settings menu.
•	The menu structure for the game.
•	Handles the processing of user input when the main menu is showing
•	Handle input - Player can return to the game, surrender, or quit entirely
•	Draws the main menu to the screen.
•	Draws the Game menu to the screen
•	Draw the buttons associated with a top level menu.
•	Determines if the mouse is over one of the button in the main menu.
•	Checks if the mouse is over one of the buttons in a menu.
•	A button has been clicked, perform the associated action.
•	The game menu was clicked, perform the button's action.
**High Score Controller**	Controls displaying and collecting high score data:
•	The score structure is used to keep the name and score of the top players together.
•	Allows scores to be compared to facilitate sorting
•	Draws the high scores to the screen.
•	Handles the user input during the top score screen.
•	Read the user's name for their highsSwinGame.
**Game State**	The Game States represent the state of the Battleships game play. This is used to control the actions and view displayed to the player i.e. The player has quit. Show ending credits and terminate the game
**Game Resources** 	It contains the resources required for the gameplay i.e. images, sounds fonts etc.
**Game Logic**	It contains a set of instructions in a logical manner i.e. when to start/stop the music, opening the graphics window, loading particular images and loops.
Game Controller	The Game Controller is responsible for controlling the game, managing user input, and displaying the current state of the game:
•	Returns the current state of the game, indicating which screen is currently being used
•	Creates players, creates game
•	Listens to the game grids for any changes and redraws the screen when the grids change
•	Listens for attacks to be completed.
•	Completes the deployment phase of the game and switches to the battle mode (Discovering state)
**Ending Game Controller**	The EndingGameController is responsible for managing the interactions at the end of a game:
•	Draw the end of the game screen, shows the win/lose state
•	Handle the input during the end of the game. Any interaction will result in it reading in the highsSwinGame.
**Discovery Controller**	The battle phase is handled by the DiscoveryController:
•	Handles input during the discovery phase of the game.
•	Attack the location that the mouse if over.
•	Draws the game during the attack phase.
**Deployment Controller **	The DeploymentController controls the player’s actions during the deployment phase:
•	Involves selecting the ships, deploying ships, changing the direction of the ships to add, randomizing deployment, end then ending deployment
•	The user has clicks somewhere on the screen, check if it is a deployment and deploy the current ship if that is the case.
•	Draws the deployment screen showing the field and the ships that the player can deploy.
•	Gets the ship that the mouse is currently over in the selection panel.

**Model folder	Description**
**AI Hard Player**	AIHardPlayer is a type of player. This AI will know directions of ships when it has found 2 ship tiles and will try to destroy that ship. If that ship is not destroyed it will shoot the other way. Ship still not destroyed, then the AI knows it has hit multiple ships. Then will try to destroy all around tiles that have been hit.
**AI Medium Player**	The AIMediumPlayer is a type of AIPlayer where it will try and destroy a ship if it has found a ship
**AI Option**	The different AI levels.
**AI Player**	The AIPlayer is a type of player. It can randomly deploy ships, it also has the functionality to generate coordinates and shoot at tiles:
•Location can store the location of the last hit made by an AI Player. The use of which determines the difficulty.
**Attack Result**	AttackResult gives the result after a shot has been made i.e. The result of the attack, The ship, if any, involved in this result etc.
BattleShips Game	The BattleShipsGame controls a big part of the game. It will add the two players to the game and make sure that both players’ ships are all deployed before starting the game. It also allows players to shoot and swap turns between players. It will also check if players are destroyed.
**Direction ** The direction the ship can be oriented. i.e. right/left/down/up
**SeaGrid **	The SeaGrid is the grid upon which the ships are deployed:
•The grid is viewable via the ISeaGrid interface as a read only grid. This can be used in conjuncture with the SeaGridAdapter to mask the position of the ships.
**Sea Grid Adapter**	The SeaGridAdapter allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile.
Ship	A Ship has all the details about itself. For example the ship name, size, number of hits taken and the location. It’s able to add tiles, remove, and hits taken and if it’s deployed and destroyed. Deployment information is supplied to allow ships to be drawn.
**Ship Name**	The names of all of the ships in the game.
**Tile**	Tile knows its location on the grid, if it is a ship and if it has been shot before.
**Tile View**	The values that are visible for a given tile.
