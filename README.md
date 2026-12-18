# MINi-GIF-Player-Raspberry-Pi-Pico-
This is a small GIF player for on-the-go places, or just for your desktop, whether you want to attach it to your backpacks, keychains or just want to put it on the top of your workbench. Just select your favourite GIF and play it on the mini player and play it, easy and cool


Parts that you will gonna need to make this device
1. Raspberry Pi Pico ( I used PICO 2 )
2. 2.8-inch SPI TFT display
3. Jumper wires
4. A laptop
5. Some cardboard

The code and all the wiring are provided here, and the images of the connections are also given to help you better. In case you have any doubts, you can go through the troubleshooting section that will be uploaded shortly and added to this repo.

<img width="1080" height="2340" alt="Screenshot_20261209_222040_Video Player" src="https://github.com/user-attachments/assets/aaadc7f2-7b18-434f-b654-340e40286b4c" />
A mini demo of what the final project is gonna look like. I am displaying a Batman GIF on the display

CODING SETUP ~
**For fewer headaches, I would recommend using the Arduino IDE**
Here are the libraries that we are going to use for the project:
1. TFTe_SPI library
2. Adafruit SPI
3. Adafruit GFX
4. Raspberry Pi Pico library for board configuration


(I) ***Setting up the Environment!***
Download the Arduino IDE from its official website and install it on your computer, install the necessary libraries for the project that are mentioned above and set up the IDE

NOW LET'S GET TO THE MAIN TOPIC: WHERE TO MAKE A GIF COMPATIBLE FOR THE DISPLAY? FOR ME, I USED THE TOOL EZGIF 
LINK I GAVE HERE
1. https://ezgif.com/gif-to-bitmap
Go to this site and drop your GIF there, ahh, and if possible, kindly choose pixel art as they give a sharper look than those normal art GIFs
 SO AFTER YOU DROP YOUR GIF THERE, SELECT THE OPTION THAT IS
<img width="880" height="296" alt="image" src="https://github.com/user-attachments/assets/3e980178-a2a7-4bd7-b4e8-d22af01ffbdd" />
SELECT THE OPTION **Convert** AND CHANGE IT TO ARDUINO BITMAP ( IF NOT SHOWN, THEN LEAVE IT AS IT IS )

EDIT THE DISPLAY RESOLUTION TO *ILI9342 320X240* 
NOW CHANGE THE COLOR MODE SHOWN HERE <img width="422" height="269" alt="image" src="https://github.com/user-attachments/assets/0208bad9-0592-4dc7-baca-c57bfaba079d" />
TO *COLOR 16-bit RGB565*


MAKE SURE YOU CHANGE THE NAME OF THE VARIBALE/ ARRAY NAME SPECIFIED  HERE; CHANGE IT AS YOU LIKE
<img width="397" height="121" alt="image" src="https://github.com/user-attachments/assets/59b152c4-2556-46a2-8123-2c6c50fba71b" />

NOW HERE SELECT THE NUMBER OF FRAMES YOU WANT TO PLAY. HERE I WOULD SUGGEST CHOOSING 10 FRAMES OR FEWER TO DISPLAY. ONCE IT WORKS FULLY, YOU CAN EXPERIMENT WITH LARGER FRAME RATES
<img width="395" height="351" alt="image" src="https://github.com/user-attachments/assets/13cd3924-dce0-40f2-ae78-11a94ea23f74" />


ALL RIGHT, HERE WE GO. THEN CLICK TO CONVERT TO BITMAP AND LET IT PROCESS. ONCE IT'S DONE GENERATING, DOWNLOAD IT FROM THERE AND BAM, YOU'RE DONE


HERE IS THE LINK TO THE 3D MODEL I MADE FOR THIS PROJECT. AT FIRST I THOUGHT THAT THIS WOULD BE THE FINAL DESIGN, BUT I QUIT THAT 
https://cad.onshape.com/documents/188fe415bdafd473179bfc3c/w/ee7cc3ff0a15c4b180f1a52a/e/45aae24551ab89058d8b7754?renderMode=0&uiState=6b2542b158b6f01d39035fd0
