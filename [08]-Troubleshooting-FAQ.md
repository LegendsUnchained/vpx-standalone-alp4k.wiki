
**Table of Contents**
- [I added a new table and it's not showing up in the launcher](#i-added-a-new-table-and-its-not-showing-up-in-the-launcher)
- [I'm putting together a table, but it keeps crashing](#im-putting-together-a-table-but-it-keeps-crashing)
- [I added a new table and there is no backglass](#i-added-a-new-table-and-there-is-no-backglass)
- [I added a new table, it loads and I can add a coin but I cannot start the game and there are no lights.](#i-added-a-new-table-it-loads-and-i-can-add-a-coin-but-i-cannot-start-the-game-and-there-are-no-lights)
- [The Legends Unchained Launcher just exits after the instructions screen](#the-legends-unchained-launcher-just-exits-after-the-instructions-screen)
- [The Volume on my table is too low / high](#the-volume-on-my-table-is-too-low)

<br>

## I added a new table and it's not showing up in the launcher

There are 4 files required before a table will show up in the launcher. For example, if the folder
in external is vpx-table then the required files are:
* vpx-table.elf
* vpx-table.ini
* vpx-table.xml
* vpx-table.png

Using the Table Manager to add new tables avoids this issue. The Add Table functionality automatically names all the files appropriately.

<br>

## I'm putting together a table, but it keeps crashing

There a number of reasons a table may crash when putting it together. However, there are some ways to narrow down what may be causing it and get the table working. 

- Try setting the "MaxTexDimension =" in the tablename.ini under the [Player] option. 3072, 2048, 1024 are the available options. This will reduce the amount of textures being used and help the table load using less resources. Keep in mind, this may have an effect on the visual quality of the table and the FPS it is able to achieve so be sure to experiment with the different available options to find the best result.

- Double check the `vpinball.log`. You can search for the word 'error' and often find the cause of crashes that way.
You might need to edit the .VBS file to fix the issues.
 
 <br>

## I added a new table and there is no backglass

If you downloaded a .direct2bs file, it needs to be renamed to **_exactly_** match the .vpx file.

For example:

My Super Cool Table (Awesome Vendor) n-i-x MOD v1.2.vpx  
My Super Cool Table (Awesome Vendor) n-i-x MOD v1.2.direct2bs

If your .direct2bs file is named anything else, VPX Standalone will not load it!

Using the Table Manager to add new tables avoids this issue. The Add Table functionality automatically names all the files appropriately.

<br>

## I added a new table, it loads and I can add a coin but I cannot start the game and there are no lights.

Please check that you downloaded the correct ROM for the table. ROMs go in the pinmame/roms folder inside the table folder. _**DO NOT**_ unzip ROMs.

Using the Table Manager to add new tables avoids this issue. The Add Table functionality automatically places the files in the proper location.

<br>

## The Legends Unchained Launcher just exits after the instructions screen

There are a few reasons for this. Most will be explained in the vpinball.log which gets created in the table folder.

<br>


## The Volume on my table is too low / high

To update the volume, you'll need a USB keyboard. 

If you need one, this one works great! Rii RK707 Keyboard/Game Controller [Amazon US](https://amzn.to/4fqC1oC) | [Amazon UK](https://www.amazon.co.uk/Rii-Multifunctional-Controller-Rechargeable-Vibration/dp/B0DHS43GW2/ref=sr_1_5?crid=T404AU16RBHE&dib=eyJ2IjoiMSJ9.ymfNMwmi9yWN1gZzs5NQuQ.rx0G0a0Zq1flLEXDpP2qRvBoNG_wXuO0MISNd-GxrI0&dib_tag=se&keywords=%28Backlit+Version%29Rii+RK707+3+in+1+Multifunctional+2.4GHz+Wireless+Portable+Game+Controller&qid=1741954502&sprefix=backlit+version+rii+rk707+3+in+1+multifunctional+2.4ghz+wireless+portable+game+controller+%2Caps%2C81&sr=8-5) | [Amazon CA](https://www.amazon.ca/Rii-Multifunctional-Controller-Rechargeable-Vibration/dp/B07STY21PS/ref=sr_1_1?crid=BMQNFLSCUUU3&dib=eyJ2IjoiMSJ9.aiStKTCkp2jQ2ST8VLR44qIEx4AVQTEyaMGT-EfYG6QAYnJMipmnFfbgdJQHIQNRoxm4Xk-Ul3bLVcrwhFiFP4d5kLnhRnnKmGaecUDE3hPaL97GLOfEOUBlkyX8OCbCYggz9_-vBtPSns9uFGr5cAj9R7MRxkJFYOkKzria8NDHSVxoS-Xm0x-eByQA2AdMBjJu34Yq0NT8Cy8LPtDGDhCdSkybSLaLTzrwqNRx5Lvuka3umY1kmzCMWnJzJKSpKuX-4gidNu2ZO0LCHgadTGBRqh_l2K9TiNMeIjFEy4WyXseziqCmqP-cwC19cM35tf53BVa8HvhWxblCwGgqz4ih3HDUHDG8LICz2BZhNWwEhYYj0tFGBUrNS4-d_UVrHOA_YTvrOWdDfpIgBjdecSARY2G593TLvdqa51_hpafTzWXO1cPUPZejEeXlnwrE.nmfWGVYUiSUqE4yMKNAdnkc4WsCtQS2pqiSaRuD_TQI&dib_tag=se&keywords=Backlit+Version+Rii+RK707+3+in+1+Multifunctional+2.4GHz+Wireless+Portable+Game+Controller&qid=1741954574&sprefix=backlit+version+rii+rk707+3+in+1+multifunctional+2+4ghz+wireless+portable+game+controller%2Caps%2C111&sr=8-1)

<br>
<br>

As well as the below guides, there is also a list of guides on altering the volume on different tables here: [vpforum tutorials](https://www.vpforums.org/index.php?app=tutorials&cat=9)

<br>

***

**Bally/Midway/Williams:**

1\. Press END key to open coin door.

2\. Using the 8 and 9 keys, adjust the volume. The 8 key will lower the volume, while the 9 key will raise the volume.

3\. You may have to press END key to close the coin door.

NOTE: There may be tables where the coin door is already open when the table loads, so you may not have to perform step 1. However, you will not get notification that the door is open. To check to see if the door is open, press either the 7 or 0 key. If the message appears to open the coin door to use the buttons, then press the end key to open the door.


***


**Capcom:**

1\. Press 7 to enter menu system.

2\. Using the shift keys, cycle through the menus until you see Set Volume

3\. Press 1 to select that menu

4\. Using the shift keys, adjust the volume. Left Shift Key lowers the volume, Right Shift Key raises the volume

5\. To exit the menu system, press the 7 key once.

***

**Data East/ Early Segas:**

1\. Press 7 to enter the audits and adjustments menu

2\. Continue to press 7 until you see Expand Adjustments (or Expand Adjusts) in the DMD

3\. Press 1 to change option to Yes

4\. Continue to press 7 until you see Volume Adjustment or Background Music Volume in the DMD

5\. Press 1 to adjust the volume percentage. You can either set it to OFF, or to 25%, 50%, 75%, 100%

6\. Either continually press 7 to go through all the menu options to reset the table and save changes, or press F3.

***

**Sega/Stern:**

1\. Using the 8 and 9 keys, adjust the volume. The 9 key lowers the volume, the 8 key raises the volume (You may have to press the 9 key first to be able to adjust the volume)

***

**Alvin G tables:**

1\. Using the 9 and 0 (zero) keys, adjust the volume. The 0 key lowers the volume, the 9 key raises the volume

2\. Wait until you see GAME OVER in DMD to play with the new settings

*- for these tables, this procedure will work if you use the ROM based sound. If you use the emulated sound that is included with these tables, you will NOT be able to adjust the volume 
