## Welcome to Racing to the end of the universe's user manual!
Racing to the end of the universe is a touch screen game developed by Pedro Oste for Dr Goldrick, owner of the restaurant 'End of the universe'. This game consists of a player racing down the road where he will have to avoid oncoming obstacles, ie cars, getting harder as the player progresses. A score is kept and updates as each car is passed, adding this score to the leader board when the player finally crashes.

### Installations notes:
Before installing _Racing to the end of the universe_ you first need to install a Python Interpreter and the Pygame module. These can be found at the following links:

https://www.python.org/downloads/
https://www.pygame.org/wiki/GettingStarted

Upon downloading the files, you will receive a zipped folder. You will need to unzip the folder in order to access the contents within the folder.
This can be done with different software such as 7zip or winRar, however windows 10 has an inbuilt function in which you can unzip a zipped file. This is done by first right clicking on the file, clicking extract all (1) and choosing your destination (2) before clicking extract (3).
![example image of unzipping for (1)](https://user-images.githubusercontent.com/36180116/59562900-f0fa0000-9075-11e9-9cdd-2d0d40605aab.png)
![example image of unzipping for (2) (3)](https://user-images.githubusercontent.com/36180116/59562925-9a40f600-9076-11e9-9e2b-1693650473c2.png)
The game can then be run by opening the _Racing to the end of the universe_ shortcut. This shortcut can be moved from the folder into your desired location.
### Minimum and recommended requirements:
Racing to the end of the universe is programmed within the python language. Through python we have accessed the pygame module.
Minimum requirements consist of having a python 3 interpreter and pygame installed (description within installation notes), this would be installed on a windows 7 ( or equivalent) operating system). 

**Minimum requirements for windows 7:**
- 1 Ghz or faster 32-bit (x86) or 64-bit (x64) processor
- 1 GB RAM (32-bit) or 2 GB RAM (64-bit)
- 16 GB available hard disk space (32-bit) or 20 GB (64-bit)
- DirectX 9 graphics device with WDDM 1.0 or higher driver
- 800x600 touchscreen display with a 60hz refresh rate

However my recommended requirements are specifications that i have programmed the game to run on, knowing that it works. Realistically, this game will not need these requirements to run the game.

**Recommended requirements:**
- Windows 10 OS
- 4th gen core I5 (4690) or equivalent with integrated graphics
- 4 GB RAM
- 20 GB of available hard disk space
- 800x600 touchscreen display with a 60hz refresh rate
- On-board sound card

### Getting started:
Upon launching the game you will be met with the main menu screen (1), here you will find 3 buttons that lead to different pages.
- The _play_ button leads you to the game play screen, where you will be able to play the game.
- The _instructions_ button leads you to the instructions menu (2), where you will be able to view a brief overview on how to play the game.
- The _highscore_ buttons leads you to the highscore menu where you will be able to view the top 5 daily and overall highscores.

Within the game play (3) you will see two arrow buttons which you can use to control your car, as well as a pause button to pause the game. Within the pause menu (4) you will see two buttons; menu takes you back to the main menu, restarting you game. The play button un-pauses the game. Un-pausing the game results in a 3 second countdown.
Within the highscore menu (5) you will find a list of top highscores, this can be altered between daily and overall by clicking the button in the bottom right corner. 

Once you have crashed, the game will end and you will be met with the option to save your highscore (6). This can be done by typing your name to save which will be displayed in the empty box. Inappropriate names will not be saved and the name will be cleared. Click the save button to save your score. To view your highscores navigate to the highscore menu.

To exit the game, click the red cross in the top right corner of the window.

(1)
![main menu](https://user-images.githubusercontent.com/36180116/59737496-3f3f1700-92a1-11e9-8800-996c7111b047.png)
(2)
![instruction](https://user-images.githubusercontent.com/36180116/59737705-f9368300-92a1-11e9-84d8-34298daa34fc.png)
(3)
![play screen](https://user-images.githubusercontent.com/36180116/59737719-081d3580-92a2-11e9-804a-bceb0956051c.png)
(4)
![pause menu](https://user-images.githubusercontent.com/36180116/59737777-40bd0f00-92a2-11e9-8846-4e310eefa4d7.png)
(5)
![highscore screen](https://user-images.githubusercontent.com/36180116/59737803-516d8500-92a2-11e9-96f4-47e37ec740fd.png)
(6)
![crashscreen](https://user-images.githubusercontent.com/36180116/59737813-5af6ed00-92a2-11e9-80c9-06816ff73fe9.png)

### How to play:
The aim of Racing to the end of the universe is to avoid all cars coming towards your own. you are located at the bottom of the screen while cars will come against you starting from the top of the screen. As each car passes you will receive a point, the difficulty increases of passing cars once your score builds. Crashing into an oncoming car or the edges of the road will result in the game being over, where you can then save your score.
Your car is controlled by the two arrow buttons located at the bottom of the screen, use these to weave in and out between the cars.
### Highscores:
The highscore system is based of two txt files located within the media folder. If these files are missing then new files will be created when saving or reading the highscores. Both files are structured in the following order; name,score,date with tabs separating each piece of information. A new line indicates a new score that is saved

To manually update the games scores, open the .txt file and update the information in the stated order, makes sure to create a new line once you have finished.
### Support:
While errors are uncommon, most can be solved by reinstalling the game. Here is a list of the most common errors when playing the game.
- Error loading highscores/ highscore menu displaying information that is not relevant (extra information): 

This error usually occurs when there is there is corrupted data within the files; _Todays highscores.txt_ or _Highscores.txt_. This could be as simple as an obscure character used when saving a highscore. To solve this error, delete the _.txt_ files and new ones will be created when the game is next launched. Please note that this will result in you loosing all of your highscores.

- Game failure to launch, _"error: 'name' could not be found"_ displayed within the python shell: 

This error code has been implemented into the software to quickly find simple solutions. This error occurs when the programme can not find the graphics used to run the game, this can be easily fixed by reinstalling the game

- Game failure to launch, _"sfx could not be found"_ displayed within the python shell: 

This error code has been implemented into the software to quickly find simple solutions. This error occurs when the programme can not find the sound files used to play music within the game, this can be easily fixed by reinstalling the game

### Attachments:
Racing to the end of the universe will contain multiple graphics and sounds throughout the game. These attachments can be found within the media folder. The following list contains all the extra attachments:
- Background Highscore.png: Background graphic for the highscore menu.
- Background Main.png: Background graphic for the main menu, this also includes the title at the top of the screen so that we don’t have to display text within the code.
- Background Road.png: Background graphic for the road, this is moved down the screen in a loop creating the illusion of an endless road.
- Background Highscore.png: Background graphic for the highscore menu.
- Background Instructions.png: Background graphic for the instruction menu, does not include title.
- Background crash.png: Background graphic used for the pause and crash screen (just a rounded rectangle)
- Highscores.txt: Text document containing the overall highscores of players. Data is separated by tabs and is in the following order; name, score, date. If this document is missing a new one will be created when the score is saved.
- Name check.txt: Contains all inappropriate names that are checked against when saving within the game. The names are listed as lower case and are separated by tabs.
- Todays Highscores.txt: Text document containing the daily highscores of players. Data is separated by tabs and is in the following order; name, score, date. If this document is missing a new one will be created when the score is saved.
- Enemy 0 – 6.png: Graphics for the enemy car, all varying in size (size is not set in code), cars are different colours in order to determine between them.
- Left.png: Graphic for the left arrow button in game.
- Left highlight.png: Graphic for the left button when mouse is hovering over it within the game.
- Right.png: Graphic for the right arrow button in game.
- Right highlight.png: Graphic for the right button when mouse is hovering over it within the game.
- Red car.png: Graphic for the main player car within the game; this graphic is displayed when the car is travelling straight.
- Red car left.png: Graphic for the main player car within the game; this graphic is displayed when the car is travelling left.
- Red car right.png: Graphic for the main player car within the game; this graphic is displayed when the car is travelling right.
- blue button/highlight.png : Blue button graphic to use, including the highlighted version
- green button/highlight.png: Green button graphic to use, including the highlighted version
- red button/highlight.png: Red button graphic to use, including the highlighted version
- stone button/highlight.png: Stone button graphic to use, including the highlighted version
- crash sfx.wav: Sfx sound to play when the main player car has crashed
- background sfx.wav: Sfx sound to play while you are playing the game


### Python modules (files):

There are three modues that have different purposes within the entire code. Each module contains a variety of functions and classes that are defined within the code. Here is a brief description of each muddle and a list of functions/classes:

**racingToTheEndOfTheUniverse.py:**

This is the main module that controls all of the processes. Here you will mainly find the code that controls which screen to display as well as the main game loop that then references to other classes as well as initial start-up procedures such as loading images.
- Game (class) 

**Mods.py:**

Within this module you will find majority of the classes/ functions that are referred to from the main module. Global variables are not passed from the main module, so they need to be passed when creating an object within a class.
- Button (class)
- arrowButton (class)
- player (class)
- rTxt (function)
- Ecar (class)
- checkScore (function)

**Highscores.py:**

Within this module you will find the class that is referred to when dealing with high scores. This includes methods such as rendering, sorting and appending high scores.
- highscore (class)

