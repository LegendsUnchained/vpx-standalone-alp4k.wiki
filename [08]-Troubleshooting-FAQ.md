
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

