# battleships/src

***

## DeploymentController.vb

* Controls the player's actions during the "deployment phase" (setting up the position of our ships)
* Each method has been documented properly via comments

## DiscoveryController.vb

* Controls the "battle phase"
* Each method has been documented properly via comments

## EndingGameController.vb

* Responsible for managing end game interactions (win/lose)
* Each method has been documented properly via comments

## GameController.vb

* Responsible for controlling the game, managing user input, and displaying the current state of the game
* Each method has been documented via comments, but there are some redundant information in the following methods:
1. CurrentState method - information regarding what the method returns already documented in summary, repeated in <returns> (line 23)
2. HumanPlayer method - information regarding what the method returns already documented in summary, repeated in returns (line 34)
3. ComputerPlayer method - information regarding what the method returns already documented in summary, repeated in returns (line 45)
* There are some methods that have not been commented, so it clarity may be an issue
1. PlayHitSequence method - Line 112
2. PlayMissSequence method - Line 122


## GameLogic.vb

* The main function of the game
* Code has been documented properly via comments

## GameResources.vb

* Responsible for the game's media (e.g. fonts, images, sounds)
* Only 5 methods has been documented via comments, those are:
1.	GameFont
2.	GameImage
3.	GameSound
4.	GameMusic
5.	LoadResources

* After converting to C#, we might consider adding documentation for the following methods:
1.	FreeResources - line 264
2.	FreeMusic - line 257
3.	FreeSound - line 250
4.	FreeImages - line 243
5.	FreeFont - line 236
6.	NewMusic - line 232
7.	NewSound - line 228
8.	NewTransparentColourImage - line 224
9.	NewTransparentColorImage - line 220
10.	NewImage - line 216
11.	NewFont - line 212
12.	EndLoadingScreen - line 198
13.	PlaySwinGameIntro - line 158
14.	ShowLoadingScreen - line 142
15.	LoadMusic - line 49
16.	LoadSounds - line 39
17.	LoadFonts - line 6

## GameState.vb

* Represents the state of gameplay in Battleships. This is used to control the actions and view displayed to the player. 
* Each method has been documented properly via comments

## HighScoreController.vb

* Controls displaying and collecting high score data 
* Each method has been documented properly via comments

## MenuController.vb

* Handles the drawing and user interactions from the menus in the game. (include the main menu, game menu and settings menu.)
* Each method has been documented properly via comments

## UtilityFunctions.vb

* Includes a number of utility methods of drawing and interacting with the mouse.
* Only 7 methods has been documented via comments, those are
1.	IsMouseInRectangle
2.	DrawField
3.	DrawSmallField
4.	DrawCustomField
5.	Message
6.	DrawMessage
7.	DrawBackground
* There are some redundant information in Message method: information regarding what the method returns already documented in summary, repeated in returns (line 179)
* After converting to C#, we might consider adding documentation for the following methods:
1.	DrawAnimationSequence - line 263
2.	DrawAnimations - line 257
3.	UpdateAnimations - line 242
4.	AddAnimation - line224
5.	AddSplash - line218
6.	AddExplosion - line214

# battleships/src/model

## AIHardPlayer.vb
* This AI will know directions of ships when it has found 2 ship tiles and will try to destroy that ship. (If that ship is not destroyed it will shoot the other way.)
* If the ship is still not destroyed, then the AI will know that it has hit multiple ships
* Then, it will try to destroy all around the tiles that it has hit successfully
* There are  some redundant information in the following methods:
1.	ShotAt - information regarding what the method returns already documented in summary, repeated in returns (line 23)
2.	ShotAt - information regarding what the method returns already documented in summary, repeated in returns (line 34)
* Each method has been documented properly via comments
## AIMediumPlayer.vb
* The AIMediumPlayer is a type of AIPlayer where it will try and destroy a ship if it has found a ship.
* Each method has been documented properly via comments
## AIOption.vb
* Is an enumeration for the AI’s difficulty level
* Comes in 3 levels: Easy, Medium, Hard
* Code is short and clear enough so it doesn’t require many comments
## AIPlayer.vb
* The AIPlayer is a type of player. It can randomly deploy ships, it also has the functionality to generate coordinates and shoot at tiles
* There are  some redundant information in the following methods:
1.	Row - information regarding what the method returns already documented in summary, repeated in returns (line 20)
2.	Column - information regarding what the method returns already documented in summary, repeated in returns (line 34)
* Each method has been documented properly via comments
## AttackResult.vb
* AttackResult gives the result after a shot has been made.
* There are  some redundant information in the following methods:
1.	Value - information regarding what the method returns already documented in summary, repeated in returns (line 16)
2.	Ship - information regarding what the method returns already documented in summary, repeated in returns (line 27)
3.	Text - information regarding what the method returns already documented in summary, repeated in returns (line 39)
* Each method has been documented properly via comments
## BattleshipsGame.vb
* This will add the two players to the game and make sure that both players ships are all deployed before starting the game.
* It also allows players to shoot and swap turns between players.
* It will also check if a player’s fleet has been completely destroyed.
* There are  some redundant information in the following methods:
1.	Player - information regarding what the method returns already documented in summary, repeated in returns (line 34)
## Direction.vb
* The direction a ship can be oriented in
* is an enumeration consisting of 2 values: LeftRight (Horizontal) and UpDown (Vertical)
* Code is short and clear enough so it doesn’t require many comments
## ISeaGrid.vb
* The ISeaGrid defines the read only interface of a Grid.
* This allows the players to see and attack their opponent’s grid.
* There are  some redundant information in the following methods:
1.	Item - information regarding what the method returns already documented in summary, repeated in returns (line 23)
* Each method has been documented properly via comments
## Player.vb
* The PlayerGrid is just a normal SeaGrid where the players ships can be deployed and seen.
* There are  some redundant information in the following methods:
1.	Game - information regarding what the method returns already documented in summary, repeated in returns (line 22)
2.	Ship - information regarding what the method returns already documented in summary, repeated in returns (line 98)
3.	Shots - information regarding what the method returns already documented in summary, repeated in returns (line 111)
4.	Missed - information regarding what the method returns already documented in summary, repeated in returns (line 128)
* Each method has been documented properly via comments
## ResultofAttack.vb
* The result of an attack
* Is an enumeration consisting of 5 values: Hit, Miss, Destroyed, ShotAlready, GameOver
* Code is short and clear enough so it doesn’t require many comments
## SeaGrid.vb
* The SeaGrid is the grid upon which the ships are deployed.
* The grid is viewable via the ISeaGrid interface as a read only grid.
* This can be used in conjuncture with the SeaGridAdapter to mask the position of the ships.
* There are  some redundant information in the following methods:
1.	Width - information regarding what the method returns already documented in summary, repeated in returns (line 29)
2.	Height - information regarding what the method returns already documented in summary, repeated in returns (line 40)
* Each method has been documented properly via comments
## SeaGridAdapter.vb
* allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile.
* Each method has been documented properly via comments
## Ship.vb
* A Ship has all the details about itself, such as ShipName, Size, Number, number of hits taken, and the location.
* Able to add tiles, remove, take hits, and find out whether it’s deployed or destroyed.
* There are  some redundant information in the following methods:
1.	Name - information regarding what the method returns already documented in summary, repeated in returns (line 23)
2.	Size - information regarding what the method returns already documented in summary, repeated in returns (line 38)
3.	Hits - information regarding what the method returns already documented in summary, repeated in returns (line 50)
* Each method has been documented properly via comments, except:
1.	IsDestroyed – Line 119
2.	Direction – Line73
3.	Column – Line 67
## ShipName.vb
* The names of all the ships in the game.
* Code is short and clear enough so it doesn’t require many comments
## Tile.vb
* Tile knows its location on the grid, if it is a ship and if it has been shot before.
* There are  some redundant information in the following methods:
1.	Column - information regarding what the method returns already documented in summary, repeated in returns (line 41)
* Each method has been documented properly via comments
## TileView.vb
* The values that are visible for a given tile.
* Is an enumeration consisting of 4 values: Sea, Miss, Ship, Hit
* Code is short and clear enough so it doesn’t require many comments



