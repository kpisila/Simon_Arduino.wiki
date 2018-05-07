# Welcome to the Simon_Arduino wiki!
## The following pages are a step by step guide to build and understand a musical version of the classic game Simon, recreated with an Arduino Basic Starter Kit. 

### The Game
The game Simon is very basic, with just four lights and four corresponding buttons. The program blinks a light, and the player is required to press the corresponding button. The program then adds a second light to the sequence and the player must press the corresponding buttons in the same sequence. Each time the player gets the sequence correct, the length of the sequence increases but if the player makes a mistake the game ends. 

### The Bells and Whistles
This version of the game also includes a set of seven lights that display the player's high score in a binary representation where off represents 0 and on represents 1. Until the game is powered down, the high score is continuously displayed and as the player achieves higher and higher scores, the display is updated to show the new high score. 

A piezo buzzer is used to create musical sound effects throughout the game. This version of the game includes the option for the player to select from four different game play speeds by pressing one of the four buttons at the beginning of the game. For the slowest speed, the game plays part of Rick Astley's _"Never Gonna Give You Up"_ to indicate the players selection. The next faster speed plays the theme from the _Indian Jones_ films, then next plays the theme from the _Pirates of the Caribbean_ films and the fastest plays the theme from the _Mission Impossible_ films. When the player loses, the game plays The Imperial March from the Starwars films and if the player has achieved a high score, it plays the intro to Mozart's _"Eine Kleine Nachtmusik"_. 



