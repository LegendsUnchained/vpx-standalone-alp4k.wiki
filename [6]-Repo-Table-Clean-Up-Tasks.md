## Table Preview Image is Broken
Some tables were added before we had the `/images` folder in the root of the repo, and so their preview images linked to external files that are now not available. 

To update the image, first go to the VPX table download page, and download the preview image from there.

Next, copy that into the `/images` folder in the root of your local fork of the repo, and give it an appropriate name like `vpx-[table]-preview.png` etc

Lastly, go into the README.md file in the vpx-table folder for this table and update the preview image link:

`![Table Preview](../../images/vpx-[table]-preview.png)`

<br>

## Table .yaml file
Tables added before ~ 25/02/25 will not have a table.yaml file automatically generated for them.

To create a table.yaml:
- Add a new file in the vpx-table folder called 'table.yaml', open it up in the text editor of your choice
- Copy an example yaml, see below, so that you can edit it to your specific table:

<code>\---
tableVPSId: P15WeTaO
vpxVPSId: QcOG228URt
backglassVPSId: vpfZXF3x
romVPSId: GhBaghhT
coloredROMVPSId: aIWgsQ7Po0
fps: 44
testers:
\- OminousOsie
</code>

- Go to [https://n-i-x.github.io/](https://n-i-x.github.io/) (this is a fork of [virtual-pinball-spreadsheet](https://virtual-pinball-spreadsheet.web.app/) with added ID chips for files)
- Search for the name of your table in the main search bar, then click on it
- The 'tableVPSId' can be found at the top of the page, and you can copy the value from the label:
![](https://i.imgur.com/WoXUj4G.png)
- The 'vpxVPSId' can be found in the 'tables' section of the page, make sure you select the correct file from the readme. You can copy the value from the label:
![](https://i.imgur.com/gTKhbi1.png)
- The 'backglassVPSId' can be found in the 'Backglass' section of the page, make sure you select the correct file from the readme. You can copy the value from the label:
![](https://i.imgur.com/DdzF1P1.png)
- The 'romVPSId' can be found in the 'Roms' section of the page, make sure you select the correct file from the readme. You can copy the value from the label:
![](https://i.imgur.com/McdcAeg.png)
- The 'coloredROMVPSId' can be found in the 'Colored Roms' section of the page, make sure you select the correct file from the readme. You can copy the value from the label:
![](https://i.imgur.com/QUoKmlN.png)
- The 'fps' and 'testers' can be taken from the readme itself

