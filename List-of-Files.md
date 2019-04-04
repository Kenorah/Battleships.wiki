#  /battleships/src

**DeploymentController.vb** <br/>
The DeploymentController controls the players actions during the deployment phase.

**DiscoveryController.vb** <br/>
The battle phase is handled by the DiscoveryController.

**EndingGameController.vb** <br/>
The EndingGameController is responsible for managing the interactions at the end of a game.

**GameController.vb** <br/>
The GameController is responsible for controlling the game, managing user input, and displaying the current state of the game.

**GameLogic.vb** <br/>
Main function of the program

**GameResources.vb** <br/>
Loads the programs fonts, images, sounds, and music

**GameState.vb** <br/>
The GameStates represent the state of the Battleships game play. This is used to control the actions and view displayed to the player.

**HighScoreController.vb** <br/>
Controls displaying and collecting high score data.

**MenuController.vb** <br/>
The menu controller handles the drawing and user interactions from the menus in the game. These include the main menu, game menu and the settings menu.

**UtilityFunctions.vb** <br/>
This includes a number of utility methods for drawing and interacting with the Mouse.


# /battleships/src/model

**AIHardPlayer.vb** <br/>
AIHardPlayer is a type of player. This AI will know directions of ships when it has found 2 ship tiles and will try to destroy that ship. If that ship is not destroyed it will shoot the other way. Ship still not destroyed, then the AI knows it has hit multiple ships. Then will try to destoy all around tiles that have been hit.

**AIMediumPlayer.vb** <br/>
The AIMediumPlayer is a type of AIPlayer where it will try and destroy a ship if it has found a ship.

**AIOption.vb** <br/>
The different AI levels.

**AIPlayer.vb** <br/>
The AIPlayer is a type of player. It can readomly deploy ships, it also has the functionality to generate coordinates and shoot at tiles

**AttackResult.vb** <br/>
AttackResult gives the result after a shot has been made.

**BattleshipsGame.vb** <br/>
The BattleShipsGame controls a big part of the game. It will add the two players to the game and make sure that both players ships are all deployed before starting the game. It also allows players to shoot and swap turns between player. It will also check if players are destroyed.

**Direction.vb** <br/>
The direction the ship can be oriented.

**ISeaGrid.vb** <br/>
The ISeaGrid defines the read only interface of a Grid. This allows each player to see and attack their opponents grid.

**Player.vb** <br/>
Player has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if all ships are deployed and if all ships are detroyed. A Player can also attach.

**ResultofAttack.vb** <br/>
The result of an attack.

**SeaGrid.vb** <br/>
The SeaGrid is the grid upon which the ships are deployed.

**SeaGridAdapter.vb** <br/>
The SeaGridAdapter allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile.

**Ship.vb** <br/>
A Ship has all the details about itself. For example the shipname, size, number of hits taken and the location. Its able to add tiles, remove, hits taken and if its deployed and destroyed.

**ShipName.vb** <br/>
The names of all of the ships in the game.

**Tile.vb** <br/>
Tile knows its location on the grid, if it is a ship and if it has been shot before.

**TileView.vb** <br/>
The values that are visable for a given tile.

# /battleships
**build.sh** <br/>
compiles the program

**run.sh** <br/>
runs the program

**clean.sh** <br/>
cleans the program

**README.md** <br/>
contains useful information regarding how to use the program

**out.log** <br/>
contains infomation about the build data

**contributors.txt** <br/>
list of contributors

# /battleships/Resources
**highscores.txt** <br/>
stores the highscores for the game

**SwinGame.icns** <br/>
**SwinGame.ico** <br/>

# /battleships/Resources/animations
**splash.txt** <br/>
The splash and explosion animation

**startup.txt** <br/>
The SwinGame splash screen

# /battleships/Resources/bundles
**FileDialog.txt** <br/>
Loads images, fonts, sound effects, and panels

**splash.txt** <br/>
This loads all of the resourced used by the splash screen

# /battleships/Resources/fonts
**arial.ttf** <br/>
**cour.tff** <br/>
**ffaccess.ttf** <br/>
**maven_pro_regular.ttf** <br/>

# /battleships/Resources/images
**deploy.jpg** <br/>
**deploy_button_hl.png** <br/>
**deploy_dir_button_horiz.png** <br/>
**deploy_dir_button_vert.png** <br/>
**deploy_play_button.png** <br/>
**deploy_randomize_button.png** <br/>
**discover.jpg** <br/>
**explosion.png** <br/>
**fdFile.png** <br/>
**fdFolder.png** <br/>
**FileDialog_Active.png** <br/>
**FileDialog_Background.png** <br/>
**FileDialog_Inactive.png** <br/>
**FileDialog_Scroll.png** <br/>
**FileDialog_ScrollSmall.png** <br/>
**loader_empty.png** <br/>
**loader_full.png** <br/>
**main_page.jpg** <br/>
**ship_deploy_horiz_1.png** <br/>
**ship_deploy_horiz_2.png** <br/>
**ship_deploy_horiz_3.png** <br/>
**ship_deploy_horiz_4.png** <br/>
**ship_deploy_horiz_5.png** <br/>
**ship_deploy_vert_1.png** <br/>
**ship_deploy_vert_2.png** <br/>
**ship_deploy_vert_3.png** <br/>
**ship_deploy_vert_4.png** <br/>
**ship_deploy_vert_5.png** <br/>
**splash.png** <br/>
**SplashBack.png** <br/>
**Swinburne.jpg** <br/>
**SwinGameAni.jpg** <br/>
**SwinGameAni.png** <br/>

# /battleships/Resources/panels
**FileDialog.txt** <br/>
Load bitmaps for the panel and load Fonts for labels before creating panels.

# /battleships/Resources/sounds
**error.wav** <br/>
**hit.wav** <br/>
**horrordrone.mp3** <br/>
**lose.wav** <br/>
**sink.wav** <br/>
**SwinGameStart.ogg** <br/>
**SwinGameStart.wav** <br/>
**watershot.wav** <br/>
**winner.wav** <br/>

# /battleships/lib
**cygpath** <br/>
**SwinGame.dll** <br/>
**SwinGame.dll.mdb** <br/>

# /battleships/lib/godly
**libSGSDK.dylib** <br/>

# /battleships/lib/mac
**libSGSDK.dylib** <br/>

# /battleships/lib/sdl13
**libSGSDK.dylib** <br/>

# /battleships/lib/win
**jpeg.dll** <br/>
**libfreetype-6.dll** <br/>
**libogg-0.dll** <br/>
**libpng12-0.dll** <br/>
**libpng13.dll** <br/>
**libtiff-3.dll** <br/>
**libvorbis-0.dll** <br/>
**libvorbisfile-3.dll** <br/>
**mikmod.dll** <br/>
**ogg.dll** <br/>
**SDL.dll** <br/>
**SDL_gfx.dll** <br/>
**SDL_image.dll** <br/>
**SDL_mixer.dll** <br/>
**SDL_net.dll** <br/>
**SDL_ttf.dll** <br/>
**SGSDK.dll** <br/>
**smpeg.dll** <br/>
**swingame.rc** <br/>
**zlib1.dll** <br/>

# /battleships/bin/Debug
**battleships.exe** <br/>
**battleships.pdb** <br/>
**jpeg.dll** <br/>
**libfreetype-6.dll** <br/>
**libogg-0.dll** <br/>
**libpng12-0.dll** <br/>
**libpng13.dll** <br/>
**libtiff-3.dll** <br/>
**libvorbis-0.dll** <br/>
**libvorbisfile-3.dll** <br/>
**mikmod.dll** <br/>
**ogg.dll** <br/>
**SDL.dll** <br/>
**SDL_gfx.dll** <br/>
**SDL_image.dll** <br/>
**SDL_mixer.dll** <br/>
**SDL_net.dll** <br/>
**SDL_ttf.dll** <br/>
**SGSDK.dll** <br/>
**smpeg.dll** <br/>
**SwinGame.dll** <br/>
**zlib1.dll** <br/>
