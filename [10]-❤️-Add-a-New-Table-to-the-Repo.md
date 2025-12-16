**Table of Contents**
- [Video Guides](#Video-Guides)
   - [Adding a table to the repository - Start to Finish](#adding-a-table-to-the-repository---start-to-finish) 
   - [How to Branch - Make Multiple PRs At Once](#how-to-branch---make-multiple-prs-at-once) 
- [Text Guides](#Text-Guides)
   - [Finding a table image wheel](#finding-a-table-image-wheel) 
   - [How to add a table preview to your readme](#how-to-add-a-table-preview-to-your-readme)
   - [File naming for the repo](#file-naming-for-the-repo)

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

## How to add a table preview to your readme

To add the image, first go to the VPX table download page, and download the preview image from there.

Next, copy that into the `/images` folder in the root of your local fork of the repo, and give it an appropriate name like `vpx-[table]-preview.png` etc

Lastly, go into the README.md file in the vpx-table folder for this table and update the preview image link:

`![Table Preview](../../images/vpx-[table]-preview.png)`

<br>
<br>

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
<hr>

[Back to the top](#repo-content-pjax-container)

<br>
<br>