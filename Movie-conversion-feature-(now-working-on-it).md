**Working on branch "convMovies":**  
Now working on a new feature, so I think it could be nice converting some videos with elevated bitrates of data per second. I also wanted to insert a date metadata into the movie file and get everything clean and managed with Shotwell. So here I go again.  

I'll use ffmpeg installed on my system to perform the video conversion.    

_How it works:_  
The script selects a bunch of videos and process them with 'ffmpeg'. Everything is converted into a .mov file and videos are generated and placed besides the original video (converted video is called as the original video plus _c).  
After a successful conversion, a new entry is added at the database, Shotwell metadata is copied to the new converted entry of the video (Rating, event, tags and time). Original video entry is marked as 'Rejected'. (remember filter "All+rejected" on rating filter button to see rejected files after conversion)  
  
You can find just converted videos in "Last import" at Shotwell's side menu, visualize them and check that everything it's ok. You can jump into video's event and see both videos, original video is now marked as 'rejected' (remember you can find your original videos marked as 'rejected').  

**Notes:**  
No one videos are deleted. Although you can delete original videos, now marked as 'rejected' (if you want to).  
Failed conversions are marked by ending of the original video filename with _f.  
As a new .mov video is generated, the date inserted at Shotwell's Database is passed as metadata to the movie, so you'll preserve the date of creation (the date inserted is what you can see at Shotwell, original video may no contain a creation date).  

Be carefully with conversions, you are about generate a new video-file with the help of 'ffmpeg', and only a date metadata is inserted. Video conversion is made with the defaults quality and codecs for .mov videos at ffmpeg config. (for me this is fine).  
Start making a test with some video, by defining it at the configuration file (use the **conv_flag** parameter to select one file).  
  
See [wiki config page](https://github.com/pablo33/Shotwell-event2folder/wiki/Shotwell-event2folder-config-file.) for more more information.  