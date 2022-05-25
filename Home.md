# Introduction
This app will a create a simple 2D game similar to PacMan where the player moves a character around the screen eating, picking up or shooting some item, whilst other actors (objects that also move around) hinder or get in the way of the player's character completing their mission.    

The app must be developed using Visual Studio, C# and [MonoGame](https://www.monogame.net/) for any suitable platform such as Mobile Phone, Tablet, Games Console or Desktop using IOS, Android, Windows, Linux, PS4, XBox.  If you are working on a Mac with IOS please watch the first 7 minutes of [Getting Started with MonoGame using Visual Studio for Mac](https://www.youtube.com/watch?v=Hxo9A0-qcVo&ab_channel=TheDarksideofMonoGame)

[Please watch the following YouTube Video Series over the Easter Break](https://github.com/BNU-CO453/ConsoleApps15/wiki/Introduction-to-MonoGame)     

Come back from Easter with a selected game outline.   You can start the game from scratch with a new MonogGame project (see the videos for week 9) or take a copy of this 

[ App05 MonoGame Template created by Derek and Andrei by clicking on the **Use this Template** Button](https://github.com/BNU-CO453/App05MonoGame) 
or    
[ App05 MonoGame Template for Mac IOS](https://github.com/BNU-CO453/MacApp05Game)      
[Blank MonoGame using OpenGL for Mac and Windows](https://github.com/BNU-CO453/MonoGameOpenGL.git)
   
![MonoGame](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App05%20MonoGame.jpg)
# General Game Requirements
*The student must remove these general features and replace them with a specific game summary and list of proposed specific game features to gain the marks.  The deadline is Week 11*

The game must contain the following basic general features
## Basic Features
1. The player can move a character around the screen to get keys.
2. Other moving characters will try to stop the player getting keys.
3. As the player proceeds their score can be increased by getting keys.
4. As the player proceeds their energy will be decreased by walking into an enemy or getting shot by an enemy.
5. There should be graphical setting or background for the game.

## Advanced Features
6. The game contains fixed objects such as walls, trees, rocks.
7. The game should contain collision detection between the player object and other objects
8. Some of the moving characters are animated.
9. The game contains projectiles
10. The game can spawn enemies

## Outstanding Features
11. The game contains sound effects
12. The game contains music

# Game Use Case Diagram (20 Marks)
*This must include all the proposed features, your tutor must mark it in week 11 before coding starts*

![Use case diagram](https://github.com/robinscragg/App05/blob/master/Screenshots/Use%20case%20diagram.png)

# Use Case Descriptions (20 Marks)
*This must be created before coding starts and you tutor should mark it before you start coding in week 11*

![Move player use case](https://github.com/robinscragg/App05/blob/master/Screenshots/move%20player%20use%20case.png)
![Pick up key use case](https://github.com/robinscragg/App05/blob/master/Screenshots/pick%20up%20key%20use%20case.png)
![Player collides with enemy use case](https://github.com/robinscragg/App05/blob/master/Screenshots/player%20collides%20with%20enemy%20use%20case.png)
![Player collides with rock use case](https://github.com/robinscragg/App05/blob/master/Screenshots/player%20collides%20with%20rock%20use%20case.png)
![Shoot enemy use case](https://github.com/robinscragg/App05/blob/master/Screenshots/shoot%20enemy%20use%20case.png)
![Walk through door use case](https://github.com/robinscragg/App05/blob/master/Screenshots/walk%20through%20door%20use%20case.png)

# Game Class Diagram (10 marks)

![Part 1](https://github.com/robinscragg/App05/blob/master/Screenshots/controller%20class%20diagram%201.png)
![Part 2](https://github.com/robinscragg/App05/blob/master/Screenshots/controller%20class%20diagram%202.png)

# Game Class Diagram (10 marks)

![Part 1](https://github.com/robinscragg/App05/blob/master/Screenshots/class%20digram%20sprites%201.png)
![Part 2](https://github.com/robinscragg/App05/blob/master/Screenshots/class%20diagram%20sprites%202.png)

# Game Testing
## Example Finished Game
![Andrei's 3rd Game](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App05Template.JPG)
## Screen Shots (16 Marks)
*At least 4 screen shots Game start, middle and ending (win and lose)*

![Start](https://github.com/robinscragg/App05/blob/master/Screenshots/start.png)
![Middle](https://github.com/robinscragg/App05/blob/master/Screenshots/playing.png)
![Win](https://github.com/robinscragg/App05/blob/master/Screenshots/win.png)
![Loose](https://github.com/robinscragg/App05/blob/master/Screenshots/loose.png)
## Game Walkthrough (46 Marks awarded in Testing)
*A live demonstration or video of winning the game*
*An live demonstration or video example of loosing the game*
# Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. A table showing quickest winning times at the end 
2. A maze to walk through to find the key / keys in each room
3. Weapons and shields to equip to the player
4. Multiple enemies in each room
5. Player can't leave room until all enemies are dead
