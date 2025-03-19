## Table Preview Image is Broken
Some tables were added before we had the `/images` folder in the root of the repo, and so their preview images linked to external files that are now not available. 

To update the image, first go to the VPX table download page, and download the preview image from there.

Next, copy that into the `/images` folder in the root of your local fork of the repo, and give it an appropriate name like `vpx-[table]-preview.png` etc

Lastly, go into the README.md file in the vpx-table folder for this table and update the preview image link:

`![Table Preview](../../images/vpx-[table]-preview.png)`

<br>
<br>
<br>

## How to Create a Table .yml File
<br>

### Step 1) Install quickhash
Install quickhash so that we can use it later https://www.quickhash-gui.org/

<br>
<br>

### Step 2) Find a table in our spreadsheet 
<br>

 Find the tables that have been assigned to you on the testing spreadsheet [here](https://docs.google.com/spreadsheets/d/1YBW6Nih8Bsv3ItOTvjND4qxfh6YR3Wzx6FlUenbT660/edit?gid=1325683456#gid=1325683456) (tab 'Wizard Pilot Tables')

Pick a row to do, and set the status to 'Picked up' so we know you're looking at it.

<img width="1007" alt="Screenshot 2025-03-19 141852" src="https://github.com/user-attachments/assets/d545ef06-4c37-40f8-8ac3-b936e779f99b" />

<br>
<br>
<br>

### Step 3) Open the repo page, and find the table in VPS
<br>

Open the table up in the repo using the link in the 'Repo Link' column.

<img width="924" alt="Screenshot 2025-03-19 141634" src="https://github.com/user-attachments/assets/e63884b1-d112-49ca-886e-bbcab314ae58" />

<br>
<br>

Use the table name from our repo, to search Nix's version of the VPS website [https://n-i-x.github.io/](https://n-i-x.github.io/) (you might need to simplify the name to find it)

<img width="501" alt="Screenshot 2025-03-19 142035" src="https://github.com/user-attachments/assets/3479365f-27e3-401f-a2fc-f7df911496fa" />

<br>
<br>

Clicking it will open up the full details. This is where we are going to get the majority of the information we need!

<img width="883" alt="Screenshot 2025-03-19 142223" src="https://github.com/user-attachments/assets/e06c8100-991b-4b4a-9513-566636ea20b5" />


<br>
<br>
<br>
<br>

### Step 4) Write the table.yml file
<br>

In the `vpx-table` folder on your local repo cloned files, add a `table.yml` file.


<img width="350" alt="Screenshot 2025-03-19 142804" src="https://github.com/user-attachments/assets/e026f106-df52-4692-a911-b4249599b592" />

<br>
<br>

Here is an example of every field possible:

```
---
backglassVPSId: 
backglassChecksum: 
backglassNotes: 
coloredROMVPSId: 
coloredROMChecksum: 
fps: 
romVPSId: 
romChecksum: 
tableVPSId: 
tagline: 
testers:
- 
vpxVPSId: 
vpxChecksum: 
tableNotes: 
mainNotes: 
```
<br>

| # | Field Name |  Example |
|---|---|---|
| [#1](#1---backglassvpsid) | backglassVPSId | `vpfZXF3x` |
| [#2](#2---backglassChecksum) | backglassChecksum | `9342233E172907FB4AA7F21E4E3CE48C` |
| [#3](#3---backglassNotes) | backglassNotes | `"Download version 1.01"` |
| [#4](#4---coloredROMVPSId) | coloredROMVPSId | `` |
| [#5](#5---coloredROMChecksum ) | coloredROMChecksum | `` |
| [#6](#6---fps ) | fps | `` | 
| [#7](#7---romVPSId ) | romVPSId | `` |
| [#8](#8---romChecksum ) | romChecksum | `` | 
| [#9](#9---tableVPSId) | tableVPSId | `` | 
| [#10](#10---tagline ) | tagline | `` | 
| [#11](#11---testers ) | testers | `` |
| [#12](#12---vpxVPSId ) | vpxVPSId | `` | 
| [#13](#13---vpxChecksum) | vpxChecksum | `` | 
| [#14](#14---tableNotes ) | tableNotes | `` | 
| [#15](#15---mainNotes ) | mainNotes | `` | 

<br>
<hr>

### #1 - backglassVPSId:

This is the VPS id for the backglass. 

Check the repo links for your table, and look on your VPS table page, and try to match the repo link to one in VPS:

<img width="724" alt="Untitled" src="https://github.com/user-attachments/assets/fbe9c852-e9b7-4cc3-83ea-8b44724d0443" />

You can usually tell just from the Author, but in this case they have 2 b2s files uploaded to VPUniverse.

So click both links and see if one matches the one in the repo, and in this case 'HauntFreaks [3Screens]' is a match!

<img width="623" alt="Screenshot 2025-03-19 145022" src="https://github.com/user-attachments/assets/3feda1c9-ec05-4041-9e49-f4ac879479fc" />

<br>
<br>

So we just need to copy the id for that file:

<img width="287" alt="Screenshot 2025-03-19 145223" src="https://github.com/user-attachments/assets/ad16abc4-2775-40f6-aa46-c5afad24f399" />

<br>
<br>

Example:

```
backglassVPSId: 4b-T8NNrY_
```

<br>
<hr>

### #2 - backglassChecksum:

This is the 'hashset' / 'checksum' / 'md5' of the file.

Download the `.directb2s` file, and make sure it is not zipped.

Then open up 'QuickHash' on your PC. 

Go to the 'File' tab, and make sure 'MD5' is selected:

<img width="760" alt="Screenshot 2025-03-19 150442" src="https://github.com/user-attachments/assets/2e7d8e3c-adf7-4175-9f58-0bd13e285231" />

<br>
<br>

Use the 'Select File' button to select your `.directb2s` file, and the checksum will be displayed underneath:

<img width="760" alt="Screenshot 2025-03-19 150442" src="https://github.com/user-attachments/assets/d0cad139-b5a0-4549-a33a-dafb66275372" />

<br>
<br>

Example:

```
backglassChecksum: edc1c8de8f0e9338b81a0798e125c75a
```

<br>
<hr>

### #3 - backglassNotes:

This is an optional field, use this if the `.directb2s` download link contains multiple versions/files.

Example:

```
backglassNotes: "Download version 1.01"
```

<br>
<hr>

### #4 - coloredROMVPSId:

This is 

Example:

```
coloredROMVPSId: 
```

<br>
<hr>

### #5 - coloredROMChecksum:

This is 

Example:

```
coloredROMChecksum: 
```

<br>
<hr>

### #6 - fps:

This is 

Example:

```
fps: 
```

<br>
<hr>

### #7 - romVPSId:

This is 

Example:

```
romVPSId: 
```

<br>
<hr>

### #8 - romChecksum:

This is 

Example:

```
romChecksum: 
```


<br>
<hr>

### #9 - tableVPSId:

This is 

Example:

```
tableVPSId: 
```

<br>
<hr>

### #10 - tagline:

This is 

Example:

```
tagline: 
```

<br>
<hr>

### #11 - testers:

This is 

Example:

```
testers: 
```

<br>
<hr>

### #12 - vpxVPSId:

This is 

Example:

```
vpxVPSId: 
```

<br>
<hr>

### #13 - vpxChecksum:

This is 

Example:

```
vpxChecksum: 
```

<br>
<hr>

### #14 - tableNotes:

This is 

Example:

```
tableNotes: 
```

<br>
<hr>

### #15 - mainNotes:

This is 

Example:

```
mainNotes: 
```







