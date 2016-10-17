#‘Jacked 
##Description: 
  

'Jacked is a 2D level-based, platform style, objective driven game against AI opponents.  The player will traverse a series of 2D maps that each represent a level, with the final level being the "boss" level.  The levels are completed when the player defeats the AI’s that are spawned when the level starts.  The player's objective is to these enemies with various weapons that “upgrade” as the level progress.  The only directions the character can travel are left, right, and up(by jumping) due to the game's nature of non-scrolling platform levels.  For visual aid, here is a picture of gameplay from a similar game:

![alt text](http://i0.wp.com/www.geekinitiative.com/wp-content/uploads/2015/03/momodorascreenshot.png "Cave Story")

##Level Design and How to Play: 
The game consists of four levels.  Each level is a single-screen 2D display with a beginning, exit, various spawned AI’s, and various obstacles.  Obstacles are purely for varied levels and dodging projectiles from enemies. 
  

The player has five options: “left”, “right”, “jump”, “crouch”, and “use weapon”.  Left and right moves the character in the respective directions.  Jump makes the character jump in the air and can be used to dodge projectiles from enemies or cross obstacles.  Use Weapon damages AI’s and is what the player uses to remove them from the level in order to progress.  As the weapons change, the execution will still be the same, but different results will occur (ex. Punch – melee function vs. gun – ranged function).  Crouch lowers the character’s elevation for the purpose of dodging ranged projectiles from enemies. 
  

The AI’s have the same functions, except for the jumping capabilities on some difficulties and levels and crouching capabilities on all levels.  As each level progresses, the AI’s have a fixed set of upgraded weapons that have different functionalities and interact with the player in different ways (detailed below in level description). 
The character’s life span is determined with a life-count system and an HP(health points) bar.  The health bar starts at 30, and certain weapons from AI’s will inflict different amounts of damage (5,10,15).  When the character’s HP bar is depleted, a life is lost and the user restarts the current level.  When all three lives are gone, the user must restart from the beginning level.
  
 
##Scoring and Objectives: 
The main objective is to beat all four levels without dying.  Points are added to the user’s score in three factors: levels completed, time completed, and enemies defeated.  Points from levels are added each time the user completes a level.  Points from time are counted once the user wins the game.  Points from enemies defeated increment every time an enemy dies. 
 
##Level difficulties: 
  

* Easy: Normal enemy generation. 
  

* Medium: Extra enemies each level and a few upgraded enemies. 
  

* Hard: Extra enemies each level and enemies of any type spawn on any level.  
  

* Cheat mode: Player gains invincibility and speed boost.   
  

 
##Grading 
###C-level: 
* Add high score persistence/display, cheat mode, set difficulty level
  
 
* Only 1 map
  

* Player controls: left, right, weapon (no jump/crouch)
  

* Turn-based: Each player action causes movement or attack response of ai(s)
  
* Implemented character Health Point (HP) system

* With varying difficulty, each level gains more opponents, and some of them contain the weapon set of the next level Help screen

* Only base-level enemy type.  No ranged enemies.  Can only score from defeating enemies.

###B-level: 
* Player controls: add jump/crouch
  

* Add Map Level 3: enemies with pistols
  

* Add Animation: AI's move/attack independently of player's movements

* Scoring from timer added
###A-level: 
* Networked for 2 players OR Save/Load and sound

###Bonus: 
* Add support for a controller 