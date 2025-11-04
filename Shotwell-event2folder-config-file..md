## Config file

When the script is run for the first time, it creates a config file at your user folder. It is a python3 file, see the syntax.

This script do not allow command line input, so you must define your preferences in this config file.

**New versions and the config file:**  
Shotwell event2folder will add new parameters on the config file on an update. It will place a default value, usually the new options are turned off by default. Just edit the config file and run it again.  

This file is located at: /home/your_user/.Shotwell-event2folder


***

**librarymainpath** = "_/home/user/some where/_"  # "The main path where the pictures are going to be sent". It can be the actual Shotwell's main library, or it can not.  

**importtitlefromfilenames** = _True_  # Fetch a title from the filename and set it as title in the database. It only imports titles if the photo title at the Database is empty. The script discards useless data, such dates or titles made only by numbers.  

**inserttitlesinfiles** = _True_  # Insert titles in files as metadata, you can insert or update your files with the shotwell's database titles. It can be useful if you previously have imported titles from filenames. Keep in mind that "importtitlefromfilenames" only updates the title at the Shotwell database, but not on image's file metadata. So this is a good choice if you want to extract the title from the filename and insert it as metadata into the imagefile.  

**insertdateinfilename** = _True_  #  Filenames will be renamed with a starting full-date expression. "YYYYMMDD_HHMMSS plus the actual name of the file.extension".  

**flat_tree** = False # Place all events on a single folder, and not by years.  

**assignstat** = _False_  # When True, it assigns filesystem file's creation's date (stat). Always in case no valid date were found from the filename.  

**autodate** = _False_  # When True, it tries to auto-date _no date event_ photos. It will retrieve dates from filenames and add them to an existing event. A new event is created in case no event is found or an ambiguity is found.  

**mintepoch** = '1998' # Minimun year, in order to fetch years from filenames.  

**clearfolders** = _True_  # Delete empty folders. As pictures are moved from one place to another, the empty folders will be deleted. Folders that remains with pictures or other kind of files are not deleted.  

**librarymostrecentpath** =  "_/home/user/Dropbox/mostrecent/_ or somewhere else"  # Path to send the most recent pictures. It is intended to have this path synced with Dropbox pej.  

**mostrecentkbs** = _0_  # 1500000000 is 1,5Gb  # Amount of maximum bytes to send to the most recent pictures path. Set it to 0 if you do not want to send any pictures there and you just want to send all the pictures to the librarymainpath.  

**morerecent_stars** = _3_  # Filter pictures or videos by rating that are sent to the more recent pictures path as destination. The numeric values goes from -1 to 5. Use -1 to move all files or ignore this option (default). Use 0 to move all files that are not rejected.  

**conv_mov** = _False_ # Convert movies with ffmpeg to shrink their size and generate a .mov format. Set it to true if you want to use this functionality.  

**conv_bitrate_kbs** = _1200_  # Movies under this average bitrate will not be processed. The script checks the bitrate average by square Mpixels of frame, so this parameter means that only will process videos with more than 1200Kb/s*Mpx^2 . 1000 ~ 1200 is a nice Bitrate for good quality videos. Set it to 0 if you want to process and convert everything to .mov format.  

**conv_flag** = '_some end name_'  # Only convert videos which ends on this string. Leave an empty string to convert all videos. This is a way to filter one video. if you want to convert only one video to make a test, and your file has a name "20171220-123028 MVI-5560.mov", just place an ending string of the filename as this parameter ( '5560' ). Leave this parameter empty if you just want convert all the videos. This parameter is not a wildcard, it just do an exact match at the end of the file-name to fetch videos.  

**conv_extension** = '_3gp_'  # Filter video conversion to this kind of movies. It selects only file movies from database with a defined extension. Leave an empty string to convert all kind of file formats.   

**fix_missingvideos** = _False_, # Fix missing videos in Shotwell database by scanning the library path for video files not present in the database. Shotwell can re-scan image-files in its main library-path, but it does not for the videofiles. With this option The script will move missed videos in Shotwell that are in the main library-path to the place that it is expected to be; so Shotwell will find them on a new run. The script checks video file name and md5 hash.


**daemonmode** = _False_  # When True, it keeps the script running and process Shotwell DataBase if it has changes since last execution. It dumps last script Execution's time on a hidden file at user config folder. You can force the execution by deleting this file. You can also stop and run again the script in daemon mode: It only process the shotwell database in case it has changes since lastExecution registered Time.  

**sleepseconds** = _120_  # Number of seconds to sleep, until another check in daemon mode. Configure at your criteria. Recommended values are in range of 120~300. a 0 value will run the process once and then exit: this is useful if you want to configure this script to run every time you start your system, but you also want to process the shotwell database one time and if it have been changes since last script execution.  

**dummy** = _False_ # Dummy mode. Changing it to True will not perform any changes to DB or File structure. Remember you must write "True", not "true". A log file will be generated.  