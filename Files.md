# Outline of current files
## src
**DeploymentController**  
controls the player actions during ship deployment  
**DiscoveryController**  
handles the battle phase  
**EndingGameController**  
responsible for managing the interactions at the end of a game   
**GameController**  
responsible for controlling the game, managing user input and displaying the current state of the game  
**GameLogic**  
main game loop  
**GameResources**  
loads resources so they are available when required  
**GameState**  
controls the actions and view displayed to the player  
**HighScoreController**  
controls displaying and collecting high score data  
**MenuController**  
handles the drawing and user interactions from the menus in the game (main menu, game menu, settings menu)  
**UtilityFunctions**  
utility methods for drawing aand interacting with the mouse  
### Model
**AIHardPlayer**  
ai for hard player  
**AIMediumPlayer**  
ai for medium player  
**AIOption**  
the different ai levels  
**AIPlayer**  
ai for easy player  
**AttackResult**  
gives the result after a shot has been made   
**BattleShipsGame**  
controls adding people to the game, making sure both players ships are deployed before starting. Controls each players turns and will check if a players ships are all destroyed.  
**Direction**  
the direction the ship can be oriented  
**ISeaGrid**  
defines the read only interface of a grid and allows each player to see and attack their opponents grid  
**Player**  
has its own playergrid and can see enemygrid can also check if all ships are destroyed  
**ResultOfAttack**  
the result of an attack  
**SeaGrid**  
the grid upon which the ships are deployed  
**SeaGridAdapter**  
allows the ship tiles to change into a sea tile if they are unhit   
**Ship**  
all the details of a ship  
**ShipName**  
the names of all ships in the game  
**Tile**  
title knows its location of the grid, if it is a ship and it has been shot before.  
**TileView**  
the values that are visable for a given tile  

# Unused files
## Any files that appear to be unused will be listed below
**Resources\images**
- fdFile.png
- fdFolder.png

**Resources\fonts**
- maven_pro_regular.ttf

# Existing TODO, BUG or FIXME comments
After analysing the existing codebase thoroughly, no obvious TODO, FIXME or BUG comments can be found.