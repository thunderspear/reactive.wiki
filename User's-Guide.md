## System Components
![](https://raw.githubusercontent.com/Torgeir-KK6ADH/reactive/master/docs/wiki_images/Antenna%20off%20Back.JPG?token=ASf7I33KGBkkoo8Ji18gnFQEgGH9-GnXks5XSiHXwA%3D%3D =250x250)



1. TV
2. TV stand
3. Sirit Reader
4. Samsys Antenna
5. Raspberry Pi 2 w/ case
6. Router
7. Wooden Mount
  1. Two wood pieces
    1. 0.5x12x18
    2. 0.5x1.5x27
  2. 13 wood screws
    1. 4: 8 X 7/8" (for antenna wood mount)
    2. 6: #2 Phillips drive (for velcro and clamps)
    3. 3: 10 X 1-1/4 (for reader)
  3. Two clamps
  4. Three spacers
  5. Two velcro fastener patches
8. HDMI cable
9. Power cables for Pi/Reader
10. Ethernet cable for Pi/Reader
11. Cable from reader to antenna

## Dependencies
The system requires the following packages to run:  
* omxplayer
* python
* feh

## Setup
To set up the system, you must ensure that the proper connections are made:
* Connect the antenna to the reader
* Connect the ethernet cables from the reader and Pi to your router
* Connect the Pi HDMI to the TV 
* Connect the power cables for the Pi and reader to a power strip

After all connections have been made, you are now ready to begin system operation!
## Operation
At the moment, tag reads are done by executing `python test.py <reader-IP-address>` in the Raspberry Pi's ssh session. This creates a file called "tag_list.log" in the same directory that contains all of the arriving tag IDs. You can check the file with `cat tag_list.log`. To make the associated media appear on the screen, run `python media.py`.
## Troubleshooting