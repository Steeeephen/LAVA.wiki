# Known Issues

* HTTP Error 404 when using playlist: https://github.com/mps-youtube/pafy/issues/285 out of my hands unfortunately, will try and find a workaround - FIXED IN 2.0.0

* Kayn can fail to be tracked in recent VoDs, this is a result of Riot deciding to throw visual clarity out the window and adding his skins to the minimap :)

* Vods with a lot of noise beforehand can slow down the program. Best input is a vod with only in-game footage, but avoiding pre-game highlights is ideal as the program may assume the game has started when it sees the highlight. There are some naive fixes to help this, but some videos may still cause issues - FIXED IN 2.0.0

* Minimap dimensions differ between some leagues and are thus not directly comparable - FIXED IN 2.0.0

* VODs with single-team Fog of War (e.g. spectator replays focusing on one team) can sometimes fail to gather data as of 2.0.0. Arguably not a big problem but worth noting