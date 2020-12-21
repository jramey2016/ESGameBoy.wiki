# Description
  For this project, I had chosen to create a rendition of a classic Gameboy that was preloaded with two games that I coded. The games can be played using four push buttons. Each one of these buttons would control the spatial movement of a character/sprite on the LCD screen. The premise of the games was quite simple, avoid collisions by navigating the character. If the character does collide with an object a, “Game Over” screen would display, and the user would have to start their progress over. The user could also, complete the games and be rewarded with a simple game winning screen. The project was implemented in Atmel Studio 7.0 studio using the Embedded C language. 


### Prototype

![](https://i.imgur.com/j98lxpn.png)

This initial implementation only had one game loaded on it and was quite simple given how small the LCD was. The user in this stage of development was able to control the character using the four pushbuttons, control the LCD brightness, and navigate the menu. 

### Second Implementation

![](https://i.imgur.com/CO1vXaC.png)

After soldering some of the components was all said in done, I wanted to make the design more compact and simple. I used two smaller breadboards, female to male jumpers on the LCD pins, and attached the potentiometer pot to the LCD. I have changed out the buttons to be something more colorful and fun. At this time there was still one game that was loaded onto the device and followed the same premise as stated previously. 

### Final Implementation
![](https://i.imgur.com/Zaz7LrF.png)

The final implementation was more resembling of a handheld device. In this design, I had changed up the buttons to make more sense than a row of buttons. The button at the top was up movement, the bottom was down, and left/right followed, respectively. To get this more traditional composition I had to solder the resistors and capacitors to the buttons along with a few jumpers to complete the connections. The potentiometer is attached to a cutout on the side of the box so the player can control the brightness at any time. At this time, the two games were completed, and the menu screen showed the user how to access each game. 

### [To learn more about the games and software click here](https://github.com/jramey2016/ESGameBoy/wiki/Game-Software-Overview)