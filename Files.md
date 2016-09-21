# Outline of current files
## src
**DeploymentController**  
controls the player actions during ship deployment  
fully documented

**DiscoveryController**  
handles the battle phase  
fully documented

**EndingGameController**  
responsible for managing the interactions at the end of a game   
fully documented

**GameController**  
responsible for controlling the game, managing user input and displaying the current state of the game  
missing player hit and player miss documentation

**GameLogic**  
main game loop  
fully documented
**GameResources**  
loads resources so they are available when required  
missing font, load sounds, load music, show loading screen, play swingame intro, show message, end loading screen, new resources and free resources documentation.
**GameState**  
controls the actions and view displayed to the player  
fully documented
**HighScoreController**  
controls displaying and collecting high score data  
missing clear scores and text read as ascii documentation
**MenuController**  
handles the drawing and user interactions from the menus in the game (main menu, game menu, settings menu)  
Fully documented
**UtilityFunctions**  
utility methods for drawing aand interacting with the mouse 
missing add explosions, add splash and all animation documentation
### Model
**AIHardPlayer**  
ai for hard player
fully documented  
**AIMediumPlayer**  
ai for medium player  
fully documented
**AIOption**  
the different ai levels  
fully documented
**AIPlayer**  
ai for easy player  
fully documented
**AttackResult**  
gives the result after a shot has been made   
fully documented
**BattleShipsGame**  
controls adding people to the game, making sure both players ships are deployed before starting. Controls each players turns and will check if a players ships are all destroyed.  
fully documented
**Direction**  
the direction the ship can be oriented 
fully documented 
**ISeaGrid**  
defines the read only interface of a grid and allows each player to see and attack their opponents grid 
fully documented 
**Player**  
has its own playergrid and can see enemygrid can also check if all ships are destroyed  
missing score and hits documentation
**ResultOfAttack**  
the result of an attack  
fully documented
**SeaGrid**  
the grid upon which the ships are deployed  
fully documented
**SeaGridAdapter**  
allows the ship tiles to change into a sea tile if they are unhit  
fully documented 
**Ship**  
all the details of a ship  
missing column, direction, hit and is destroyed documentation
**ShipName**  
the names of all ships in the game  
fully documented
**Tile**  
title knows its location of the grid, if it is a ship and it has been shot before.  
fully documented
**TileView**  
the values that are visable for a given tile  
fully documented

# Unused files
## Any files that appear to be unused will be listed below
**Resources\images**
- fdFile.png
- fdFolder.png

**Resources\fonts**
- maven_pro_regular.ttf

# Existing TODO, BUG or FIXME comments
After analysing the existing codebase thoroughly, no obvious TODO, FIXME or BUG comments can be found.