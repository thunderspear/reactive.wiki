## Introduction
Our idea is RFID controlled monitor display. Tags will identify people, and cause different displays for each. This idea will combine advertisements with databasing. Some possible uses for this system could be in museums, sports complexes, casinos, or malls. Based on a persons knowledge level, preferences, or shopping history, the display can cater its content to the customer in front of them.
## System Components
![](/Users/brucietheelf/Downloads/documents-export-2016-05-21/Back view.JPG)
* TV
* TV stand
* Sirit Reader
* Samsys Antenna
* Raspberry Pi 2 w/ case
* Router
* Wooden Mount
   * Two wood pieces
      * 0.5x12x18
      * 0.5x1.5x27
   * 13 wood screws
      * 4: 8 X 7/8" (for antenna wood mount)
      * 6: #2 Phillips drive (for velcro and clamps)
      * 3: 10 X 1-1/4 (for reader)
   * Two clamps
   * Three spacers
   * Two velcro fastener patches
* HDMI cable
* Power cables for Pi/Reader
* Ethernet cable for Pi/Reader
* Cable from reader to antenna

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
## Code
### rapid.py