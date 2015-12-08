#Threat Model for Hayabusa

Hayabusa is a 2D side-scroller game, created on Unreal Engine. Hayabusa will be embedded in an HTML webpage and will be available to anyone who has access to a computer. The game is based on a ninja fighting off other enemies to reach the final enemy boss in order to defeat him and win the game. There are multiple levels and enemy types, as well as multiple functionalities for the main character, controlled through the keyboard keys.


###Assests
1. User Data
* Username for gameplay
2. Scores
* High score for user
* High score leaderboard

###Role(s)
* **User**: Someone who has visited the Hayabusa webpage and downloaded the packaged game content to their computer.
    * Can only play the game, not modify any contents because of Unreal's packaging type.
    * Users will only be allowed to play the game and not be able to hack into database per Unreal's security.

###Possible Threats
**1. Hacking Database**
* User can hack database and make themselves best player in the database
* User can change their high scores

**2. User created cheats**
* User can create cheats such as unlimited weapons
* User can change life and make unlimited life

**3. HTML Embedding**
* Browser compatibility
* Unreal bug for packaging game
* Packaging game errors
* Downloadable executable game may not be compatible depending on PC specs

**4. Unreal Leaderboard/Database**
* Using Unreal's Leaderboard to store and pull data, essentially moving the security threats to be handled by Unreal Engine.

**5. Game Hackers**
* The contents/packages of the game will be unlikely to be attacked or attempted to be hacked, instead there can be attackers trying to access scores to tamper with.
