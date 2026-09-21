<a id="top"></a>
**Table of Contents**

- [How do you edit the settings on a table?](#how-do-you-edit-the-settings-on-a-table) <br>

- &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Within the table - the pause menu](#within-the-table---the-pause-menu) <br>

- &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Within the Table Manager - in the .ini file](#within-the-table-manager---in-the-ini-file) <br><br>

- [Resolution settings](#resolution-settings) <br>

- &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[BackBufferScale] - How to gain performance or increase resolution](#backbufferscale---how-to-gain-performance-or-increase-resolution) <br>

- &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[MaxTexDimension] - How to set max resolution](#maxtexdimension---how-to-set-max-resolution) <br>

- &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[AAFactor] - Performance](#AAFactor---Performance) <br>

- &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[FXAA] - How to set anti aliasing](#fxaa---how-to-set-anti-aliasing) <br><br>

- [Update Ball Image](#update-ball-image)  <br>

- [Resume Countdown Timer](#resume-countdown-timer) <br><br>

- [POV](#pov) <br>

- &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [How to Edit the POV](#how-to-edit-the-pov) <br>

- &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Getting a Good POV](#getting-a-good-pov) <br><br>

- [Brightness](#Brightness) <br>

- [Set coin button to multiple coins](#set-coin-button-to-multiple-coins) <br>

- [Button mapping settings](#button-mapping-settings) <br>

- [Make Table DMD Fullscreen](#make-table-dmd-fullscreen) <br>


[Jump to the bottom](#bottom)

<br>

![bg](https://github.com/user-attachments/assets/460cbd52-203a-4416-a2a2-2acee5bad0b0)

# How do you edit the settings on a table?

<br>

## <b style="color: var(--tm-accent);">Within the table - the pause menu</b>

If you press the return button <span style="
    background: red;
    border-radius: 50px;
    font-weight: bold;
    font-family: fantasy;
    padding: 5.6px;
    margin-left: 5px;
    margin-right: 5px;
">&lt;&lt;</span> while you are in a table, a pause menu appears with various tabs to table settings. Once you've edited a setting, scroll up to the save icon and press it to save.


<img alt="drm_0_191-2026-09-18T10-37-17" src="https://github.com/user-attachments/assets/9fc82eb5-2789-42b2-9349-9735d732deba" />


<br>
<br>
<br>
<br>
<br>
<br>

## <b style="color: var(--tm-accent);">Within the Table Manager - in the .ini file</b>


The table .ini file is where all the table settings are stored. This includes POV settings, resolution settings, button mapping, dmd settings etc.

There are multiple `.ini` files that VPXS use, but only one that we would want to edit. 

Open `File Manager > external > vpx-table`. The `.ini` file that you want to edit has the _same name as your `.vpx` file_, but with the `.ini` extension. 

If a `VPinballX.ini` file is also present, do not edit that file!


<img alt="Which ini to update" src="https://github.com/user-attachments/assets/27504d62-76f1-453c-bbd5-7c4969c6a9bc" />


<br>
<br>
<br>
<br>
<br>
<br>


![441229566-3c2b6374-337f-445a-9352-0501e2880361](https://github.com/user-attachments/assets/879cfd93-3517-490e-93e8-866a88404a13)

# Set Global Settings? 

You can set global settings via a `Default_VPinballX.ini` file in the root of your drive (`File Manager` home screen). <br> 

In your `File Manager`, create new file and name it exactly `Default_VPinballX.ini`. <br>

In there, you can add any settings you want to apply to all tables. 

<br>

> [!WARNING]  
> Please keep this file as empty as possible. <br>
> Only settings you genuinely need global (i.e. button mappings for broken buttons etc) <br>
> Having too many items in here can break future VPXS bundle updates.

<br><br>

<img width="1760" height="1029" alt="Untitled" src="https://github.com/user-attachments/assets/29da4b3e-f1ea-4af4-b7b3-60a83a02c4eb" />

<br><br>

<img width="1760" height="1032" alt="Untitled2" src="https://github.com/user-attachments/assets/a51d92c5-0091-4a62-a0a0-6a818805cce4" />


<br>
<br>
<br>
<br>
<br>
<br>

![441229566-3c2b6374-337f-445a-9352-0501e2880361](https://github.com/user-attachments/assets/879cfd93-3517-490e-93e8-866a88404a13)

# Resolution settings

The below fields controls the resolution of the table. 

```
[Standalone]
BackBufferScale = 0.5

[Player]
MaxTexDimension = 3072
FXAA = 1
```

## [BackBufferScale] - How to gain performance or increase resolution

`BackBufferScale` is the field that scales up or down the total resolution displayed. 

| BackBufferScale | Resolution (w/ default [MaxTexDimension]) | Graphics | Performance
|---|---|---|---|
| 1.000000 | Max Resolution | Best Graphics | Worst Performance |
| 0.833333 | 3200x1800 | Amazing Graphics | Big hit to Performance |
| 0.666666 | 2560x1440 | Better Graphics | Slight hit to Performance |
| 0.500000 | 1920x1080 | Default Graphics | Default  Performance |
| 0.416666 | 1600x900 | Slight hit to Graphics | Better Performance |
| 0.355729 | 1366x768 | Big hit to Graphics | Amazing Performance |
| 0.333333 | 1280x720 | Worst Graphics | Best Performance |


If set to 1, then tables will display in 4K. 

0.5 is the default we use for VPX standalone.

_Setting this setting, to one of the values above that is below 0.5, is a really good way to gain additional FPS._

<br>

## [MaxTexDimension] - How to set max resolution

`MaxTexDimension` is the maximum resolution at which textures will display. 2048 and 4096 are also valid settings, but things start getting pretty fuzzy at 2048. This doesn't have a huge impact directly on performance, but setting it below 4096 does seem to improve frame consistency, and will get some tables to run without locking up which would otherwise. 

<br>

## [AAFactor] - Performance

You can lower the anti anliasing via this setting. 

It's defaulted to 1, and lowering it can help with FPS. I would keep it at 0.9 or above. 0.8 if you need to push it.

```
[Player]
AAFactor = 0.95
```

<br>

## [FXAA] - How to set anti aliasing

`FXAA` is the anti aliasing. the below list are the available settings:
- 0 - Disabled
- 1 - Fast FXAA
- 2 - Standard FXAA
- 3 - Quality FXAA
- 4 - Fast NFAA
- 5 - Standard DLLA
- 6 - Quality SMAA

Note: Some tables actually run _better_ with FXAA set to 1 rather then 0! So make sure to double check which setting is the fastest on the table you are testing.

<br>
<br>
<br>
<br>

![441229566-3c2b6374-337f-445a-9352-0501e2880361](https://github.com/user-attachments/assets/879cfd93-3517-490e-93e8-866a88404a13)

# _Update Ball Image_

The ball image a table uses can be updated to your preference by including the specific ball image in /external/balls.

Once you have a ball image you want uploaded to the folder, you can choose the ball you want in the Graphics menu in the InGameUI. 

<img width="507" height="152" alt="image" src="https://github.com/user-attachments/assets/f6a2c4b0-ec13-49af-9a97-a67c0b442170" />

Once you save, the ini entry in the table folder will look like the following (this example uses `ball_HDR.png` for reference):
```
[Player]
OverwriteBallImage = 1
BallImage = /media/usb0/external/balls/ball_HDR.png
```
If you want to use the same ball universally, copy the entry from the table specific ini to Default_VPinballX.ini in the root of the USB drive.


You can download a ball image from VPUniverse or VPForums, like here: 
[HD ball graphic v1.3 by baloo42](https://www.vpforums.org/index.php?app=downloads&showfile=10883)

Or, to extract a ball image from another table:
1) Open Visual Pinball on your PC 
2) Open table (vpx file) that has the ball image you want
3) Go into 'Image Manager'
4) Find the ball image 
5) Extract



<br>
<br>
<br>
<br>


![441229566-3c2b6374-337f-445a-9352-0501e2880361](https://github.com/user-attachments/assets/879cfd93-3517-490e-93e8-866a88404a13)

# _Resume Countdown Timer_

Pause menu now has a countdown timer when you un-pause. 

Defaults to 5 seconds, but is configurable under:

```
[Player] 
PauseResumeCountdownSeconds =
```

<br>
<br>
<br>
<br>

![441229566-3c2b6374-337f-445a-9352-0501e2880361](https://github.com/user-attachments/assets/879cfd93-3517-490e-93e8-866a88404a13)

# _POV_

<br>

## _How to Edit the POV_

The below video does a great job of running through how to edit a tables POV:

[YOUTUBE: ♥️ EASY ♥️ How to Adjust POV in VPX 10.8 Visual Pinball - VP Wizards](https://www.youtube.com/watch?v=OWdrp5cSaMk)

<br>

The basics are: 
- While a table is running, plug in a keyboard and press F12. <br>
   That brings up the table settings menu. 

- Press the left and right `shift` keys to change the values/page number up or down.

- Press the left and right `control` keys to move up and down the menu items.

- Press the `1` key, or `Start` on the cab, to save the file.

<br>
<br>

## _Getting a Good POV_

The below photos of a real pinball machine are a good illustration of what we are looking for in a POV. The playfield disappears away from you towards a vanishing point, creating a keystone shape. That still happens in lesser degrees if you pull the rails up parallel, but that's not really a realistic POV most of the time because pinball playfields have depth and lcd screens do not. Then, you kind of fiddle with each table because they may have features that you want to be sure are visible. For instance, Megadeth would just not be the same if you were only looking at the top of Vic's head instead of that handsome mug. 

To add a little more detail, we have chosen to prefer Cam 2 POV in wizard tables because unlike the legacy view, they do not warp the features of the table as the POV is adjusted. The legacy (and still default POV) 'physically' alters the table as you move it around and can really screw shots up. Lanes may become narrower or distorted, etc. 

So, in Cam 2, you are essentially given a 3d object for which you can stretch the X and Y, or raise and lower the front or the back of the cabinet, effectively adjusting the appearance of its pitch, and that keystoning happens as a practical and realistic result. There is a little more than that, but that's the gist and the most of it. So, commonly, you end up with the side rails. If the table has side art, that helps conceal some of the narrowing of the table. If we can hide the top rails, often we (mostly) will. But  usually it's going to look like your Megadeth example to some degree. 

<img width="1600" src="https://github.com/user-attachments/assets/cac49b3f-8087-42ab-b176-62d90902f2db" />

<br>
<br>
<br>
<br>
<br>
<br>

![441229566-3c2b6374-337f-445a-9352-0501e2880361](https://github.com/user-attachments/assets/879cfd93-3517-490e-93e8-866a88404a13)


# Brightness

```
[Player]
OverrideTableEmissionScale = 1
EmissionScale = 0.5
```

First is the flag that says to override the brightness, the second is the brightness 0 to 1

<br>
<br>
<br>
<br>

![441229566-3c2b6374-337f-445a-9352-0501e2880361](https://github.com/user-attachments/assets/879cfd93-3517-490e-93e8-866a88404a13)

# Set coin button to multiple coins

You can swap the button mapping for the AtGames button to `JoyAddCredit2Key` to have multiple coins be added through one button push.

```
[Player]
JoyAddCreditKey = 
JoyAddCredit2Key = 1
```

First is the flag that says to override the brightness, the second is the brightness 0 to 1

<br>
<br>
<br>
<br>

![441229566-3c2b6374-337f-445a-9352-0501e2880361](https://github.com/user-attachments/assets/879cfd93-3517-490e-93e8-866a88404a13)

# Button mapping settings

The standard buttons used by the 4KP while in a VPXS table can be remapped, by adding the below lines to your tables `.ini` file.

ALP 4KP button id's are as follows:

- Left Flipper: 10

- Left Nudge: 14

- Right Flipper: 11

- Right Nudge: 15

- DPad Up: 6

- DPad Down: 3

- DPad Left: 8

- DPad Right: 9

- Front Nudge: 12

- Start Button: 2

- AtGames Button: 1

- Rewind Button: 13

- A: 

- X: 12

- B: 4

- Y:

- C: 15

- Z: 11


To remap an existing button, set the current mapping to 0 then assign the button elsewhere.

For example, to remap the left and right nudge buttons to left and right magnasave you need to unmap the current mapping of `JoyLTiltKey` and `JoyRTiltKey` in order to move the mapping to `JoyLMagnaSave` and `JoyRMagnaSave`.

```
[Player]
JoyLTiltKey = 0
JoyRTiltKey = 0
JoyLMagnaSave = 14
JoyRMagnaSave = 15
```

Below is a full list of joykey settings:

```
[Player]
JoyLFlipKey = 
JoyRFlipKey = 
JoyStagedLFlipKey = 
JoyStagedRFlipKey = 
JoyPlungerKey = 
JoyAddCreditKey = 
JoyAddCredit2Key = 
JoyLMagnaSave = 
JoyRMagnaSave = 
JoyStartGameKey = 
JoyFrameCount = 
JoyVolumeUp = 
JoyVolumeDown = 
JoyLTiltKey = 
JoyCTiltKey = 
JoyRTiltKey = 
JoyMechTiltKey = 
JoyDebugKey = 
JoyDebuggerKey = 
JoyCustom1 = 
JoyCustom2 =  
JoyCustom3 =  
JoyCustom4 =  
JoyPMBuyIn =  
JoyPMCoin3 =  
JoyPMCoin4 =  
JoyPMCoinDoor = 
JoyPMCancel = 
JoyPMDown = 
JoyPMUp = 
JoyPMEnter =  
JoyLockbarKey = 
JoyTableRecenterKey = 
JoyTableUpKey = 
JoyTableDownKey = 
JoyPauseKey = 
JoyTweakKey = 
JoyExitGameKey = 
```

<br>
<br>
<br>
<br>

![441229566-3c2b6374-337f-445a-9352-0501e2880361](https://github.com/user-attachments/assets/879cfd93-3517-490e-93e8-866a88404a13)

# Make Table DMD Fullscreen

You can edit the size of the DMD screen by using the `...WindowWidth` and `...WindowHeight` settings.

If you want the DMD to be full screen, set the width to `1920` and the height to `1200`. Just a warning though, it will stretch the image.

```
[Standalone]
FlexDMDWindowWidth = 1920
FlexDMDWindowHeight = 1200
PinMAMEWindowWidth = 1920
PinMAMEWindowHeight = 1200
```


<br>
<br>
<br>
<hr>


[Back to the top](#top)

<a id="bottom"></a>

<br>
<br>