<a id="top"></a>
**Table of Contents**
- [DMD Customisation](#dmd-customisation)  
   - [Colour DMD](#colour-dmd)  
      - [Full Colour ROM / Serum Files](#full-colour-rom--serum-files)
      - [Change the Colour from Orange](#change-the-colour-from-orange)
   - [How to add a custom DMD image to an empty DMD](#how-to-add-a-custom-dmd-image-to-an-empty-dmd)   <br><br>
- [Loading Screen](#loading-screen)  
   - [Button Labels](#button-labels)  

[Jump to the bottom](#bottom)

<br>

![bg](https://github.com/user-attachments/assets/30fbbfb1-643e-4c66-84cb-b793a723dae3)

# DMD Customisation


## Colour DMD


### Full Colour ROM / Serum Files

VPXS currently is only compatible with 'Serum' colour ROM files.

All the serum files can be found here: [VP Universe - Serums](https://vpuniverse.com/files/category/173-serum-dmd-colorizations/)

If you are adding a table via the Table Manager, their will be a input for 'Serum'.

If you are adding a serum file to a table that you already have installed on your USB:

1) Open Table Manager
2) Browse to the `vpx-table` folder via the 'USB Root' tab.
3) In the `pinmame` folder, add or navigate to a folder called `altcolor`
4) In the `altcolor` folder, add a folder with the same name as your rom. You can find the rom name via `external/vpx-table/pinmame/roms`
5) In the folder that has the same name as the rom, add your `.cRZ` file. This should also have the same name as the rom.

An example on the 'Creature From The Black Lagoon' table: `external/vpx-24/pinmame/altcolor/cftbl_l4/cftbl_l4.cRZ`

<img width="600" src="https://github.com/user-attachments/assets/838909fb-62da-4bea-bad4-f559f56e5ad5"/>


<br>
<br>
<br>

### Change the Colour from Orange

The default orange on standard ROM games can be updated via a config file!

If you installed your table via the wizard, you should already have the coloured dmd.

If you manually installed the table, then you can update your ROM colour by going to:

`external/vpx-table/pinmame/ini/romname.ini`

And in that file, update the `dmd_red`, `dmd_green`, and `dmd_blue` colours. Each of these RGB can be a value between 0-255.

An example is Godzilla, in the file `external/vpx-godzilla/pinmame/ini/godzilla.ini` I have changed the RGB to green:

```
[settings]
cheat=0
sound=1
dmd_red=7
dmd_green=168
dmd_blue=36
```

Which then looks like this:

<img width="600" src="https://github.com/user-attachments/assets/4e30ec53-5054-4c5a-b66f-a1f7ddf047e0"/>

<br>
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

<img width="800" src="https://github.com/user-attachments/assets/cbbe481e-634e-45d5-9433-b08491c611cf" />

<br>
<br>
<br>
<br>
<br>
<br>

![bg](https://github.com/user-attachments/assets/30fbbfb1-643e-4c66-84cb-b793a723dae3)

# Loading Screen

## Button Labels

You can change the button labels that appear during the tables loading screen via a file!

All you need to do is add a `launcher.cfg` file to the root of your `vpx-table` folder.

The `launcher.cfg` file looks like this:

```
[buttonLabels]
dpadUp = "Up"
dpadDown = "Down"
dpadLeft = "Left"
dpadRight = "Right"
leftFlipper = "Left Flipper"
rightFlipper = "Right Flipper"
leftNudge = "Left Nudge"
rightNudge = "Right Nudge"
nudge = "Nudge"
start = "Start"
menu = "Menu"
```

So for deadpool, we added a `launcher.cfg` file to `external/vpx-deadpool`, and edited it like so:

<img height="500" src="https://github.com/user-attachments/assets/bf8a5408-be52-4013-85fd-eebf2c0bb98a" />

<br>
<br>
<br>
<hr>

[Back to the top](#top)

<a id="bottom"></a>

<br>
<br>