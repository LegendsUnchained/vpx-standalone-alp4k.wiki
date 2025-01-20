## I added a new table and it's not showing up in the launcher

There are 4 files required before a table will show up in the launcher. For example, if the folder
in external is vpx-table then the required files are:
* vpx-table.elf (_this file needs to be copied and renamed_)
* vpx-table.ini
* vpx-table.xml
* vpx-table.png

## I added a new table and there is no backglass

If you downloaded a .direct2bs file, it needs to be renamed to **_exactly_** match the .vpx file.

For example:

My Super Cool Table (Awesome Vendor) n-i-x MOD v1.2.vpx  
My Super Cool Table (Awesome Vendor) n-i-x MOD v1.2.direct2bs

If your .direct2bs file is named anything else, VPX Standalone will not load it!

## I added a new table, it loads and I can add a coin but I cannot start the game and there are no lights.

Please check that you downloaded the correct ROM for the table. ROMs go in the pinmame/roms folder inside the table folder. _**DO NOT**_ unzip ROMs.

## The Legends Unchained Launcher just exits after the instructions screen

There are a few reasons for this. Most will be explained in the vpinball.log which gets created in the table folder.

## My table is missing sounds or I see BASS errors in the vpinball.log file

This is caused by stereo sounds that we need to re-encode to mono, and you are likely to encounter this on most tables. A series of scripts can be used to address and resolve this. 

### Windows

download-apps.ps1 will download the required vpxtool.exe and ffmpeg.exe and unpack them for you. This is optional if you prefer to download yourself.

convertto-mono.ps1 will take in a vpx filename as a parameter, extract the table, and convert any stereo table audio to mono. The original file will be renamed with extension '.original' and the new fixed file will be renamed correctly. 

* Make a new directory and copy both scripts.
* Copy the vpx file you want to convert to the directory
* Open a powershell terminal and go to the directory
* Run ./download-apps.ps1 to download the required apps
* Run ./converrto-mono.ps1 -table '.\mytable.vpx' (after -table start typing the name and tab should autocomplete the file name)
* All done, copy over the new vpx file over to your usb and replace the original. The filenames should match up and ask you to replace.

Optionally, `convert-all.ps1` will detect all present vpx files in a folder and convert them in a batch. Place it in the same folder as `converrto-mono.ps1` and all the vpx files you'd like to convert, then execute `./convert-all.ps1` with no parameters. It will do the rest.