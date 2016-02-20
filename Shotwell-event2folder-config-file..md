## Config file

The first time the software is run, it creates a config file at your user folder. It is a python3 file, see the syntax. 

this file is located at: /home/youruser/.Shotwell-event2folder

This software do not permit command line input, you must define your variables in this config file.



**librarymainpath** = "/home/user/some where/"  # "The main path where the pictures are going to be sent"

**dummy** = False # Dummy mode. Changing it to True will not perform any changes to DB or File structure 

**insertdateinfilename** = True  #  Filenames will be renamed with a starting full-date expression


**clearfolders** = True  # Delete empty folders. As pictures are moved from one place to another, the empty folders will be deleted. 

**librarymostrecentpath** =  "/home/user/Dropbox/or somewhere else/mostrecent"  # Path to send the most recent pictures. You can set this path synced with Dropbox pej.

**mostrecentkbs** = 1500000000  # 1500000000 is 1,5Gb  # Amount of max bytes to send to the most recent picture path as destination. Set 0 if you do not want to send any pictures there and send all the pictures to the librarymainpath.
