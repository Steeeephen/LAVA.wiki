## Output

Note that this will be updated quite significantly in the [2.0 Update](https://github.com/Steeeephen/loltracker/wiki/2.0-Update-(Q1-2021))

### Output Structure

Assuming collect mode has not been used, the output files are saved in the `output/<video name>/` directory with the following structure:

[[images/directory_upper.png]]

Within each team's folder is the following structure

[[images/directory.png]]

***
### Raw data

The raw data is saved as a csv named positions.csv. It is made up of the (x,y) coordinates of each champion for each recorded second in the game. So if you were to have 5 players in these positions:

[[images/locations_example.png]]

Their locations would be saved as 

[[images/locations.png]]

This is relative to the size of the map, so the dimensions in versions pre-2.0.0 are slightly off between leagues. Many broadcasts have different sizes for their minimap overlay, so the measurements are on a slightly different scale. 

### Level One:
An html for each champion on blue & red side, totalling 10. The file will contain interactive graphs of each player's in-game position until the 90 second mark. 

[[images/levelone_example.png]]

### Jungle Track:
An html for each jungler. The html file has choropleth maps showing the jungler's positions from 0-8, 8-14 and 14-20 minutes.
[[images/jungle_example.png]]

### Mid Track:
Similar to jungle track, but for midlaners. Focuses on different regions of the map
[[images/midlane_example.png]]

### Support Track:
Similar to mid track, but for supports.
[[images/support_example.png]] 

### Proximity Tracker:
Tracks player proximity for supports and junglers throughout the game. Example shows a support's proximity to their adc
<p align = "center">
    <img src = "images/proximity_sample.png" width = 1200>
</p> 

All plots can be downloaded as a png by opening the html and clicking the corresponding button on each graph
