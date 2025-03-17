**Table of Contents**
- [Basics](#basics)  
- [Missing features and bugs](#missing-features-and-bugs)  
   - [General](#general)  
   - [Missing functions](#missing-functions)  
   - [No transparent background](#no-transparent-background)  
   - [Multiple sounds playing](#multiple-sounds-playing)  
   - [Triggers on screens which are off](#triggers-on-screens-which-are-off)  
   - [Conflict vbscript/screens file](#conflict-vbscript/screens-file)  
   - [Triggers skip same priority](#triggers-skip-same-priority)  
   - [Label font scaled wrong](#Label-font-scaled-wrong)  
   - [Label which is an image](#label-which-is-an-image)  
   - [Label animations](#label-animations)  
   - [Screen z-order](#screen-z-order)  

<br>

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

<br>

## Missing features and bugs

This is a very technical deepdive into missing features in the standalone puppack implementation. It assumes you have already deep knowledge of the pinup player system and you have a advanced knowledge of table vbscripts. You can read some documentation (not everything is documented) here: [https://nailbuster.com/wikipinup/doku.php?id=pup_dmd](https://nailbuster.com/wikipinup/doku.php?id=pup_dmd)

Keep in mind: A simple puppack you can get mostly running, but the for most puppacks it can be a lot of work and time consuming to get it to work. If in the future features are added or bugs are fixed in standalone it can break your working puppacks (because of workarounds) and you have to adapt it again. Also the problem for standalone is that the windows pinup player is not open source so its more difficult to emulate (reverse engineering). Depending on the situation you can make different workarounds, but sometimes it is simply not possible to create an acceptable solution (it is often try and error).

**A puppack will impact the framerate, depending on the complexity it can be from 5 fps to around 15 fps.**

<br>

### General
The system is very flexible and has a lot of options and therefore it is complex. If an option or feature is not implemented a message is logged in the table log file. Look for the text "Not implemented" in the log what is not implemented. This will give you an idea how much functionality you are missing and if it worth your time to get it to work.

<br>

### Missing functions
The following functions called from the vbscript on the pindisplay object (CreateObject("PinUpPlayer.PinDisplay")) are not implemented yet. These are used rare, the most used functions are implemented.

* playlistplay
* play
* playpause
* playresume
* setAspect
* setVolume
* SetLength

<br>

### No transparent background
A pup screen always has a black background, but this can also be transparent (can generate performance issues?). This is a big problem when also the B2S is used, you get blinking in stead of two screens laying on top of each other. When you have the following construction in screens there are two problems:

ScreenNum,ScreenDes,PlayList,PlayFile,Loopit,Active,Priority,CustomPos<br>
2,Backglass,,,0,off,,<br>
11,"Backglass 2",bg,"Movie.mp4",0,ForceOn,,"2,19.5,17,60.9,58.5"

The backglass is turned off, but there is an extra screen 11 with custom position on screen 2 with forceon option. At the moment because in standalone the backglass is turned off everything is not displayed. This is incorrect, because of forceon screen 11 should be shown on a transparent backglass. This is a problem for example in Star Tours and in Tom and Jerry table/puppack combination. This can be fixed to replace off with show for screen 2, but then you have a black background.

<br>

### Multiple sounds playing
There is a bug in the playstop function. Sometimes, e.g. a background music is playing on a musiconly screen, when this function is called the music is not stopped, but keeps playing and when the loop option is set, this plays forever. This can also be the case when there is a stop trigger. If this is called from the script a workaround can be to disable the loop and force to play a sound with zero volume (fix used in Space Cadet Galaxy Edition).

<br>

### Triggers on screens which are off
A trigger on a screen which is turned off, is sometimes still played. For instance there is a topper screen which is turned off (this has to do with the different display layout you find in puppacks), but the media is still started. Solution is to remove the screens which are turned off and remove the triggers for this screen. But remember a screen can be turned on from the script and then it should not be removed, unless it is a screen which should not be used anyway (e.g. topper) but then also the script code has to be removed.

<br>

### Conflict vbscript/screens file
Sometimes there is a screens.pup file but the same screens numbers are also created from the script. This gives in standalone a conflict and is handled wrong. The script should overrule the screens.pup. Workaround is to conbine the options from the script in the screens.pup file and remove the script calls. 

<br>

### Triggers skip same priority
In triggers you have the option SkipSamePrty which means that if the new media has the same or lower priority as the currently playing media then the new one is skipped. This is for when there are multiple triggers to determine which one has to play and is the most important. At the moment the problem is in standalone that this should only be done if there is media playing, but in standalone this is also done if there is no media playing. This means you are missing triggers. A workaround is to remove the option, but then you get to many or the wrong one is playing. A better workaround is to play around with the priorities, but this is a lot of try and error. You also have to play the table a lot to test the triggers. I sometimes change the script to trigger the events quicker/more easy.

<br>

### Label font scaled wrong
Sometimes it works, sometimes it does not. When a text is displayed with LabelSet function on a screen, which has a custom position,width and height, sometimes the font size is wrong. A scaling factor has to be applied. I have not found out yet when it works and when not. Workaround is to apply the font scaling factor (have to calculated by hand) in the script for all the LabelInit calls for this screen.

<br>

### Label which is an image
At the moment the labelset in standalone only accepts text. But this is not always the case, it can also be an image. For example:

PuPlayer.LabelSet 2,"InfoText","PuPOverlays\\\\info.png",1,"{'mt':2,'color':111111,'width':31,'height':8,'yalign':0,'ypos':0.0,'xpos':50.4 }"

At the moment the image name is displayed and not the image itself. Workaround is to remove the image name from the call to remove the text, but off course you are missing the image.

<br>

### Label animations
A label can also have animations (e.g. blinking or motion) this is done with a labelset with the option mt:1. This is not supported at the moment (and diffcult to emulate). For example:

PuPlayer.LabelSet 2,"Service","Blinking text", 1,"{'mt':1,'at':1,'fq':150,'len':1}"

These options are discarded but if the text is totally displayed wrong you have to change mt:1 into mt:2 and you probably have to add options (see mt:2 example above) to correct it. Offcourse you are missing the animation.

<br>

### Screen z-order
This is important for the order in which the screens lay on top of each other. There are screen options ForceBack (set it to the back), ForceOn (always on top, always visible) and ForcePop (always on top, but only shown if media is played). There are more. Standalone sometimes messes up what should be in front/back. The only workaround is to play with the different options in the screen definitions to try to get it in the correct order.
