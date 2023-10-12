If you still have the stock firmware you can make your Codi play any MP3 you want by accessing the internal SD card. 

Here's how it works:

Take apart the robot and remove the SD card from the mainboard. There will bee some red glue holding the SD in the locked position, carefully scrape this off so you can slide the metal bracket to the unlocked position.

Mount the SD on your PC and check out the files. 

"AllPlaylist" folder contains all of the MP3 and playlist files. 
Codi defaults to playing the MP3s listed in "Songs_Playlist". 

The names of the playlists are "hard wired" in the firmware. You can simply add any MP3 files you want to the AllPlaylists directory and edit Songs_Playlist replacing the existing files with your own. In the root folder "device_info" tells what song to start with.

Put the SD back in the Codi and turn it on. It will say it's opening line then play the music you have uploaded.

An example is in the git repo under SD_MetalCodi: https://github.com/Shamanon/opencodi

I made a short of it in action: https://www.youtube.com/shorts/9v4RUOsNWOs