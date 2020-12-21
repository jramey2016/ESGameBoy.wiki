### Software Overview

The software begins by initializing the screen and displaying the menu. This initialization and functions used to control the LCD are from an open-sourced library that I will link in the attributions below. This library helped a lot with the efficiency of the project and made the source code more readable and polished. The menu is continuously displayed due to the initialization and while loop in the main function. Once the player follows the prompt, they can choose which game they would like to play. Once the button is pressed the software will make a call to what game was chosen. The games from there are within their own loops that wait on player action. Once the player fails the objective, they are met with a game-ending screen and brought back to the menu. 

### Game 1: Spider Crawl
![](https://i.imgur.com/GwkB7CY.png)

Shown in the images above is the first game that is programmed into the device. The character in this game is shown as a ‘#’ or as I call it, a spider. The lines move towards you and your end goal is to move to the other end of the screen without hitting the walls that scroll from right to left. The user can control the sprite with the 4 buttons. Movement includes up, down, left, and right. If you do make it to the other end of the screen you will level up. There are 5 levels programmed into this game, each level changes the layout. If you complete all 5 levels, you are met with a game-winning screen.

### Game 2: Hurdles 

![](https://i.imgur.com/F38Gxm2.png)

Shown in the images above is the second game that is programmed into the device. The character is the human running towards the hurdles marked as “/”. The idea behind this game is timing. For every 10 hurdles, you jump over your score will display. Once you have completed 50 consecutive jumps you get a game-winning screen. If you do trip over a hurdle you will return to the main menu. 
