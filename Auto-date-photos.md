# Auto-date Photos.
This option is beign developed at master branch.

The routine selects the _No event_ photos and videos and tries to find a date from the file name and paths.
Once a date found, it assigns the date at the database, and tries to add the image to an existent event.

## How retrieves the date:
* Searches for a valid years on the Path: ../2016/....  It will get _2016_ as year. (You can defina a minimum valid year for more date-accurate)  
* Searches for a valid month on the Path: .../2016/03/...   It will get _march_ as month.  
* Searches for a valid day on the Path: .../2016/03/05/...    It will get 5th as day.
* Searches for a year and month on the Path .../2016-03/....    It will get this year and month. (also with other separators [**- _   / : .**] even joined.  
* Searches for a sequence of Year-month-day on the Path , works by the same way.  
* The same thing using the filename.  .../2016-05-03 the great beer party.jpg retrieves the date.  
* Finally it searches for a full-date identifier on the filename: ../2016-05-03 20:30:22 the great beer party.jpg retrieves the date and the time. (also with other characters [**- _   / : .**] as separator and even joined.  

## Defaults:
If no day is found, 01 is assigned.  
If no hour is found, 12pm is assigned.  
If no minutes is found, 00 minutes is assigned.  
If no seconds is found, 00 seconds is assigned.  
So a year and a month has to be found in order to assign something.  

## How to assign the images to an existent event:
The script searches for an unique event which contains images in the gap of +- 4hours. In case an unique event is found, images will be added to it. In other case, a new event will be created for the image.  


## Insert found date as metadata into the image:
The found date is inserted as metadata into the image (EXIF) if you have this option active in Shotwell's preferences.
