Welcome to the Shotwell-event2folder wiki!

## Introduction

Shotwell is a really good software to manage pictures and videos. You can learn more on its [home page](https://wiki.gnome.org/Apps/Shotwell).  
Shotwell can import pictures from any place on your file-system placing a pointer to the file. It can leave the picture on its place or make a copy on its main library-path.  
All the data is stored in a SQLite3 Data Base.

One thing I missed from this software is the fact that I could not move easily the files from one place to another on the system, and the fact that I'm used to organize my library in a folder structure (../year/fulldate-event name/date - photoname.jpg ).  

I also use Freevo 1.9 as my HTPC system and it needs a folder structure, so freevo 1.9  navigates trough the folders.

I also wanted to have a little repository of the latest pictures on Dropbox, so as I said, It is difficult to select and move the correct portion of pictures without breaking shotwell's database or doing extra imports.

If you like Shotwell to manage your files and you want to move your library and keep a structured library, this scrip is for you.

## What does this script does?

This script basically reorganize your Shotwell library on a folder oriented structure.  
It gets your pictures and create a folder structure using your events.  
"../YEAR/eventdate - eventname/fulldate Picturename.jpg"  

As an extra, you can define a portion of pictures and store them to another place. I use this feature to keep on a Dropbox folder the last 2Gb on Data in pictures on the cloud.

As an option, it can add a starting fulldate identifier on the picture-name, so if you edit this picture, you won't loose the timestamp.

As you can change the date of the picture in Shotwell and reorganize the events, by running this script, the folder event's structure will get also reorganized and the full date identifiers at the start of the files will be renamed.

## How to run this script

This is a python3 script written for ubuntu.
Just run

    $python3 Shotwell-event2folder.py

The software will create the folder that are needed on the target library folder.
It also generates a log file on the same folder from where it is run.

## The configuration file.
The first time the software is run, it creates a config file at your user directory called ~/.Shotwell-event2folder/Shotevent2folder_cfg.py  

open it and configure by your needs.





