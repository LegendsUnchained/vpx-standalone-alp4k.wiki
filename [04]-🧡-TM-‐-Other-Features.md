<a id="top"></a>
**Table of Contents**
- [TM - Updates](#tm---updates)
- [BASS Fix Table](#bass-fix-table)
- [Extract VBS File](#extract-vbs-file)<br><br>
- [Add Table - Manual](#add-table---manual)
   - [Page Inputs Guide](#page-inputs-guide)
   - [General Loader Name](#1---general-loader-name) 
   - [General Loader Table Name](#2---general-loader-table-name) 
   - [General Loader Image](#3---general-loader-image) 
   - [VPX File](#4---vpx-file) 
   - [VBS File](#5---vbs-file)
   - [Ini File](#6---ini-file)
   - [DirectB2S File](#7---directb2s-file) 
   - [ROM File](#8---rom-file) 
   - [NVRAM File](#9---nvram-file)
   - [Serum File](#10---serum-file)
   - [Additional Files (Music / UltraDMD etc)](#additional-files-music--ultradmd-etc)

[Jump to the bottom](#bottom)

<br>
<br>


> [!WARNING]
> **This project moves fast!** <br>
> Some of the screenshots / info may not match exactly what you see. <br>
> Don't be put-off, for the most part the info is still applicable.

<br>
<br>

![bg](https://github.com/user-attachments/assets/5e9886f9-9ccb-4281-a0b9-3cca352089db)

## _TM - Updates_

All updates to the launchers, VPXS bundle, and the Table Manager itself, are done through the Table Manager!

First, open the Table Manager on your 4KP and navigate to it on your PC / mobile. 

Then click `Updates` on the left hand side nav bar.

<img width="733" alt="Screenshot 2025-03-13 152641" src="https://github.com/user-attachments/assets/bf24bdd2-f704-4e0f-9d2e-0d2856b331b9" />

<br>
<br>

Once there, you can select what object you'd like to update using the top nav menu:

<img width="617" alt="Screenshot 2025-03-13 152705" src="https://github.com/user-attachments/assets/bdc39b9a-6155-4aa4-a1f4-6a9b6f29bc2f" />

<br>
<br>

- [1] Bundle - This is the VPXS Standalone bundle
- [2] Launcher - These are the individual `.elf` files in each table. Updating these will update each table's launcher to the latest version
- [3] Table Manager - This is the Table Manager itself. Updating this will give you the latest features developed for the Table Manager

<br>

<b>WARNING: If you have a 'Table Manager' update available. UPDATE THAT FIRST!! <br>
Then close the table manager, restart your 4KP, load table manager back up, and do the other updates.</b>

<br>
<br>

![bg2](https://github.com/user-attachments/assets/f51328ef-b28b-4f2b-aa6f-61aa216767e0)

## _BASS Fix Table_

Occasionally, a table will have 'BASS' errors (seen in the vpinball.log file). This wont stop the table from playing, but it does cause sounds to drop out randomly during gameplay.

We have a tool built into the Table Manager that will fix the VPX file of a table to remove BASS errors. 

To do so, open the `external` folder, and select your tables `vpx-table` folder.

Then click on the `.vpx` file, and on the top right there will be a 'fixes' button. 

<img width="443" alt="Screenshot 2025-03-12 163459" src="https://github.com/user-attachments/assets/1c559949-63f7-4d34-919a-3427a999211b" />

<br>
<br>

<img width="376" alt="Screenshot 2025-03-12 163546" src="https://github.com/user-attachments/assets/22eb34a8-0768-4834-927a-dfc3e35d908c" />

Click on the button and a drop down will appear. Select 'Fix BASS errors' 

<img width="401" alt="Screenshot 2025-03-12 163639" src="https://github.com/user-attachments/assets/a4c3be96-c322-400a-81f2-4737cf5ca68d" />

<br>
<br>

This will then take a moment. 

<img width="314" alt="Screenshot 2025-03-12 163820" src="https://github.com/user-attachments/assets/e37296e5-68be-4400-afef-873d5855bbec" />

<br>

<img width="311" alt="Screenshot 2025-03-12 163829" src="https://github.com/user-attachments/assets/3b1bcf7d-efac-4b41-bb89-2e5d046cf0f2" />

<br>
<br>

Once it is done, you will have 2 .vpx files. The old .vpx file will have been renamed so that it doesn't load. 
You can test the new .vpx file with the old one still in the folder.
Once you are happy, you can delete the old renamed file to save USB space.

<img width="419" alt="Screenshot 2025-03-12 163844" src="https://github.com/user-attachments/assets/b6ae2031-72eb-4286-b6c7-c90000e4d0a9" />

<br>
<br>
<br>
<br>

![bg2](https://github.com/user-attachments/assets/f51328ef-b28b-4f2b-aa6f-61aa216767e0)

## _Extract VBS File_

You can extract the tables VBS file by clicking on the `.vpx` file, and selecting `Extract VBS file` from the `Tools` dropdown at the top right!

<br>
<br>
<br>
<br>
<br>

![bg](https://github.com/user-attachments/assets/5e9886f9-9ccb-4281-a0b9-3cca352089db)

## _Add Table - Manual_

<img width="1000" alt="Screenshot 2025-03-12 163313" src="https://github.com/user-attachments/assets/1a926e9b-de01-4a63-beee-a55a12152cfd" />

<br>
<br>
<br>

![441229566-3c2b6374-337f-445a-9352-0501e2880361](https://github.com/user-attachments/assets/d2e00799-1399-4569-bbb2-478282b7e7c3)

## Page Inputs Guide

<img alt="Untitled1" src="https://github.com/user-attachments/assets/e3159d7b-1cc1-492f-84a2-e5ef39cc4a27" />

<img alt="Untitled2" src="https://github.com/user-attachments/assets/eb31beb1-1351-4cad-b189-045b8383111e" />

<br>
<br>
<br>

> ***Note:*** You do not __have__ to fill in every input. But please try to fill in as many as possible using the Repo and the Readme... Every file is important! 

<br>

| Ref | Field Name | Type |  Example (from `vpx-aerosmith`) | Found from 
|-----------|-----------|-----------|----------|-----------|
| [#1](#1---general-loader-name) | **General Loader Name** | Text | `vpx-` `aerosmith` | Typed In (found in repo README)
| [#2](#2---general-loader-table-name) | **General Loader Table Name:** | Text | `Aerosmith (Pro) (Stern/Tribute 2017)` | Typed In (found in repo README)
| [#3](#3---general-loader-image) | **General Loader Image:** | .png file | `launcher.png` | Repo Files 
| [#4](#4---vpx-file) | **VPX File:** | .vpx file | `Aerosmith (Original 2021) 1.01.vpx` | README Links 
| [#5](#5---vbs-file) | **VBS File:** | .vbs file | `table.vbs` | Repo Files 
| [#6](#6---ini-file) | **Ini File:** | .ini file | `table.ini` | Repo Files 
| [#7](#7---directb2s-file) | **DirectB2S File:** | .directb2s file | `Aerosmith (Stern 2017) full dmd.directb2s` | README Links 
| [#8](#8---rom-file) | **ROM File:** | .zip file | `[EMPTY]` | README Links 
| [#9](#9---nvram-file) | **NVRAM File:** | .nv file | `[EMPTY]` | README Links 
| [#10](#10---serum-file) | **Serum File:** | .cRZ file | `[EMPTY]` | README Links 


<br>
<br>

![bg2](https://github.com/user-attachments/assets/f51328ef-b28b-4f2b-aa6f-61aa216767e0)

### _[#1] - General Loader Name:_

This is the name of the vpx folder in the repository. Only type the part after `vpx-`. 

For `vpx-aerosmith` you would input `aerosmith`.


<br>
<br>

![bg2](https://github.com/user-attachments/assets/f51328ef-b28b-4f2b-aa6f-61aa216767e0)

### _[#2] - General Loader Table Name:_

This is the friendly name of the table and what shows up in the AtGames UI. Tables are sorted according to this name.

This naming is user preference. If you want to use the official name of the table, you can get this from the README in the repo files.

For example, for `vpx-aerosmith` in the repo, file `external\vpx-aerosmith\README.md` contains `Aerosmith (Pro) (Stern/Tribute 2017)` at the very top of the file.


<br>
<br>

![bg2](https://github.com/user-attachments/assets/f51328ef-b28b-4f2b-aa6f-61aa216767e0)

### _[#3] - General Loader Image:_

This is image that will be displayed on your 4KP table selection page. It must be a wheel image.

In the repo, we have a `launcher.png` in every table folder. For `vpx-aerosmith` in the repo, it would be `external\vpx-aerosmith\launcher.png` 


<br>
<br>

![bg2](https://github.com/user-attachments/assets/f51328ef-b28b-4f2b-aa6f-61aa216767e0)

### _[#4] - VPX File:_

The VPX file is one that cannot be stored on the repo, you need to download that file yourself. 

Download links can be found in the README.md file in every table folder. Read very carefully as some tables need a specific version to work.


Some tables versions will still be found within the regular download button, like `vpx-aerosmith` says to use version `1.01`:

<img width="609" alt="image2" src="https://github.com/user-attachments/assets/95025d66-ad3a-4eb4-b538-92ad7f09f568" />

And some tables will require you to look back through the table version history to get the right version.
For example, `vpx-pirateslife` requires version 2.0, which has to be downloaded from the vpx post history:

<img width="600" alt="image" src="https://github.com/user-attachments/assets/81eaee97-e998-4409-a49f-960b88e32bc9" />


<br>
<br>
<br>
<br>

![bg2](https://github.com/user-attachments/assets/f51328ef-b28b-4f2b-aa6f-61aa216767e0)

### _[#5] - VBS File:_

This file is not required, but <u>if there is one for the table in the repo then you have to upload it</u> as it often contains bug fixes.

In the repo, the .vbs files will always be named `table.vbs`. For `vpx-aerosmith` in the repo, it would be `external\vpx-aerosmith\table.vbs` 


<br>
<br>

![bg2](https://github.com/user-attachments/assets/f51328ef-b28b-4f2b-aa6f-61aa216767e0)

### _[#6] - Ini File:_

This file also is not required, but if one exists in the repo then you should upload it. 

This file contains all the specific table settings. It can have button mapping, resolution changes, POV settings, brightness settings.

This may sometimes be referred to as the tables 'POV', because this file stores all the table settings for the point-of-view.

In the repo, the .ini files will always be named `table.ini`. For `vpx-aerosmith` in the repo, it would be `external\vpx-aerosmith\table.ini` 


<br>
<br>

![bg2](https://github.com/user-attachments/assets/f51328ef-b28b-4f2b-aa6f-61aa216767e0)

### _[#7] - DirectB2S File:_

The .directb2s file is one that cannot be stored on the repo, you need to download that file yourself. 

If the table needs one, then a download link will be found in the README.md file for that table folder. Read very carefully as some tables need a specific version to work.

For example, for `vpx-aerosmith` you would click on the link in the README.md and upload file `Aerosmith (Stern 2017) full dmd.directb2s` 


<br>
<br>

![bg2](https://github.com/user-attachments/assets/f51328ef-b28b-4f2b-aa6f-61aa216767e0)

### _[#8] - ROM File:_

The ROM zip file is one that cannot be stored on the repo, you need to download that file yourself. 

If the table needs one, then a download link will be found in the README.md file for that table folder. Read very carefully as some tables have additional steps needed to get the ROM set up.

<u>ROM files must *always* be zipped. DO NOT unzip them!</u>

For example, for `vpx-24` you would click on the link in the README.md and upload file `twenty4_150.zip`  


<br>
<br>

![bg2](https://github.com/user-attachments/assets/f51328ef-b28b-4f2b-aa6f-61aa216767e0)

### _[#9] - NVRAM File:_

This file is not required, but <u>if there is one for the table in the repo then you have to upload it</u> as it often fixes start up issues on the table.

In the repo, the .nv files will always be named `nvram.nv`. For `vpx-24` in the repo, it would be `external\vpx-24\nvram.nv` 


<br>
<br>

![bg2](https://github.com/user-attachments/assets/f51328ef-b28b-4f2b-aa6f-61aa216767e0)

### _[#10] - Serum File:_

This file is not required, and can only be added if you are also uploading a ROM file.

This file makes the DMD full colour, links to the file can be found in the README.md file.

If you would like to add a serum file yourself, you can find them all here: [vpuniverse - serum colorizations](https://vpuniverse.com/files/category/173-serum-dmd-colorizations/)


<br>
<br>

![bg2](https://github.com/user-attachments/assets/f51328ef-b28b-4f2b-aa6f-61aa216767e0)

### _Additional Files (Music / UltraDMD etc):_

Sometimes additional files will be needed for a table to work. These will all be referenced in the 'Instructions' section in the README.md file of each table.

If the table required extra files, continue the above table add method as normal, and click `ADD` at the bottom right.

Once that is done, click `GO TO TABLE`, and the table manager will navigate to the relevant folder.

From there, you can add the files/folders you need!

<br>
<br>
<br>
<hr>


[Back to the top](#top)

<a id="bottom"></a>

<br>
<br>