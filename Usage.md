# Arguments

Run from the command line with parser arguments:

|Argument|Type|Addition|Explanation
|---|---|---|---|
|-l|String|League|[Code](https://github.com/Steeeephen/loltracker/wiki/Leagues) corresponding to the league of the videos|
|-n|Numeric|Videos to skip| Number of videos to skip in the playlist| 
|-c|Boolean|Collect| Streamlined data collection. Doesn't print progress/show the tracking|
|-p|String|Playlist| YouTube Playlist URL|
|-u|String|URL| YouTube Video URL|
|-v|Boolean|Video| Use local `input/` directory rather than Youtube URL|


The program can be used with either Youtube videos or local videos

For local videos, add your videos to the `input/` folder and run the program with `python loltracker.py -v`. 

For Youtube playlists, add your playlist url with `python loltracker.py -p <playlist_url>`

# Examples

For example, to run the program on a locally saved list of LCS videos:

`$ python loltracker.py -v -l lcs`

Or the streamlined version:

`$ python loltracker.py -v -c -l lcs`

Or to run it on a YouTube playlist of LEC vods, skipping the first 2:

`$ python loltracker.py -l lec -p https://www.youtube.com/playlist?list=PLTCk8PVh_Zwmfpm9bvFzV1UQfEoZDkD7s -n 2`
