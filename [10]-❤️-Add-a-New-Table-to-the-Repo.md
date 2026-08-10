<a id="top"></a>
**Table of Contents**
- [Video Guides](#Video-Guides)
   - [Adding a table to the repository - Start to Finish](#adding-a-table-to-the-repository---start-to-finish) 
   - [How to Branch - Make Multiple PRs At Once](#how-to-branch---make-multiple-prs-at-once)  <br><br>
- [Text Guides](#Text-Guides)
   - [Finding a table image wheel](#finding-a-table-image-wheel) 
   - [How to add a table preview to your readme](#how-to-add-a-table-preview-to-your-readme)
   - [File naming for the repo](#file-naming-for-the-repo) <br><br>
- [Table Submission Guidelines](#table-submission-guidelines)

[Jump to the bottom](#bottom)

<br>

![bg](https://github.com/user-attachments/assets/0d9121a5-9209-4da8-a191-dfea58e49c53)


# Video Guides

## Adding a table to the repository - Start to Finish

<img src="https://github.com/user-attachments/assets/a38f8e2c-fb05-4867-8a73-ddf1cd95deb8" width=400/>

<a href="https://youtu.be/ngTW_oqcLY0&t=0s" target="_blank">YouTube Tutorial (Ominous Osie)</a>

This tutorial is for slightly more advanced users of the VPXs 4KP beta.
Once you've added a new table to your USB and tested it, this will help you in adding that table to the main repository!

Git downloads:
[Windows](https://git-scm.com/downloads/win) |
[Mac](https://git-scm.com/downloads/mac)

Git Desktop downloads:
[Windows](https://desktop.github.com/download/) |
[Mac (link at the bottom right)](https://desktop.github.com/download/)

VPXs Git Repo:
[Repo](https://github.com/LegendsUnchained/vpx-standalone-alp4k)


Spreadsheet:
[Google Docs](https://docs.google.com/spreadsheets/d/1YBW6Nih8Bsv3ItOTvjND4qxfh6YR3Wzx6FlUenbT660/edit?usp=sharing)

<br>
<br>

<!-- THIN GAP -->
<p align="center">
<picture>
  <source media="(max-width: 500px)" srcset="https://github.com/user-attachments/assets/70b754a7-b970-4894-88ae-3fa77f748ee8">
  <img src="https://github.com/user-attachments/assets/3f8807f4-8edc-4de7-b857-5de3e8786a63" alt="steps">
</picture>
</p>

## How to Branch - Make Multiple PRs At Once

<img src="https://github.com/user-attachments/assets/2b78b1a8-ea60-4972-ab77-2623b8e98c6f" width=400/>

<a href="https://www.youtube.com/watch?v=jSyuO22nOUE&t=0s" target="_blank">YouTube Tutorial (Ominous Osie)</a>

This tutorial is for slightly more advanced users of the VPXS 4KP beta, this one goes through branching - so that you can add multiple tables at once!

<br>
<br>
<br>
<br>

![bg](https://github.com/user-attachments/assets/0d9121a5-9209-4da8-a191-dfea58e49c53)

# Text Guides

## Finding a table image wheel

There is a massive list of pre-made VPX table wheel images that can be found here: 
- [Bla1ze - Pre-made GL Wheel images (MEGA)](https://mega.nz/folder/K0x3iBYL#lWAAxZfJ0aA_8PLbIcVIkQ) 
- [pointdablame - Pre-made GL Wheel images (Google Drive)](https://drive.google.com/drive/u/0/folders/1C4mptmF94NKMvGRwY6Ev48nQWZPV1Sn3)

<br>
<br>


<!-- THIN GAP -->
<p align="center">
<picture>
  <source media="(max-width: 500px)" srcset="https://github.com/user-attachments/assets/70b754a7-b970-4894-88ae-3fa77f748ee8">
  <img src="https://github.com/user-attachments/assets/3f8807f4-8edc-4de7-b857-5de3e8786a63" alt="steps">
</picture>
</p>

## How to add a table preview to your readme

To add the image, first go to the VPX table download page, and download the preview image from there.

Next, copy that into the `/images` folder in the root of your local fork of the repo, and give it an appropriate name like `vpx-[table]-preview.png` etc

Lastly, go into the README.md file in the vpx-table folder for this table and update the preview image link:

`![Table Preview](../../images/vpx-[table]-preview.png)`

<br>
<br>


<!-- THIN GAP -->
<p align="center">
<picture>
  <source media="(max-width: 500px)" srcset="https://github.com/user-attachments/assets/70b754a7-b970-4894-88ae-3fa77f748ee8">
  <img src="https://github.com/user-attachments/assets/3f8807f4-8edc-4de7-b857-5de3e8786a63" alt="steps">
</picture>
</p>

## File naming for the repo


The repo has specific naming requirements in order to work with the Legends Unchained Table Manager.

Please ensure your files are named:

| File Name | Required | Description |
|:---------:|:--------:|:-----------:|
| launcher.png | :white_check_mark: | The image used by the AtGames Launcher UI |
| table.yml | :white_check_mark: | Wizard config YAML |
| backglass.png | :x: | Backglass image to use during loading |
| dmd.png | :x: | DMD image to use during loading and as a static image for tables without a DMD |
| launcher.cfg | :x: | Any launcher configs like button labels |
| nvram.nv | :x: | NVRAM file needed for the table to initialize (should not have high-scores from play) |
| playfield.png | :x: | Playfield image to use during loading |
| table.ini | :x: | VPX settings to overried to use the table |
| table.vbs | :x: | VBS file to use instead of the one built-in to the VPX |
| VPReg.ini | :x: | Registry emulation file. If high scores are in the file, ensure the following initials are used JSM, CTH, NIX, VPX |

<br>
<br>
<br>


![bg](https://github.com/user-attachments/assets/0d9121a5-9209-4da8-a191-dfea58e49c53)

# Table submission guidelines

<br>
<br>

## Required

### Must look good

**Tables must have a proper POV set**

* We prefer Window view(Mode 2) but Legacy(0) or Camera(1) are acceptable if the POV is good. 
* LoadedWeapon POVs are very nice to use, and we do not restrict their use as long as they are sourced from VPUniverse. Rotation needs to be set at 180 if you use these, and vertical distance may need to be adjusted.
	 
**Tables must not look overly blurry or pixelated:**

We understand that there will be some blurriness and pixelation because we have to scale the tables down for them to be playable on this hardware.

* MaxTexDimension no lower than 2048.
* AAFactor no lower than .9. We will accept +- .05 depending on the case.


***

	 
### Must play well

**FPS should be above 40 consistently**

We realize FPS can fluctuate depending on the table, but if it constantly has spikes below 40, it's not a good experience
	
**Stutters should be minimal**

Preferably there should be none at all but some tables do have stutter in some spots. If it doesn't affect gameplay, it's acceptable.
	 
**No teleporting balls**

See the above section. This indicates either incorrect settings or the hardware simply can't handle the table.


***

### Other
	
**Dif files must be used to address a problem**

We added support for dif files to modify tables that would either not run on the 4kp or require modifications before use. This is not meant to be used for table conversions or anything like that. Github has file size limitations that we must adhere to, which is also a factor in this.

* Files should be no more than 10MB
* Files should be created to address a particular issue(broken asset, plunger not working, playfield issues) that the table author will not fix themselves. We encourage people to reach out to table authors on their distribution sites (VPUniverse, VPForums) to try to get fixes done but this isn't always possible because of various reasons.
	 
**Document your work**

If you make changes to a VBS file, add comments on where you made the changes. Add your name and short description on changes in a comment at the top of the file. Be descriptive in the Github commits on what changes you made. This helps us track what's changed for approving commits and updating tables later.

<br>
<br>

<!-- THIN GAP -->
<p align="center">
<picture>
  <source media="(max-width: 500px)" srcset="https://github.com/user-attachments/assets/70b754a7-b970-4894-88ae-3fa77f748ee8">
  <img src="https://github.com/user-attachments/assets/3f8807f4-8edc-4de7-b857-5de3e8786a63" alt="steps">
</picture>
</p>


## Preferred

**Installable through the wizard**

This includes having a properly formatted table.yml, a properly made launcher image (launcher.png), and a DMD image if needed (DMD.png). If you need help with artwork we can assist, you just need to ask in the Discord.

If a table needs more than one rom, Music, etc it cannot be used for wizard submission at this time.

**Sidewalls**

If there's an option for it in the table options or vbs file, and they don't affect framerates much, turn them on. This can also help align the table for POV purposes.

**Siderails**

Turn them off if there's an option for it. Usually lies in the table VBS file. These are visually distracting on the playfield and unneeded. We will have a guide on the Wiki to help with this if there is no option available.

**Lockbar(or table chin)**

Same as Siderails. The option to turn this off is usually embedded with the Siderail option in the table VBS. We will have a guide on the Wiki to help with this if there is no option available.

**FreePlay On**

Normally saved in the nvram file with the table, should be set either in the in-game rom menu(use 7 or 0 on a keyboard, 9 for coin door), in F6 menu on a PC, or sometimes in the table VBS.

<br>
<br>

<!-- THIN GAP -->
<p align="center">
<picture>
  <source media="(max-width: 500px)" srcset="https://github.com/user-attachments/assets/70b754a7-b970-4894-88ae-3fa77f748ee8">
  <img src="https://github.com/user-attachments/assets/3f8807f4-8edc-4de7-b857-5de3e8786a63" alt="steps">
</picture>
</p>

## Optional

**VBS improvements**

This is a bit tricky because it skirts the line between tweaking the table and overhauling it to make it something different. Examples of things we have done in the past:

* Replacing the Sound code. This can help with audio issues such as directional audio not working correctly or ball rolling sounds not working. In some cases, this can be done easily, as there are a lot of table authors who use versions of JPSalas' VBS functions. Even then, the sound functions sometimes have to be modified. This can be difficult and time-consuming. 

* Replacing table physics. This can also sometimes be a drop-in replacement, using the JPSalas example above. This is sometimes done to make tables play a little better, but drags the line between tweaking a table and making something new, as in not what the author intended. We have done this from time to time to address obvious play issues but should be used carefully.





<br>
<br>
<br>
<hr>

[Back to the top](#top)

<a id="bottom"></a>

<br>
<br>