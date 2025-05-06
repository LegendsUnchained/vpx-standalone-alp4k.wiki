**Table of Contents**
- [Table](#table)  
   - [Configure nudge buttons as magnasave](#configure-nudge-buttons-as-magnasave)  
   - [Plunger is weak](#plunger-is-weak)  
   - [How do I add altsound / altcolor?](#how-do-i-add-altsound--altcolor)  
- [Backglass](#backglass)  
   - [I want to display the backglass at the appropriate aspect ratio](#i-want-to-display-the-backglass-at-the-appropriate-aspect-ratio)  
   - [Part of my backglass is missing](#part-of-my-backglass-is-missing)  
- [DMD](#dmd)
   - [The DMD lags or doesn't update sometimes or if the table has a PuP-Pack](#the-dmd-lags-or-doesnt-update-sometimes-or-if-the-table-has-a-pup-pack)
   - [I want to hide the DMD as it is duplicated on the backglass](#i-want-to-hide-the-dmd-as-it-is-duplicated-on-the-backglass)
   - [How to add a custom DMD image to an empty DMD](#how-to-add-a-custom-dmd-image-to-an-empty-dmd)
   - [My DMD is cut off on the left side](#my-dmd-is-cut-off-on-the-left-side)

<br>


# Table

## Configure nudge buttons as magnasave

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

## Plunger is weak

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

## How do I add altsound / altcolor?

Alts, sound and color, always go: vpx-tablename/pinmame/alt(color/sound)/romname

In order to use an AltSound it needs to be enabled in the tablename.ini under the Standalone header. If [Standalone] does not exist, please create it.

```
[Standalone]
AltSound = 1
```

<br>

# Backglass

## I want to display the backglass at the appropriate aspect ratio

Add configuration to override the b2s size in the ini:
```
[Standalone]
B2SBackglassX = 5400
B2SBackglassWidth = 1201
```

Open the b2s in an editing tool (e.g. [B2SBackglassDesigner](https://github.com/vpinball/b2s-designer)) to determine the correct sizes. Center the image using a `1920` width.

[Example](https://github.com/LegendsUnchained/vpx-standalone-alp4k/blob/main/external/vpx-frontier/table.ini)

<br>

## Part of my backglass is missing

Try turning on the b2s grill by adding the following to the ini:
```
[Standalone]
B2SHideGrill = 0
```

<br>

## FullDMD is not working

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

# DMD

## The DMD lags or doesn't update sometimes or if the table has a PuP-Pack

For the DMD try turning backglass threading off. It may impact performance, but can improve stability.
If the table has a PuP-Pack, enabling this option is essential; otherwise, the table may begin to stutter and hang.

```
[Standalone]
WindowRenderMode = 0
```

[Example](https://github.com/LegendsUnchained/vpx-standalone-alp4k/blob/25c3813a14473b1e4173565f2ff064aa2fa64448/external/vpx-jpmetallica/JP's%20Metallica%20Pro%20(Stern%202013).ini#L2)

<br>

## I want to hide the DMD as it is duplicated on the backglass

**Note: This will not work on every table. If it doesn't work then there's nothing you can do.**

First, you will need to edit the VBS file. So if you haven't got one yet for this table - make sure to extract it via the [Extract VBS file tool](https://github.com/LegendsUnchained/vpx-standalone-alp4k/wiki/%5B03%5D-Table-Manager#extract-vbs-file)

Next, open the VBS file, search for `Table1_Init` (or similar)

And add the line `.hidden = 1` to the list of settings for that tables initialization. 

<img width="843" alt="Screenshot_2025-03-16_at_10 03 26_PM" src="https://github.com/user-attachments/assets/97efcf8f-46eb-404c-b663-7fd6d2dc6204" />

<br>
<br>

## How to add a custom DMD image to an empty DMD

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
 
## My DMD is cut off on the left side

`DMDLeftOffset` and `DMDRightOffset` can be defined under `[Standalone]` with pixel values.

First of all, you need a `Default_VPinballX.ini` in the root of your USB drive.

In the Table Manager, create a new file called `Default_VPinballX.ini` directly in the root of the drive.

<img width="600" alt="Screenshot 2025-03-17 130122" src="https://github.com/user-attachments/assets/bbbb41fb-7ff4-41c4-a79d-c3cfc4ba42a5" />

<br>
<br>

Once you have your default ini, add the below lines to the top of the file, directly under `[Standalone]`

```
[Standalone]
DMDLeftOffset = 15
DMDRightOffset = 0
```

<img width="500" alt="Screenshot 2025-03-17 172447" src="https://github.com/user-attachments/assets/97211490-c2eb-4475-89b2-cc95e9019324" />

<br>
<br>
<br>

This will make your DMD image start 15 pixels further to the right. 

Edit this value until you are happy on your machine!


<!--

<br>

If you would like to know the exact values to set these settings to, you can download the below image `dmd_alignment.png`

Add this file to a table that doesn't have a DMD (Hardbody, Robocop, Mousin' Around etc), making sure to rename it to exactly `dmd.png`.

Use the line position (not the number text) to find the nearest line to the edge that isn't cutoff.

The left side number will give you your `DMDLeftOffset`, and the right will give you your `DMDRightOffset`

![dmd_alignment](https://github.com/user-attachments/assets/bae83641-0bab-40ec-b40a-5e3a1a9694d9)

--!>
<br>
