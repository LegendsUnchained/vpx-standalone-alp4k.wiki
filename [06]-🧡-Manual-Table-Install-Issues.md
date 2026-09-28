<a id="top"></a>

[Jump to the bottom](#bottom)

<br>

![bg](https://github.com/user-attachments/assets/472228ae-ab21-4f82-bdcc-a3c9ab88ffeb)


# <b style="color: var(--tm-accent);">Table FAQs:</b>

<br>

## <b style="color: var(--tm-accent);">Table is REALLY dark</b>

<br>

<b style="color: var(--tm-accent);">Day / Night | Emission Scale settings:</b>

First thing to check is the Day/Night brightness, this can be changed via the `.ini` file:

```
[Player]
OverrideTableEmissionScale = 1
EmissionScale = 0.5
```
(First is the flag that says to override the brightness, the second is the brightness 0 to 1)

or via the table itself. Start the table, click return `<<` button. Go down to `Table Options` > `Day / Night` and use the flippers to edit.

<br>
<br>
<br>

<b style="color: var(--tm-accent);">LUTs</b>

LUTs are a feature on some tables that change the light profiles.

For the most part, if a table has LUTs options you can toggle them using the MagnaSave buttons. 

First, check the VBS to see if they support LUTs. Search for the term `LUT` and see if there are any results. 

While you are there, also check how the LUTs are changed. It's usually either left or right MagnaSave, or hold left MagnaSave and press right MagnaSave to toggle.

<br>

> [!TIP]
> If you dont see a .vbs file, extract it in the TM. [wiki guide here](https://github.com/LegendsUnchained/vpx-standalone-alp4k/wiki/%5B05%5D-%F0%9F%A7%A1-TM-%E2%80%90-Other-Features)

> [!TIP]
> To change the nudge buttons to MagnaSave, change them via the .ini file. [wiki guide here](https://github.com/LegendsUnchained/vpx-standalone-alp4k/wiki/%5B06%5D-%F0%9F%A7%A1-Table-.ini-file-(Table-Settings)#button-mapping-settings)

<br>
<br>

Once you find one you like, you want to save it. 

Typically, it will either be saved in the `.ini` file, or in the `.vbs` file as a default value. 

<br>
<br>

<b>VBS example (Hook):</b>
```
119 | Dim LUTset, DisableLUTSelector, LutToggleSound
120 | LUTset = 4
121 | DisableLUTSelector = 0  ' Disables the ability to change LUT option with magna saves in game when set to 1
122 | Table1.ColorGradeImage = "LUT" & LUTset & "_" & 8 - 1
```
Update `LUTset = 4` to change the default. 

<br>
<br>

<b>INI example (GOT):</b>
```
39 | [TableOption]
.. | ...
45 | LUT = 4.000000
```
Update `LUT = 4.000000` to change the default. 


<br>
<br>
<br>
<br>
<br>
<br>

![441229566-3c2b6374-337f-445a-9352-0501e2880361](https://github.com/user-attachments/assets/3fd3e2db-a822-4238-a410-71dd26c1d8ac)


## <b style="color: var(--tm-accent);">Table is missing Music / Flex.DMD / Ultra.DMD / PUP - Where do I put it?</b>

Anything that the table needs goes in its `File Manager/external/vpx-{table}/` folder. 

So if a table asks for a `Music/{folder name}/` folder then you put it in the `vpx-{table}` folder like `/external/vpx-{table}/Music/{folder name}/`

<br>
<br>

<b style="color: var(--tm-accent);">Example in the Blood Machines description:</b>

```
In order to fully enjoy the table and play it as it was designed to be played, 
you will need to purchase the awesome soundtrack by Carpenter Brut (about £5/$5/5e) 
and place the MP3s in your vpinball music directory:
C:\Visual Pinball\Music\BLOOD MACHINES OST
```

So for us, you'd put the MP3 files in: `File Manager/external/vpx-bloodmachines/Music/BLOOD MACHINES OST`


<br>
<br>
<br>
<br>
<br>
<br>

![441229566-3c2b6374-337f-445a-9352-0501e2880361](https://github.com/user-attachments/assets/3fd3e2db-a822-4238-a410-71dd26c1d8ac)


## <b style="color: var(--tm-accent);">Table says to 'Update Script' - How do I do that?</b>


Some tables require you to edit options / settings in the script. By 'script' they mean the `.vbs` script found inside every `.vpx` file. 

If your table doesn't have one inside their `File Manager/external/vpx-{table}/` folder, then you can extract it through the TM. 

Click on the `.vpx` file, and at the top right hit `VPX Tools` > `Extract VBS`. This will extract the `.vbs` file and add it to the folder. 

Once the file has been extracted, you can open it and search for the section you want. 

<br>
<br>

<b style="color: var(--tm-accent);">Example request from Total Nuclear Annihilation:</b>

Description ask you to: 
```
... then you must find and set bMusicOn to true in the script like this:
        Const bMusicOn = True
```

So for this, you'd extract the `.vbs` file, open it, hit 'Control + F' to open the search bar (or if that doesn't work, you can find the option in top right ` ⋮ ` > `find`) 

Then search for `Const bMusicOn = ` and change the value from `False` to `True`



<br>
<br>
<br>
<br>
<br>
<br>

![441229566-3c2b6374-337f-445a-9352-0501e2880361](https://github.com/user-attachments/assets/3fd3e2db-a822-4238-a410-71dd26c1d8ac)

## <b style="color: var(--tm-accent);">Table Won't Start - I Can Add Coins But No Lights</b>

This is always a ROM issue. 

Run through the below troubleshooting steps: 

1) <b style="color: var(--tm-accent);">You are missing a ROM</b> <br>
   Please re-install the table and make sure to include the ROM zip file <br>
   or add it manually into the `/external/vpx-{table}/pinmame/roms` folder

2) <b style="color: var(--tm-accent);">The ROM is incorrectly named</b> <br>
   Sometimes we see ROM zip files called `romname (1).zip` etc. <br>
   It is very important that the rom name is correct.<br>
   You can manually update the ROM name in the `/external/vpx-{table}/pinmame/roms` folder

3) <b style="color: var(--tm-accent);">The ROM file has been unzipped</b> <br>
   The ROM files must __never__ be unzipped. <br>
   Please reinstall with the correctly zipped ROM file.

4) <b style="color: var(--tm-accent);">The cGameName variable in the `.vbs` is wrong</b> <br>
   If you are adding a table yourself, you might use the correct ROM but the table `.vbs` is using a ROM alias.<br>
   That means that the `cGameName` variable in the `.vbs` is the wrong name. <br>
   Updating it in the `.vbs` will correct it.

5) <b style="color: var(--tm-accent);">You might need to start the table twice</b> <br>
   Some tables NEED a `.nvram` file, and on first launch it creates one <br>
   Try booting the machine a second time now that the ROM has created the `.nvram` file.

<br>
<br>
<br>
<br>
<br>
<br>

![441229566-3c2b6374-337f-445a-9352-0501e2880361](https://github.com/user-attachments/assets/3fd3e2db-a822-4238-a410-71dd26c1d8ac)

## <b style="color: var(--tm-accent);">Increase / Lower Volume</b>

To update the volume, you'll need a USB keyboard. 

If you need one, this one works great! Rii RK707 Keyboard/Game Controller [Amazon US](https://amzn.to/4fqC1oC) | [Amazon UK](https://www.amazon.co.uk/Rii-Multifunctional-Controller-Rechargeable-Vibration/dp/B0DHS43GW2/ref=sr_1_5?crid=T404AU16RBHE&dib=eyJ2IjoiMSJ9.ymfNMwmi9yWN1gZzs5NQuQ.rx0G0a0Zq1flLEXDpP2qRvBoNG_wXuO0MISNd-GxrI0&dib_tag=se&keywords=%28Backlit+Version%29Rii+RK707+3+in+1+Multifunctional+2.4GHz+Wireless+Portable+Game+Controller&qid=1741954502&sprefix=backlit+version+rii+rk707+3+in+1+multifunctional+2.4ghz+wireless+portable+game+controller+%2Caps%2C81&sr=8-5) | [Amazon CA](https://www.amazon.ca/Rii-Multifunctional-Controller-Rechargeable-Vibration/dp/B07STY21PS/ref=sr_1_1?crid=BMQNFLSCUUU3&dib=eyJ2IjoiMSJ9.aiStKTCkp2jQ2ST8VLR44qIEx4AVQTEyaMGT-EfYG6QAYnJMipmnFfbgdJQHIQNRoxm4Xk-Ul3bLVcrwhFiFP4d5kLnhRnnKmGaecUDE3hPaL97GLOfEOUBlkyX8OCbCYggz9_-vBtPSns9uFGr5cAj9R7MRxkJFYOkKzria8NDHSVxoS-Xm0x-eByQA2AdMBjJu34Yq0NT8Cy8LPtDGDhCdSkybSLaLTzrwqNRx5Lvuka3umY1kmzCMWnJzJKSpKuX-4gidNu2ZO0LCHgadTGBRqh_l2K9TiNMeIjFEy4WyXseziqCmqP-cwC19cM35tf53BVa8HvhWxblCwGgqz4ih3HDUHDG8LICz2BZhNWwEhYYj0tFGBUrNS4-d_UVrHOA_YTvrOWdDfpIgBjdecSARY2G593TLvdqa51_hpafTzWXO1cPUPZejEeXlnwrE.nmfWGVYUiSUqE4yMKNAdnkc4WsCtQS2pqiSaRuD_TQI&dib_tag=se&keywords=Backlit+Version+Rii+RK707+3+in+1+Multifunctional+2.4GHz+Wireless+Portable+Game+Controller&qid=1741954574&sprefix=backlit+version+rii+rk707+3+in+1+multifunctional+2+4ghz+wireless+portable+game+controller%2Caps%2C111&sr=8-1)

<br>
<br>

As well as the below guides, there is also a list of guides on altering the volume on different tables here: [vpforum tutorials](https://www.vpforums.org/index.php?app=tutorials&cat=9)

<br>

***

<b style="color: var(--tm-accent);">Bally / Midway / Williams:</b>

1\. Press END key to open coin door.

2\. Using the 8 and 9 keys, adjust the volume. The 8 key will lower the volume, while the 9 key will raise the volume.

3\. You may have to press END key to close the coin door.

***Note:*** There may be tables where the coin door is already open when the table loads, so you may not have to perform step 1. However, you will not get notification that the door is open. To check to see if the door is open, press either the 7 or 0 key. If the message appears to open the coin door to use the buttons, then press the end key to open the door.


***


<b style="color: var(--tm-accent);">Capcom:</b>

1\. Press 7 to enter menu system.

2\. Using the shift keys, cycle through the menus until you see Set Volume

3\. Press 1 to select that menu

4\. Using the shift keys, adjust the volume. Left Shift Key lowers the volume, Right Shift Key raises the volume

5\. To exit the menu system, press the 7 key once.

***

<b style="color: var(--tm-accent);">Data East / Early Segas:</b>

1\. Press 7 to enter the audits and adjustments menu

2\. Continue to press 7 until you see Expand Adjustments (or Expand Adjusts) in the DMD

3\. Press 1 to change option to Yes

4\. Continue to press 7 until you see Volume Adjustment or Background Music Volume in the DMD

5\. Press 1 to adjust the volume percentage. You can either set it to OFF, or to 25%, 50%, 75%, 100%

6\. Either continually press 7 to go through all the menu options to reset the table and save changes, or press F3.

***

<b style="color: var(--tm-accent);">Sega / Stern:</b>

1\. Using the 8 and 9 keys, adjust the volume. 

2\. The 9 key lowers the volume, the 8 key raises the volume (You may have to press the 9 key first to be able to adjust the volume)

***

<b style="color: var(--tm-accent);">Alvin G tables:</b>

1\. Using the 9 and 0 (zero) keys, adjust the volume. The 0 key lowers the volume, the 9 key raises the volume

2\. Wait until you see GAME OVER in DMD to play with the new settings

***Note:*** for these tables, this procedure will work if you use the ROM based sound. If you use the emulated sound that is included with these tables, you will NOT be able to adjust the volume 

<br>
<br>
<br>
<br>
<br>
<br>

![441229566-3c2b6374-337f-445a-9352-0501e2880361](https://github.com/user-attachments/assets/3fd3e2db-a822-4238-a410-71dd26c1d8ac)

## <b style="color: var(--tm-accent);">Configure nudge buttons as magnasave</b>

Rebind the left and right nudge buttons using the following configuration in the ini:
```
[Player]
JoyLTiltKey                     = 0
JoyRTiltKey                     = 0
JoyLMagnaSave                   = 14
JoyRMagnaSave                   = 15
```
[Example](https://github.com/LegendsUnchained/vpx-standalone-alp4k/blob/main/external/vpx-grandlizard/table.ini)

<br>
<br>
<br>
<br>
<br>
<br>

![441229566-3c2b6374-337f-445a-9352-0501e2880361](https://github.com/user-attachments/assets/3fd3e2db-a822-4238-a410-71dd26c1d8ac)

## <b style="color: var(--tm-accent);">Plunger is weak</b>

Adjust the strength of the plunger object in the script:
```
Plunger.MechStrength = 150
```

You may need a different name than `Plunger` depending on how the table is built. Look for the plunger object on the playfield.

<br>
<br>

If you need to increase the strength of an auto-plunger then you can do something similar in the vbs:

```
dim plungerIM
Set plungerIM = New cvpmImpulseP  ' <-- Just example to look out for

plungerIM.Strength = 75   ' <-- Change strength here!
```

<br>
<br>
<br>
<br>
<br>
<br>

![441229566-3c2b6374-337f-445a-9352-0501e2880361](https://github.com/user-attachments/assets/3fd3e2db-a822-4238-a410-71dd26c1d8ac)

## <b style="color: var(--tm-accent);">How do I add altsound / altcolor?</b>

Alts, sound and color, always go: vpx-tablename/pinmame/alt(color/sound)/romname

In order to use an AltSound it needs to be enabled in the tablename.ini under the Standalone header. If [Standalone] does not exist, please create it.

```
[Standalone]
AltSound = 1
```

<br>
<br>
<br>
<br>
<br>
<br>
<br>

![bg](https://github.com/user-attachments/assets/472228ae-ab21-4f82-bdcc-a3c9ab88ffeb)

# <b style="color: var(--tm-accent);">Backglass FAQs:</b>


<br>

## <b style="color: var(--tm-accent);">I want to display the backglass at the appropriate aspect ratio</b>

Add configuration to override the b2s size in the ini:
```
[Standalone]
B2SBackglassX = 5400
B2SBackglassWidth = 1201
```

Open the b2s in an editing tool (e.g. [B2SBackglassDesigner](https://github.com/vpinball/b2s-designer)) to determine the correct sizes. Center the image using a `1920` width.

[Example](https://github.com/LegendsUnchained/vpx-standalone-alp4k/blob/main/external/vpx-frontier/table.ini)

<br>
<br>
<br>
<br>
<br>
<br>

![441229566-3c2b6374-337f-445a-9352-0501e2880361](https://github.com/user-attachments/assets/3fd3e2db-a822-4238-a410-71dd26c1d8ac)

## <b style="color: var(--tm-accent);">Part of my backglass is missing</b>

Try turning on the b2s grill by adding the following to the ini:
```
[Standalone]
B2SHideGrill = 0
```

<br>
<br>
<br>
<br>
<br>
<br>

![441229566-3c2b6374-337f-445a-9352-0501e2880361](https://github.com/user-attachments/assets/3fd3e2db-a822-4238-a410-71dd26c1d8ac)

## <b style="color: var(--tm-accent);">FullDMD is not working</b>

Try adding the following to the ini:
```
[Standalone]
B2SHideB2SDMD              = 0
B2SHideB2SBackglass        = 0
B2SHideDMD                 = 0
B2SDMDRotation             = 1
PinMAMEWindow              = 0
```

The key here is PinMAMEWindow = 0.
That's what's been hiding the B2SDMD.

The last 2 lines are 100% required

<br>
<br>
<br>
<br>
<br>
<br>

![bg](https://github.com/user-attachments/assets/472228ae-ab21-4f82-bdcc-a3c9ab88ffeb)

# <b style="color: var(--tm-accent);">DMD FAQs:</b>

<br>

## The DMD lags or doesn't update sometimes or if the table has a PuP-Pack

For the DMD try turning backglass threading off. It may impact performance, but can improve stability.
If the table has a PuP-Pack, enabling this option is essential; otherwise, the table may begin to stutter and hang.

```
[Standalone]
WindowRenderMode = 0
```

[Example](https://github.com/LegendsUnchained/vpx-standalone-alp4k/blob/25c3813a14473b1e4173565f2ff064aa2fa64448/external/vpx-jpmetallica/JP's%20Metallica%20Pro%20(Stern%202013).ini#L2)

<br>
<br>
<br>
<br>
<br>
<br>

![441229566-3c2b6374-337f-445a-9352-0501e2880361](https://github.com/user-attachments/assets/3fd3e2db-a822-4238-a410-71dd26c1d8ac)

## <b style="color: var(--tm-accent);">I want to hide the DMD as it is duplicated on the backglass</b>

**Note: This will not work on every table. If it doesn't work then there's nothing you can do.**

First, you will need to edit the VBS file. So if you haven't got one yet for this table - make sure to extract it via the [Extract VBS file tool](https://github.com/LegendsUnchained/vpx-standalone-alp4k/wiki/%5B03%5D-Table-Manager#extract-vbs-file)

Next, open the VBS file, search for `Table1_Init` (or similar)

And add the line `.hidden = 1` to the list of settings for that tables initialization. 

<img width="843" alt="Screenshot_2025-03-16_at_10 03 26_PM" src="https://github.com/user-attachments/assets/97efcf8f-46eb-404c-b663-7fd6d2dc6204" />

<br>
<br>
<br>
<br>
<br>
<br>

![441229566-3c2b6374-337f-445a-9352-0501e2880361](https://github.com/user-attachments/assets/3fd3e2db-a822-4238-a410-71dd26c1d8ac)

## <b style="color: var(--tm-accent);">How to add a custom DMD image to an empty DMD</b>

If your DMD is empty (i.e. the table uses backglass scoring) then you will see the default 'Legends Unchained' logo as the image.

If you would like to replace this with another image, just add a `dmd.png` file to your `external/vpx-table` folder!

The `dmd.png` image must:
- Be lowercase
- An Image size of 1920 x 1200
- Live right on the `vpx-table` folder root: `external/vpx-table/dmd.png`

Be sure to check the repo folders for a `dmd.png` file you can add to your table!

_Examples:_

![20250315_205202](https://github.com/user-attachments/assets/ef202cfa-a561-46f3-a400-292db7214389)

<br>
<br>
<br>
<br>
<br>
<br>

![441229566-3c2b6374-337f-445a-9352-0501e2880361](https://github.com/user-attachments/assets/3fd3e2db-a822-4238-a410-71dd26c1d8ac)
 
## <b style="color: var(--tm-accent);">My DMD is cut off on the left side</b>

`DMDLeftOffset` and `DMDRightOffset` can be defined under `[Standalone]` with pixel values.

First of all, you need a `Default_VPinballX.ini` in the root of your USB drive.

Open `File Manager` in the sidebar. At the USB root, use `New file` to create `Default_VPinballX.ini` if it does not already exist. Double-click it to open the editor.

<img alt="global ini location" src="https://raw.githubusercontent.com/wiki/LegendsUnchained/vpx-standalone-alp4k/images/table-manager/global-ini-location.png" />

<br>
<br>

Once you have your default ini, add the below lines to the top of the file, directly under `[Standalone]`

```
[Standalone]
DMDLeftOffset = 15
DMDRightOffset = 0
```

<img alt="global ini editor" src="https://raw.githubusercontent.com/wiki/LegendsUnchained/vpx-standalone-alp4k/images/table-manager/global-ini-editor.png" />

<br>
<br>
<br>

This will make your DMD image start 15 pixels further to the right. 

Edit this value until you are happy on your machine!


<br>
<br>
<br>
<hr>

[Back to the top](#top)

<a id="bottom"></a>

<br>
<br>