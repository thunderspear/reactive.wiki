## Introduction
## System Components
## Dependencies
The system requires the following packages to run:  
* omxplayer
* python
* feh

## Setup
## Operation
At the moment, tag reads are done by executing `python test.py <reader-IP-address>` in the Raspberry Pi's ssh session. This creates a file called "tag_list.log" in the same directory that contains all of the arriving tag IDs. You can check the file with `cat tag_list.log`. To make the associated media appear on the screen, run `python media.py`.
## Troubleshooting
## Code
### rapid.py
