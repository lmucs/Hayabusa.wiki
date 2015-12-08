#September 1, 2015
+ Class went over the syllabus and tradition of senior projects
+ Review of past projects, such as K'Tah, Manic Monkey Madness and Chuzr
+ Started Brainstorming on project ideas:
    + Smartphone-based Meetup App
    + Fighting game that actually *teaches you how to do special moves!*
    + 2-Dimensional Side-Scroller game
    + A game for the Occulus Rift
    + A sports calendar for all your favorite teams and sports
+ Assigned Reading: *Frequently Forgotten Fundamental Facts About Software Engineering*
    + Suggested: Read the Meeting Notes from the K'Tah Wiki

#September 3, 2015
+ Dr. Toal asks for teams and names
+ A few programmers were left without teams
    + The Goldwatch Gang is formed.
+ The newly assembled team, young and fresh, throws around ideas.
    + Misa: A game set in space where the player is in a rocket or a ship, shoot aliens, collect gas tanks, and dodge meteors.
    + Maurice: A fighting game that actually *teaches you how to do special moves!*
    + Jordan: SPORTS! A game loosely inspired by *NBA Jam*
    + Adrian and Anthony: A *Paper Mario*-like game, something that is platform and side-scrolling.
+ Team cannot agree on an idea, Jordan suggests a new game.
    + A 2-D side scrolling video game with a coin-grabbing ninja, much like *Sonic The Hedgehog*. The ninja must collect a certain amount of coins and fight off various enemies and bosses. At the end of each level, he must have a certain amount of coins. The more coins above the level minimum, the higher the score. If the ninja is attacked, he loses coins, but has the ability to retrieve those coins for a certain amount of time. As the player progresses, levels get longer and harder.
+ Team still at a standstill on ideas, Dr. Toal asks to have an idea by next class, and to communicate on Slack.

#September 8, 2015
+ Nobody comes up with a new game idea. In the interest of time and moving forward, 3/5 of team decides upon Jordan's 2-D Side scrolling Ninja game. Maurice was late, and Adrian called in sick.
    + Jordan comes up with a quick name: Hayabusa. Team decides it will be a working title.
+ Team sets up initial game plan and tasks for getting started.
    + Jordan sets up HTML, CSS and JS for Hayabusa.
    + Misa looks into background work.
    + Anthony will work on sketches for characters.
    + Maurice looks into unreal engine.
    + In absentia, Adrian will help Jordan with his work.
+ Basic HTML and Canvas is set up.

#September 10, 2015
+ Agile Presentation in class. No code or project work started or completed.
+ Jordan suggests the team meet up Monday night to get an actual game started to get the ball rolling.

#September 14, 2015
+ The team meets up and irons out a solid video game idea.
    + Review of agreed-upon ideas:
        + 2-D Side Scroller game
        + Game to be built with the Unreal Engine
    + Storyline is st up and created
    + Mechanics and features get discussed
        + Jumping, crouching, moving *a must*
        + Character will have a health bar and a set amount of lives. (Consensus is 3 lives)
        + Various enemies will be present in each level.
        + 5 levels
            + Each level gets longer and harder.
            + A boss is at the end of each level, with a special weapon that be used in the following level.
        + Database will be used for keeping track of high scores.
+ Misa and Maurice set up Rally for the team.
+ Adrian works on a background.
+ Jordan works on the jQuery interactivity of the webpage, falls victim to sleep.
+ Anthony was absent, but worked on character designs.

#September 16, 2015
+ Team pushes to try and have one rough level completed
    + Maurice shoes Misa how to use unreal and they work on a level
    + Anthony starts on initial sprites for the main character
    + Jordan fixes up interactivity for the web page, draws out more mechanics for the game.
    + Adrian is absent but works on the background and some designs for the game.

#September 24, 2015
+ Hayabusa is close to having its first release. Team is unsure of exact date.
+ Team motions to put enemies on the level; power-ups are a possibility.
+ Double jump was achieved.

#September 29, 2015
+ Adrian discusses backgrounds and shows us some work he did on them.
+ Team prepares for "Stand-Up"; it never happens.
+ Team moves ahead on implementing enemies on the level.
    + Test sprite launched on stage one.
        + Jordan: _Hayabusa has smooth movement!_
        + _Jordan and Adrian agree to get Thai Food at 3:30_
+ Toal has a crash networking course.
    + Maurice decides to code and work on project for a good portion of the course, comes in later.

#October 1, 2015
+ All team members present.
+ Misa and Maurice put in work last night.
    + Team completes heart reduction function in class, HUD Health is updated as well.
        + Jordan starts to learn unreal.
+ Toal comes to talk to Goldwatch Gang on progress of the project.
    + Discusses goals of game with the group. Breaks down goals as User Stories for Rally.
        + Art
            + Backgrounds
            + Characters
        + Controller
            + Character Control via input devices
            + Scoring and Health management
            + Enemy AI/ Killing enemies
        + Database
            + SQLite
        + Networking
            + Save high score to database
            + Read/display high scores
+ Maurice builds collision and health reduction!!! Team advances just a bit more.
+ Team starts to use Rally again.

#October 4, 2015
+ Maurice and Jordan meet in the lab in the evening and produce a main menu and a game over screen.
    + _A Main Menu!!_

#October 8, 2015
+ Team attends machine learning presentation, no actual progress was able to be made.

#October 15, 2015
+ Pause menu still being worked on, in progress of being moved from click command to button command to keep in continuity with the gameplay.

#October 16, 2015
+ Anthony builds the branching tutorial for the team to follow and use for easier and cleaner workflow.

#October 19, 2015
+ Adrian, Maurice, and Jordan work in the evening and work on the HTML5 embedding. Game crashes when it is embedded. Team looks for fix into the late night. Double punch for the enemy (and new enemy) is added in the game!
+ Stage gets extended slightly for testing purposes. Stage will still need to be extended considerably.
    + Jordan falls deep asleep because he was very tired.

#October 20, 2015
+ The team gives their first standup to update the class on their progress of the game and where they stand currently.
+ Standup Highlights:
    + The team has successfully built:
        + Working Main Menu, Pause Menu still in development.
        + Working playable character with all basic movement and combat controls.
        + Working health and shuriken HUD, with Game Over response when all life is loss.
        + Successful enemy life reduction and death after player attacks enemy.
        + Boss sprite built, will be released into the game in future release.
        + Successful Branching tutorial and demonstration for faster and more efficient releases.
    + The team is working on:
        + Health and weapon pickups. Weapon pickups will be requiring extra sprites
        + HTML5 release of the game. The game crashes on webpage; development and research is still in progress of fixing the embedding and loading the contents of game from server.
        + Original soundtrack is still in progress; tracks still need looping and mastering for the game.

#October 22, 2015
##Threat Model Discussion
* Memory space
    * Turn on randomizing memory space in Unreal Engine to prevent users from creating cheats
* Database
    * Make sure the database is encrypted at rest and during game
    * Research and map out how the game interacts with the database
    * Look into SQL to see how they protect data
* Source code protection
    * Look into how Unreal packages the source code to make sure that someone cannot take the source code from the webpage and edit it

#November 3, 2015
+ Everyone is present
    + Team reviews the work that they have done so far.
    + Team decides to use MySQL with Unreal Engine for Databases
    + Team works on scoring, testing and implementing visual score on HUD
        + Test using T button for seeing score.
+ Team encounters packaging error
    + Porting to HTML not possible anymore in light of packaging error, however standalone export is possible. (Anthony exported on his Mac)
+ Threat Model still needs to be looked in to.
    + Unreal's Security is the start.

#November 12, 2015
+ Scoring system still needs work.
    + Output is still "Hello", and score still also displays 0, although code seems to be correct to increment score.
+ All teams members present.
+ Team makes another assessment of the progress.
    + Team needs to fix score, make more levels and enemy AI.
    + After the team fixes the score and does the enemy AI, the levels are essentially copy and paste.
    + Team is home free afterwards.
+ SCORE IS WORKING!!!!
    + Maurice looked at a piece of code, saw that one line of code was unnecessary and got in the way of the increment ability of the score.
    + Team adds it to the player attacks.
+ Team re-arranges the HUD, makes it a bit neater and also makes room for the score.

#November 17, 2015
+ All members present
+ Team needs to put the logo on the README.
+ Misa built a tutorial stage the night prior.
+ Branches are not merging from group members individual assignments, fixes are imminent.
+ Database needs to be built and run.
+ Toal reminds us to start working on our presentation.
    + Immediate work on it is optimal.

#December 3, 2015
+ Jordan, Misa, and Adrian are present.
    + Anthony is in the hospital, Maurice is just absent.
+ Jordan **finally** uploads the tracks on to GitHub.
+ More levels are worked on and expanded upon.
+ Syncing and merging issues arise, team is looking to get it fixed.

#December 7, 2015
+ Pause Menu is fixed, and Game Over screen is worked on.
+ Test levels and music is added on to the stages.
+ Walls and moving platforms are built.
+ Level Backgrounds and stages are edited and fixed.
+ Test Level compile error fixed and deleted.