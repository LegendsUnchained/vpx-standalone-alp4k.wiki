## Table Preview Image is Broken
Some tables were added before we had the `/images` folder in the root of the repo, and so their preview images linked to external files that are now not available. 

To update the image, first go to the VPX table download page, and download the preview image from there.

Next, copy that into the `/images` folder in the root of your local fork of the repo, and give it an appropriate name like `vpx-[table]-preview.png` etc

Lastly, go into the README.md file in the vpx-table folder for this table and update the preview image link:

`![Table Preview](../../images/vpx-[table]-preview.png)`
