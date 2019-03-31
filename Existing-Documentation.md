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
1. CurrentState method - information regarding what the method returns already documented in <summary>, repeated in <returns> (line 23)
2. HumanPlayer method - information regarding what the method returns already documented in <summary>, repeated in <returns> (line 34)
3. ComputerPlayer method - information regarding what the method returns already documented in <summary>, repeated in <returns> (line 45)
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
* There are some redundant information in Message method: information regarding what the method returns already documented in <summary>, repeated in <returns> (line 179)
* After converting to C#, we might consider adding documentation for the following methods:
1.	DrawAnimationSequence * line 263
2.	DrawAnimations * line 257
3.	UpdateAnimations * line 242
4.	AddAnimation * line224
5.	AddSplash * line218
6.	AddExplosion* line214
