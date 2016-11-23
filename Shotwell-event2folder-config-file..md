## Config file

The first time the software is run, it creates a config file at your user folder. It is a python3 file, see the syntax.

this file is located at: /home/youruser/.Shotwell-event2folder

This software do not allow command line input, you must define your variables in this config file.


**librarymainpath** = "/home/user/some where/"  # "The main path where the pictures are going to be sent".

**dummy** = False # Dummy mode. Changing it to True will not perform any changes to DB or File structure. Remember you must write "True", not "true". 

**insertdateinfilename** = True  #  Filenames will be renamed with a starting full-date expression. "YYYYMMDD_HHMMSS the same name of the file.extension"

**clearfolders** = True  # Delete empty folders. As pictures are moved from one place to another, the empty folders will be deleted. Folders that remains with pictures or other files are not deleted. 

**librarymostrecentpath** =  "/home/user/Dropbox/or somewhere else/mostrecent"  # Path to send the most recent pictures. It is intended to have this path synced with Dropbox pej.

**mostrecentkbs** = 1500000000  # 1500000000 is 1,5Gb  # Amount of max bytes to send to the most recent picture path as destination. Set to 0 if you do not want to send any pictures there and send all the pictures to the librarymainpath.

**importtitlefromfilenames** = True  # Get a title from the filename and set it as title in the database. It only imports titles if the photo title at the Database is empty. The script discards useless data, such dates or titles made only by numbers.

**inserttitlesinfiles** = True  # Insert titles in files as metadata, you can insert or update your files with the database titles. This can be useful if you imported titles from filenames before, keep in mind that "importtitlefromfilenames" only updates the title at the Shotwell database, but not on image's file metadata. So this is a good choice if you want to extract the title from the filename and insert it as metadata into the imagefile.
