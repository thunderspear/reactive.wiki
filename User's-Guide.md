## System Components
Below are seen several images of the system. The parts are labeled to note which is which. Each number corresponds to the number in the list below.

<p align="center"><img src="https://raw.githubusercontent.com/Torgeir-KK6ADH/reactive/master/docs/wiki_images/Antenna%20off%20Back.JPG?token=ASf7I33KGBkkoo8Ji18gnFQEgGH9-GnXks5XSiHXwA%3D%3D" data-canonical-src="https://raw.githubusercontent.com/Torgeir-KK6ADH/reactive/master/docs/wiki_images/Antenna%20off%20Back.JPG?token=ASf7I33KGBkkoo8Ji18gnFQEgGH9-GnXks5XSiHXwA%3D%3D" width="378" height="504"/></p>

The antenna is attached to the mount by Velcro.

<p align="center"><img src="https://raw.githubusercontent.com/Torgeir-KK6ADH/reactive/master/docs/wiki_images/Back%20view.JPG?token=ASf7I92hBfCpDN6S_yQy6QDwbtxiXNyPks5XSitxwA%3D%3D" data-canonical-src="https://raw.githubusercontent.com/Torgeir-KK6ADH/reactive/master/docs/wiki_images/Back%20view.JPG?token=ASf7I92hBfCpDN6S_yQy6QDwbtxiXNyPks5XSitxwA%3D%3D" width="318" height="773"/></p>

The back of the mount uses the clamps to hold the cables steady for better cable management. This makes it easier to have tight, clean looking wires. The clamps are also used to mount the system to the TV stand

<p align="center"><img src="https://raw.githubusercontent.com/Torgeir-KK6ADH/reactive/master/docs/wiki_images/front.JPG?token=ASf7I5RR_ijeH81ma-U3DZy6zIQzO8iNks5XSjDnwA%3D%3D" data-canonical-src="https://raw.githubusercontent.com/Torgeir-KK6ADH/reactive/master/docs/wiki_images/front.JPG?token=ASf7I5RR_ijeH81ma-U3DZy6zIQzO8iNks5XSjDnwA%3D%3D" width="328" height="718" /></p>

The front of the mount

<p align="center"><img src="https://raw.githubusercontent.com/Torgeir-KK6ADH/reactive/master/docs/wiki_images/Pi%20off.JPG?token=ASf7I0SEQAFpaliEgbMd5QWl9ZcQcT1Gks5XSjFYwA%3D%3D" data-canonical-src="https://raw.githubusercontent.com/Torgeir-KK6ADH/reactive/master/docs/wiki_images/Pi%20off.JPG?token=ASf7I0SEQAFpaliEgbMd5QWl9ZcQcT1Gks5XSjFYwA%3D%3D" width="378" height="504" /></p>

The antenna is also attached to the mount by Velcro.

1. TV
2. TV stand
3. Sirit 510 UHF Reader
4. Samsys Antenna
5. Raspberry Pi 2 w/ case
6. Network Switch
7. Wooden Mount
  1. Two wood pieces
    1. 0.5x12x18
    2. 0.5x1.5x27
  2. 13 wood screws
    1. 4: 8 X 7/8" (for antenna wood mount)
    2. 6: #2 Phillips drive (for Velcro and clamps)
    3. 3: 10 X 1-1/4 (for reader)
  3. Two clamps
  4. Three spacers
  5. Two Velcro fastener patches
8. HDMI cable
9. Power cables for Pi/Reader
10. Ethernet cable for Pi/Reader
11. Coaxial N-female to TNC-male cable from reader to antenna

## Dependencies
The system requires the following packages to run (available on Raspian Wheezy):  
* omxplayer
* python (using 2.7 for compatibility with the reader)
* feh

## Setup
To set up the system, you must ensure that the proper connections are made:
1. Connect the antenna to the reader with the coax cable.
2. Connect the Raspberry Pi and the Sirit reader to the router with Ethernet cables
3. Connect the Pi to the TV with an HDMI cable
4. Connect the power cables for the Pi and reader to a power strip

##Raspberry Pi Configuration
1. Prepare the image file by following the instructions [here](https://www.raspberrypi.org/documentation/installation/installing-images/).  
2. Plug SD card with image file into the pi and then turn the pi on (plug in power cable)  
3. In the system configuration menu choose to expand the filesystem  
4. Reboot pi  
5. SSH into the pi (We used PuTTY)  
6. Update and upgrade the Raspberry Pi using `sudo apt-get update` then `sudo apt-get upgrade`  
7. Install OMXplayer and feh with `sudo apt-get install omxplayer feh`  

Note: An SCP client (such as WinSCP or the scp command line tool) can be used to transfer files to the pi over SSH.

## Operation
To start the system, execute `python reactive.py <reader-IP-address>` in the Raspberry Pi's ssh session. This creates a file called "tag_list.log" in the launch directory that contains all of the arriving tag IDs. This file is then parsed and then the media is displayed over the Raspberry Pi video connection in close to real-time. 
## Troubleshooting
If the Raspberry Pi does not display anything other than a black screen on HDMI, try rebooting. This usually occurs when the HDMI is plugged in after boot. The Pi defaults to the composite output. To fix this open `/boot/config.txt` in a text editor and uncomment `hdmi_force_hotplug=1`.  

Feh may have trouble controlling the X server from ssh sessions. Run `export DISPLAY=:0` or place that line in your `.bashrc` so it runs on login.
## Code
DISCLAIMER: The code below is a required class deliverable, it should not be used! Please use the code in the repository.

This version of the code uses video files of static images for basic ads since the system was designed to run videos initially. Rich, animated video ads can be displayed as well.
### rapid.py

    import socket
    import thread

    DEFAULT_TIMEOUT = 10
    COMMAND_PORT = 50007
    EVENT_PORT = 50008

    class ReaderError(Exception):
        """Raised when the reader sends back a status other than 'OK'. 
        """
        
        def __init__(self, value):
            self.value = value
        def __str__(self):
            return repr(self.value)

    class ConnectionError(Exception):
        """Raised when an error occurs in the connectivity with the reader. 
        """
        
        def __init__(self, value):
            self.value = value
        def __str__(self):
            return repr(self.value)

    class Command:
        """Handles connecting to, sending commands to, and parsing 
        the results received from the reader"""
        
        isLive = False
        
        def __init__(self, ipAddress='localhost', timeout=DEFAULT_TIMEOUT):
            """Constructor
            
            Parameters:
                ipAddress - IP Address of the reader
                timeout - Timeout on blocking socket operations
            Exceptions:
                ConnectionError - Errors encountered while setting
                up the Command object
            """
            try:
                self.eventChannels = []
                self.ipAddress = ipAddress
                self.clientSocket = socket.socket()
                self.clientSocket.settimeout(timeout)
            except Exception, e:
                raise ConnectionError, e

        def open(self):
            """Opens the connection to the reader.
            
            Exceptions:
                ConnectionError - Connectivity issue encountered
                while opening the socket
            """
            if not self.isLive:
                try:
                    self.clientSocket.connect((self.ipAddress, COMMAND_PORT))
                    self.isLive = True;
                except Exception, e:
                    raise ConnectionError, e

        def close(self):            
            """Closes the connection to the reader.
            
            Exceptions:
                ConnectionError - Connectivity issue encountered
                while closing the socket
            """
            try:
                while len(self.eventChannels) > 0:
                    x = self.eventChannels.pop(0)
                    x.close()
            except Exception, e:
                raise ConnectionError, e
            if self.isLive:
                try:
                    self.clientSocket.close()
                    self.isLive = False
                except Exception, e:
                    raise ConnectionError, e
        
        def send(self, command):
            """Send raw C2 commands to the reader.
            
            Parameters:
                command - Complete C2 command to be sent to the reader
            Returns:
                The full non-parsed response from the reader
            Exceptions:
                ConnectionError - Connectivity issue encountered
                while communicating with the reader
            """
            try:        
                self.clientSocket.send(command + "\r\n")
                data = ""
                while 1:
                    data = data + self.clientSocket.recv(4096)   
                    if (data.find("\r\n\r\n")==-1):
                        continue
                    else:
                        break
                return data.strip()
            except Exception, e:
                raise ConnectionError, e
        
        def get(self, config):
            """Returns value of the configuration variable.
            
            Parameters:
                config - C2 variable to get the value for
            Returns:
                The value for the C2 variable
            Exceptions:
                ReaderError - The reader has returned an error
                ConnectionError - Connectivity issue encountered
                while communicating with the reader
            """
            data = self.send(config)
            if data[:2] == 'ok':
                return data[2:].strip()
            else:
                raise ReaderError, data
                
        def set(self, config, value):
            """Sets the value of configuration variable.
            
            Parameters:
                config - C2 variable to be set
                value - New value for the C2 variable
            Exceptions:
                ReaderError - The reader has returned an error
                ConnectionError - Connectivity issue encountered
                while communicating with the reader
            """
            command = config + "=" + value
            data = self.send(command)
            if data[:2] != 'ok':
                raise ReaderError, data
                
        def execute(self, command, *parms):
            """Executes a function call on the reader.
            
            Parameters:
                command - C2 function to be executed on the reader
                parms - Parameters of the function as a tuple
            Returns:
                The full response from the reader with the 'OK'
                removed.
            Exceptions:
                ReaderError - The reader has returned an error
                ConnectionError - Connectivity issue encountered
                while communicating with the reader
            """
            p = str(parms).replace(",)", ")")
            p = p.replace("((", "(")
            p = p.replace("))", ")")
            p = p.replace("\'", "")
            ec = command + p
            data = self.send(ec)
            if data[:2] == 'ok':
                return data[2:].strip()
            else:
                raise ReaderError, data
                
        def getEventChannel(self, function):
            """Creates an event channel and returns the id of the event channel.
            
            Parameters:
                function - Callback function to handle events
            Returns:
                The event channel ID
            """
            e = Event(self.ipAddress)
            self.eventChannels.append(e)
            e.receive(function)
            return e.getid()

    class Event:
        """Handles event messages recieved from the reader over a socket connection."""
        def __init__(self, ipAddress='localhost'):
            """Constructor
            
            Parameters:
                ipAddress - IP Address of the reader
            Exceptions:
                ConnenctionError - Error encountered while trying to create
                the event socket
            """
            try:
                self.ipAddress = ipAddress
                self.clientSocket = socket.socket()
                self.clientSocket.connect((self.ipAddress, EVENT_PORT))
                self.id = (self.clientSocket.recv(1024).split('=')[1]).strip()
                self.stop_flag = False
            except Exception, e:
                raise ConnectionError, e
        
        def getid(self):
            """Returns the ID for the event channel.

            Returns:
                The event channel ID
            """
            return self.id
        
        def close(self):
            """Closes the event channel."""
            self.clientSocket.close()
            self.stop_flag = True
            
        def receive(self, function):
            """Starts the receiving thread for events.
            
            Parameters:
                function - Callback function to handle events
            """
            thread.start_new_thread(self.recv_thread, (function,))
            
        def recv_thread(self,function):
            """Thread that continully blocks on the event socket
            waiting for event information. If event information is
            received it is fowarded on to the specified function.
            
            Parameters:
                function - Callback function to handle events
            """
            try:
                data = ""
                while 1:
                    while 1:
                        data += self.clientSocket.recv(1024)
                        if self.stop_flag:
                           break;
                        if data.find("\r\n\r\n") == -1:
                            continue
                        else:
                            break
                    if self.stop_flag:
                        break;
                    index = data.rfind("\r\n\r\n")
                    bData = data[:index + 4].strip()
                    rc = bData.split("\r\n")
                    for x in rc:
                        function(x)
                        if self.stop_flag:
                            break;
                    data = data[index + 4:]
                    if self.stop_flag:
                        break;
            except:
                pass

### reactive_f.py
        #!/usr/bin/python -u

    import sys
    import rapid
    import time
    import csv
    from subprocess import call

    # Callback to handle events
    def event_callback(event):
        rc = event.split("\r\n")
        for x in rc:
            if len(x) > 0:
                tagid = parse_event(event,'tag_id=',26)
                if tagid != 'NULL':
                    print "Tag ID: %s " % tagid
                else:
                    print "No tag id found: %s" % event

    # Parse an event, looking for a field name.  if found, return
    # the value of the field, up to the field size
    def parse_event(event, field_name, field_size):
          rdata = "NULL"
          # try to find the field name in the event
          field_index=event.find(field_name)
          if field_index != -1:
            # field the found, skip over the field name
            field_index += len(field_name)
            # extract the value of the field
            rdata=event[field_index:field_index+field_size]
          #print "parse_event %s" % rdata

          return rdata

    def read_tags(reader_ip, event_type):
        """
        Opens a socket to the ip address, generates a tag list,
        then closes the socket
        """
        # Open socket using reader IP address
        cmd = rapid.Command(reader_ip)
        cmd.open()
        print "Connection to %s opened" % (reader_ip)

        # Reader Login
        cmd.execute("reader.login", ("admin", "readeradmin"))
        rc = cmd.execute("reader.who_am_i", ())
        print "Logged in as: %s " % rc

        # Open an event channel and get id
        id = cmd.getEventChannel(event_callback)
        print "Event Channel ID %s created" % id

        # Register for event_type
        cmd.execute("reader.events.register", (id, event_type))
        print "Registered for %s on Ch. %s" % (event_type, id)

        # start tag read in active mode
        cmd.set("setup.operating_mode", "active")
        print "Mode: Active"

        # stdout redirection for creating tag list
        stdout = sys.stdout #backup original stdout to console
        sys.stdout = open("tag_list.log", "w")

        # wait for some tag reads
        time.sleep(1)

        # stop tag read in standby mode
        cmd.set("setup.operating_mode", "standby")
        sys.stdout.close()  # close log file
        sys.stdout = stdout # revert to console output
        print "Mode: Standby"
        print "./tag_list.log generated"

        # Unregister for event_type
        cmd.execute("reader.events.unregister", (id, event_type))
        print "Unregistered for %s on Ch. %s" % (event_type, id)

        # Close the command connection and event channel
        cmd.close()
        print "Connection Closed"
    #######################################################
    def register_tag_id():
        pass
    #######################################################
    def trim_tag_id(line):
        return str(line[8:len(line)-2:1])
    #######################################################
    def check_users(users, trim_id):
        for j in range(0,len(users)):
            if trim_id == users[j]["id"] and users[j]["played"] == False:
                users[j]["played"] = True
                print "Match user %s" % users[j]["name"]
                play_media = users[j]["media"]
                call(['omxplayer', play_media])
    #######################################################
    def disp_user_media(users):
        """
        Parse tag_list. Search for tag-user matches and display their media.
        """
        with open("tag_list.log", "r") as tag_list:
            eof = False
            i = 0
            while eof == False:
                line = tag_list.readline()
                if line == "":
                    eof = True
                #strip "Tag ID:" field and \n char
                trim_id = trim_tag_id(line)
                check_users(users, trim_id)

                i += 1

### reactive.py
    #!/usr/bin/python -u
    import reactive_f
    import sys
    from subprocess import call

    ################################################################################
    media = [
        "../media/jim_ski.mp4",
        "../media/shoe_alice.mp4",
        "../media/lego_bob.mp4",
        "../media/cn.mp4",
        "../media/road.mp4",
        "../media/ski.mp4",
        "../media/trailer.mp4"]
    users = [
        {"name":"bob", "id": "0x303992AE4296FD4000003439",
         "media": media[2], 'color': 'white','played': False,},
        {"name":"alice", "id": "0x303992AE4296FD4000003438",
         "media": media[1], 'color': 'red', 'played': False,},
        {"name":"jim", "id": "0x303992AE4296FD400000343D",
         "media": media[0], 'color': 'yellow', 'played': False,}
        ]

    ############################# Begin Program ####################################
    READER_IP = '192.168.1.22'
    EVENT_TYPE = "event.tag.report"
    # Handle command line argument for alternate ip address
    if len(sys.argv) > 1:
        READER_IP = sys.argv[1]
    print "Reader IP address is %s" % (READER_IP)

    while True:
        try:
            reactive_f.read_tags(READER_IP, EVENT_TYPE)
        except Exception, e:
                print "Open failed: " + str(e)

        call(['cat','tag_list.log'])

        reactive_f.disp_user_media(users)

        for j in range(0,len(users)):
            users[j]["played"] = False