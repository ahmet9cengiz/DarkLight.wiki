Welcome to the DarkLight documentation page.

Game Overview:
        DarkLight is a stealth strategy game that requires the player to collect coins while progressing through 
        levels before the sun rises. As the player moves through the level there will be orbs of light that the 
        user has to avoid, once the user reaches the top of the tower there will be a "key coin" that moves the 
        user to the next level

Game Flow Summary:
       1.  The game will start will start by giving the user background information on the game. After the user
           progresses past this screen they will be loaded into the first level.
       2.  The user will progress through the level collecting coins and avoid orbs of light.  The level ends when 
           the user reaches the "key coin" that is at the end of the level.
 

Gameplay and  Mechanics
	Gameplay -- The user will control their character and collect coins while sticking to the shadows to avoid 
        orbs of light that represent spot lights.  The user must also progress quickly through the level so that 
        they are done before the sun rises.
3.1.1.	Game Progression -- The user will progress to the next level after collecting the "key coin".  Picking 
        this coin up progresses the game to the next level.
3.1.2.	Mission/challenge Structure -- Collect as many coins as you can to increase your score.
3.1.2.1 *A timer could be implemented to make light sources cast longer rays the longer the user is on the level. 
        This could create a risk/reward structure that encourages the user to collect as many coins as quickly as 
        possible.
3.1.2.2 *An alternative to 3.1.2.1 could be that the brightness of the light is increased as the number of coins 
        decreases
3.1.3.	Puzzle Structure -- Random dungeon creation past the intro levels.
3.1.3.1.*Boss levels could be implemented by having every N levels not be random 

3.1.4.	Objectives:
3.1.4.1 The objective for single player is to progress to the highest level possible
3.1.4.1.1 Once the main mechanics are ironed out we could create a narrative to allow the game to tell a story.
 
3.1.4. The objective for multiplayer player is to complete a certain number of levels.  Then based on number of 
       coins collected and time taken the users health value is altered.  The two users will then try and compete 
       in some way: fight/race to collect the most coins on a specific level

3.2.	Mechanics:
3.2.1.	Physics –- The game worlds camera will be top down so most physics will need to be altered to reflect this
3.2.2.	Movement in the game -- Movement in the game will be linear in 8 directions
3.2.3.	Objects –- Objects in the game (coins) will be collected on collision
3.2.5.	Combat -- At a minimum will have ray tracing collision based on the orb of light obstacles.  Colliding 
        with this will cause either a loss of health or reduce the users speed
3.2.5.1 *Functionality for the user to be able to shoot a laser could be added
3.2.5.2 *Users could also be give a way to hide/become invisible briefly 

3.2.7.	Screen Flow -- The game should open to a title screen.  After passing the title screen it should open to a 
        menu that has two options: play and options/help.  The play option will start the game
3.2.7.1 *The menu will expand as more functionality is added.  A multiplayer option will lead to a new screen 
        that allows the user to pick between split screen or connecting to a server. A high score menu could 
        contain the list of users that scored the highest(could also/or display after eog) 

3.3.	Game Options – What are the options and how do they affect game play and mechanics?
3.4.	Replaying and Saving -- Allow the user to replay.  No save mechanism 



4.0.	Story, Setting and Character  
4.1.	Story and Narrative – Includes back story, plot elements, game progression, and cut scenes.  Cut scenes descriptions include the actors, the setting, and the storyboard or script.
4.2.	Game World
4.2.1.	General look and feel of world
4.2.2.	Areas, including the general description and physical characteristics as well as how it relates to the rest of the world (what levels use it, how it connects to other areas)
4.3.	Characters.  Each character should include the back story, personality, appearance, animations, abilities, relevance to the story and relationship to other characters 


5.0.	Levels
5.1.	Levels.  Each level should include a synopsis, the required introductory material (and how it is provided), the objectives, and the details of what happens in the level.  Depending on the game, this may include the physical description of the map, the critical path that the player needs to take, and what encounters are important or incidental.
5.2.	Training Level


6.0.	Interface
6.1.	Visual System.  If you have a HUD, what is on it?  What menus are you displaying? What is the camera model?
6.2.	Control System – How does the game player control the game?   What are the specific commands?
6.3.	Audio, music, sound effects
6.4.	Help System


7.0.	Artificial Intelligence:
7.1.	Opponent  and Enemy AI – The active opponent that plays against the game player and therefore requires strategic decision making 
7.2.	Non-combat and Friendly Characters
7.3.	Support AI -- Player and Collision Detection, Pathfinding


8.0.	Technical 
8.1.	Target Hardware
8.2.	Development hardware and software, including Game Engine
8.3.	Network requirements
9.0.	Game Art – Key assets, how they are being developed.  Intended style.



