**Working on branch "convMovies":**  
Now working on a new feature, so I think it could be nice converting some videos with elevated bitrates of data per second. I also wanted to insert a date metadata into the movie file and get everything clean and managed with Shotwell. So here I go again.  
You need ffmpeg installed on your system.  

_How it works:_  
The script selects a bunch of videos and process them with 'ffmpeg'. Everything is converted to a .mov file and videos are generated and placed besides the original video. New converted video is called as the original video plus _c.  
After a successful conversion, a new entry is added at the database, Shotwell metadata is preserved to the new converted entry of the video, and Original video is marked as 'Rejected'. (remember filter "All+rejected" on rating filter button to see them after conversion)  
  
You can find just converted videos in "Last import" at Shotwell's side menu.  
Remember you can find your original videos marked as 'rejected'.  

**Notes:**  
No videos are deleted. Although you can delete original videos, now marked as 'rejected' (if you want to).  
Failed conversions are marked as _f as ending of the original video filename.  
As a new .mov video is generated, the date inserted at Shotwell's Database is passed as metadata to the movie. So you'll preserve the date of creation (if any).  
Be carefully with conversions, you are about generate with 'ffmpeg' a new video with only a date metadata and the defaults quality and codecs for .mov videos are applied.  
See wiki config page for more more information.  