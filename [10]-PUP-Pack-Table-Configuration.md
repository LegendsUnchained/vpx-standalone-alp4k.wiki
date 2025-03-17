## Basics

To try a pup pack, you need to put the puppack folder (same name as the rom) in a `pupvideos` folder in the tables `external/vpx-table` folder

You'll also likely need to update the VBS file to set 'use pup packs' to true

<!--  

## Notes from mrandromeda
Problem is there are a lot of options and different ways to accomplish things. And there is that standalone is missing features, which causes different problems. For instance: The music only puppack does not stop a track in standalone, so in the end all the tracks play! This can only be fixed in the standalone code. 

But the problem for standalone is that the windows pinup player is not open source so its more difficult to emulate (reverse engineering). So you may fix one puppack and because of this fix break another puppack.
So depending on the situation I make different workarounds or sometimes it is simply not possible to create an acceptable solution (it is often try and error). 

In the end puppack are a mess. Even on windows most problems come from puppacks. Table makers should not make a table dependent on a puppack, it should be an option.

But at least I now know how to make my own music player in vbs 

<hr>

Got Freddy Nightmare running, but I sound like a broken record: it has sloppy programming. For instance the pinupplayer is created twice. You have to disable the topper and fulldmd in the script. Another problem is the wmv in the ultradmd which has to be converted to animated gif. This is a quick hack and I have tested this table only short but attached is the script file i used. The POV also has to be optimized.

With the following command you can convert one wmv to animated gif file for ultradmd: ffmpeg -i atc1.wmv  -vf  "fps=30,split[s0][s1];[s0]palettegen[p];[s1][p]paletteuse" -loop -1 act1.gif
The script is already changed to look for animated gif and not the wmv (which hangs the ultradmd)
I did not have time to write a batch file for this and I still also have to do Pizza time 😀 which has more serious problems and little time.

Maybe in the future we can add a script to the table manager (like the bass sound fix) to convert wmv to animated gif because the problem plays with more tables with a flex/ultradmd which have .wmv files. This is just an idea.

ffmpeg is open source and free and does a good job at converting the wmv to animated gif and is also used to fix the BASS sound problems. There are quite a lot of wmv in this ultradmd


None, this pup is completely created/run from the table script. Problem was the script wanted to run 4 screens which is not to going to work. So I removed the topper and fullDMD which only play extra videos. But you have to completely remove or comment out the code for these screens. Just disabling the screen (like they suggest in the code) is not enough and does not play nice with standalone. Plus I had to fix some script errors. Standalone needs cleaner/error free code then the Windows version, thats what I mean about sloppy coding.

Technically you could placed the removed screens on the backglass, but thats get really crowded and kills the performance and after a while you probally run out of resources.  The two most important screens are there (backglass and ultradmd). You probably missing some sounds from the removed screens, but it is what it is.

Small tip for puppacks. I see more people trying to get puppacks to work but if it is a puppack that also need b2s (backglass) for scoring it aint going to work and you waste your time (there are several of these). The problem is that the pupscreen must be an overlay on the b2s with a transparent background (alpha blending) and this is not supported in the current pupscreen implementation in standalone. The end result is a disco screen (causing an epileptic seizure). For instance: Star tours is a much requested table but at the moment it is not going to work because it is a combination

Guardians of the galaxy 
This is the state at the moment as a first assessment. The scoring is in the pup, there is no DMD. There are still lots of problems as you can see. It uses quite a lot of unsupported features. Ball 2 does not launch because you have to select a character in the PUP (end of video), but that does not work yet. The FPS sometimes drops to low 20 and that is not playable. At the moment I do not think I can get this to an acceptable state and it will take a lot of time. But at least the table does not crash 
-->