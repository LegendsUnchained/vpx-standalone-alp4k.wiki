**Table of Contents**
- [How to Create a Table .yml File](#how-to-create-a-table-yml-file)  
   - [Step 1) Install quickhash](#step-1-install-quickhash)
   - [Step 2) Find a table in our spreadsheet](#step-2-find-a-table-in-our-spreadsheet)
   - [Step 3) Open the repo page, and find the table in VPS](#step-3-open-the-repo-page-and-find-the-table-in-vps)
   - [Step 4) Write the table.yml file](#step-4-write-the-tableyml-file)
      - [backglassvpsid](#1---backglassvpsid)
      - [backglassChecksum](#2---backglassChecksum) 
      - [backglassNotes](#3---backglassNotes)
      - [coloredROMVPSId](#4---coloredROMVPSId)
      - [coloredROMChecksum](#5---coloredROMChecksum) 
      - [fps](#6---fps) 
      - [romVPSId](#7---romVPSId)
      - [romChecksum](#8---romChecksum)
      - [tableVPSId](#9---tableVPSId)
      - [tagline](#10---tagline)
      - [testers](#11---testers)
      - [vpxVPSId](#12---vpxVPSId) 
      - [vpxChecksum](#13---vpxChecksum)
      - [tableNotes](#14---tableNotes)
      - [mainNotes](#15---mainNotes)
   - [Step 5) Create the GitHub Release](#step-5-create-the-github-release)

<br>


![bg](https://github.com/user-attachments/assets/f777d042-403c-4718-a626-b8f1a6c0068f)

## How to Create a Table .yml File

![bg2](https://github.com/user-attachments/assets/2b97f01b-3c1f-43af-8ad5-2f87b5b99dba)

### Step 1) Install quickhash
Install quickhash so that we can use it later https://www.quickhash-gui.org/

<br>
<br>
<br>
<br>

![bg2](https://github.com/user-attachments/assets/2b97f01b-3c1f-43af-8ad5-2f87b5b99dba)

### Step 2) Find a table in our spreadsheet 
<br>

 Find the tables that have been assigned to you on the testing spreadsheet [here](https://docs.google.com/spreadsheets/d/1YBW6Nih8Bsv3ItOTvjND4qxfh6YR3Wzx6FlUenbT660/edit?gid=1325683456#gid=1325683456) (tab 'Wizard Pilot Tables')

Pick a row to do, and set the status to 'Picked up' so we know you're looking at it.

<img width="1007" alt="Screenshot 2025-03-19 141852" src="https://github.com/user-attachments/assets/d545ef06-4c37-40f8-8ac3-b936e779f99b" />

<br>
<br>
<br>
<br>
<br>
<br>

![bg2](https://github.com/user-attachments/assets/2b97f01b-3c1f-43af-8ad5-2f87b5b99dba)

### Step 3) Open the repo page, and find the table in VPS
<br>

Open the table up in the repo using the link in the 'Repo Link' column.

<img width="924" alt="Screenshot 2025-03-19 141634" src="https://github.com/user-attachments/assets/e63884b1-d112-49ca-886e-bbcab314ae58" />

<br>
<br>

Use the table name from our repo, to search the [VPS website](https://virtualpinballspreadsheet.github.io/) (you might need to simplify the name to find it)

<img width="501" alt="Screenshot 2025-03-19 142035" src="https://github.com/user-attachments/assets/3479365f-27e3-401f-a2fc-f7df911496fa" />

<br>
<br>

Clicking it will open up the full details. This is where we are going to get the majority of the information we need!

<img width="883" alt="Screenshot 2025-03-19 142223" src="https://github.com/user-attachments/assets/e06c8100-991b-4b4a-9513-566636ea20b5" />


<br>
<br>
<br>
<br>
<br>
<br>
<br>

![bg](https://github.com/user-attachments/assets/4b202681-b0ed-4ee9-9e00-4277004dea40)

### Step 4) Write the table.yml file
<br>

In the `vpx-table` folder on your local repo cloned files, add a `table.yml` file.

<img width="350" alt="Screenshot 2025-03-19 142804" src="https://github.com/user-attachments/assets/e026f106-df52-4692-a911-b4249599b592" />

<br>
<br>

Make sure that you have the below line in your `.gitignore`:

```
!/external/*/table.yml
```

<br>

Here is an example of every field possible:

```
---
applyFixes:                  | [Array]
backglassAuthorsOverride:    | [Array]
backglassBundled:            | [Bool]
backglassChecksum:           | [String]
backglassNotes:              | [String]
backglassUrlOverride:        | [String]
backglassVPSId:              | [String]
coloredROMBundled:           | [Bool]
coloredROMChecksum:          | [String]
coloredROMNotes:             | [String]
coloredROMUrlOverride:       | [String]
coloredROMVersionOverride:   | [String]
coloredROMVPSId:             | [String]
enabled:                     | [Bool]
fps:                         | [Int]
mainNotes:                   | [String]
pupArchiveRoot:              | [String]
pupChecksum:                 | [String]
pupFileUrl:                  | [String]
pupNotes:                    | [String]
pupRequired:                 | [Bool]
pupVersion:                  | [String]
romBundled:                  | [Bool]
romChecksum:                 | [String]
romUrlOverride:              | [String]
romVersionOverride:          | [String]
romVPSId:                    | [String]
tableNameOverride:           | [String]
tableNotes:                  | [String]
tableVPSId:                  | [String]
tagline:                     | [String]
testers:                     | [Array]
vpxChecksum:                 | [String]
vpxVPSId:                    | [String]
```
<br>

| # | Field Name |  Example |
|---|---|---|
| [#1](#1---backglassvpsid) | backglassVPSId | `vpfZXF3x` |
| [#2](#2---backglassChecksum) | backglassChecksum | `9342233E172907FB4AA7F21E4E3CE48C` |
| [#3](#3---backglassNotes) | backglassNotes | `"Download version 1.01"` |
| [#4](#4---coloredROMVPSId) | coloredROMVPSId | `aIWgsQ7Po0` |
| [#5](#5---coloredROMChecksum ) | coloredROMChecksum | `14EBF1B2B346AECDADB8314170535E20` |
| [#6](#6---fps ) | fps | `60` | 
| [#7](#7---romVPSId ) | romVPSId | `GhBaghhT` |
| [#8](#8---romChecksum ) | romChecksum | `B8E13521877C048CD8F198A3CBA105F8` | 
| [#9](#9---tableVPSId) | tableVPSId | `P15WeTaO` | 
| [#10](#10---tagline ) | tagline | `"The following takes place between 6 A.M. and 7 A.M"` | 
| [#11](#11---testers ) | testers | `- OminousOsie` |
| [#12](#12---vpxVPSId ) | vpxVPSId | `6T98rAIp` | 
| [#13](#13---vpxChecksum) | vpxChecksum | `8DC5DDF640BC04608094D9A0EC76FFD5` | 
| [#14](#14---tableNotes ) | tableNotes | `"Download version 1.02"` | 
| [#15](#15---mainNotes ) | mainNotes | `"Download the music from the link on the vpx page, and place it in folder 'external/vpx-table/music'"` | 

<br>
<br>
<br>
<br>

![bg2](https://github.com/user-attachments/assets/bf8f2e5b-9aa3-4e86-ad6b-1e6d99340ad0)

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
<br>

Example:

```
backglassVPSId: "4b-T8NNrY_"
```


<br>
<br>
<br>
<br>

![bg2](https://github.com/user-attachments/assets/bf8f2e5b-9aa3-4e86-ad6b-1e6d99340ad0)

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
backglassChecksum: "edc1c8de8f0e9338b81a0798e125c75a"
```


<br>
<br>
<br>
<br>

![bg2](https://github.com/user-attachments/assets/bf8f2e5b-9aa3-4e86-ad6b-1e6d99340ad0)

### #3 - backglassNotes:

This is an optional field, use this if the `.directb2s` download link contains multiple versions/files.

Example:

```
backglassNotes: "Download version 1.01"
```


<br>
<br>
<br>
<br>

![bg2](https://github.com/user-attachments/assets/bf8f2e5b-9aa3-4e86-ad6b-1e6d99340ad0)

### #4 - coloredROMVPSId:

The VPS Id for the colored rom you are using. 

<img width="839" alt="Screenshot 2025-03-19 152708" src="https://github.com/user-attachments/assets/94c0d118-d15e-4073-b432-3bb59b247512" />
<br>
<br>

Example:

```
coloredROMVPSId: "aIWgsQ7Po0"
```


<br>
<br>
<br>
<br>

![bg2](https://github.com/user-attachments/assets/bf8f2e5b-9aa3-4e86-ad6b-1e6d99340ad0)

### #5 - coloredROMChecksum:

Take the `.cRZ` file downloaded above (make sure its not zipped), and get its checksum using the same steps as [#2 backglassChecksum](#2---backglassChecksum) 

Example:

```
coloredROMChecksum: "14EBF1B2B346AECDADB8314170535E20"
```


<br>
<br>
<br>
<br>

![bg2](https://github.com/user-attachments/assets/bf8f2e5b-9aa3-4e86-ad6b-1e6d99340ad0)

### #6 - fps:

The FPS specified in the repo table readme.

Example:

```
fps: 60
```


<br>
<br>
<br>
<br>

![bg2](https://github.com/user-attachments/assets/bf8f2e5b-9aa3-4e86-ad6b-1e6d99340ad0)

### #7 - romVPSId:

The VPS Id for the rom you are using. 

<img width="851" alt="Screenshot 2025-03-19 153054" src="https://github.com/user-attachments/assets/3b2d6f59-e854-456d-80c7-3ed2abbce462" />
<br>
<br>
Example:

```
romVPSId: "GhBaghhT"
```


<br>
<br>
<br>
<br>

![bg2](https://github.com/user-attachments/assets/bf8f2e5b-9aa3-4e86-ad6b-1e6d99340ad0)

### #8 - romChecksum:

Take the rom `.zip` file downloaded above, and get its checksum using the same steps as [#2 backglassChecksum](#2---backglassChecksum) 

Example:

```
romChecksum: "B8E13521877C048CD8F198A3CBA105F8"
```


<br>
<br>
<br>
<br>

![bg2](https://github.com/user-attachments/assets/bf8f2e5b-9aa3-4e86-ad6b-1e6d99340ad0)

### #9 - tableVPSId:

This value does not relate to a file, but rather the whole table in VPS. This is the id of the table itself in VPS.

<img width="850" alt="Screenshot 2025-03-19 153224" src="https://github.com/user-attachments/assets/c0912025-c6c1-480f-a186-43ff05fd358b" />

<br>
<br>

Example:

```
tableVPSId: "P15WeTaO"
```


<br>
<br>
<br>
<br>

![bg2](https://github.com/user-attachments/assets/bf8f2e5b-9aa3-4e86-ad6b-1e6d99340ad0)

### #10 - tagline:

This is the fun line found at the bottom of the repo instructions!

Example:

```
tagline: "Baywatch will be right back!"
```


<br>
<br>
<br>
<br>

![bg2](https://github.com/user-attachments/assets/bf8f2e5b-9aa3-4e86-ad6b-1e6d99340ad0)

### #11 - testers:

This is an array of beta testers who have got the table added. You can have multiple underneath each other.

Examples:

```
testers: 
- "OminousOsie"
```

Or multiple like:

```
testers: 
- "OminousOsie"
- "Nix"
- "Bla1ze"
```


<br>
<br>
<br>
<br>

![bg2](https://github.com/user-attachments/assets/bf8f2e5b-9aa3-4e86-ad6b-1e6d99340ad0)

### #12 - vpxVPSId:

The VPS Id for the `.vpx` you are using. 

<img width="860" alt="Screenshot 2025-03-19 153357" src="https://github.com/user-attachments/assets/e507064a-b3d6-42e4-ade4-e96b3e5b98f3" />
<br>
<br>

Example:

```
vpxVPSId: "6T98rAIp"
```


<br>
<br>
<br>
<br>

![bg2](https://github.com/user-attachments/assets/bf8f2e5b-9aa3-4e86-ad6b-1e6d99340ad0)


### #13 - vpxChecksum:

Take the `.vpx` file downloaded above (make sure its not zipped), and get its checksum using the same steps as [#2 backglassChecksum](#2---backglassChecksum) 

Example:

```
vpxChecksum: "8DC5DDF640BC04608094D9A0EC76FFD5"
```


<br>
<br>
<br>
<br>

![bg2](https://github.com/user-attachments/assets/bf8f2e5b-9aa3-4e86-ad6b-1e6d99340ad0)

### #14 - tableNotes:

Use this file to specify the `.vpx` file if there are multiple files or versions in the single download

Example:

```
tableNotes: "Download Aerosmith (Original 2021) 1.01.zip"
```


<br>
<br>
<br>
<br>

![bg2](https://github.com/user-attachments/assets/bf8f2e5b-9aa3-4e86-ad6b-1e6d99340ad0)

### #15 - mainNotes:

Ignore this for now. It can be used to add overall notes, maybe in the future we will use this for extra steps like music

Example:

```
mainNotes: ""
```




<br>
<br>
<br>
<br>
<br>
<br>

![bg2](https://github.com/user-attachments/assets/bf8f2e5b-9aa3-4e86-ad6b-1e6d99340ad0)

### Step 5) Create the GitHub Release
<br>

First of all, we need to make sure your repo has actions enabled.


On your repository fork, click settings

<img width="692" alt="Screenshot 2025-03-19 174100" src="https://github.com/user-attachments/assets/89169db6-3504-4c74-90ba-fd83db88a04f" />

<br>
<br>

Then click on 'Actions' > 'General'

<img width="590" alt="Screenshot 2025-03-19 174424" src="https://github.com/user-attachments/assets/d19404aa-2c24-40b2-a4c4-8c4d2f738d77" />

<br>
<br>

And ensure that both `Actions permissions` and `Workflow permissions` are set to their 'enabled' state, underlined below:

<img width="690" alt="Screenshot 2025-03-22 224137" src="https://github.com/user-attachments/assets/12a814d3-1074-4617-85f7-8165ecc8d8a4" />

<br>

<img width="656" alt="Screenshot 2025-03-19 174914" src="https://github.com/user-attachments/assets/bb30ccfe-1cf0-4524-92e8-339e1c154a2b" />

<br>
<br>
<br>

Once that is sorted, you can go back to your yml files and commit them. Its best to commit these under `main`.

<br>

Once committed, go back to your repo fork and on the right hand side click `Create a new Release` (or `+ (x) Releases` if you've previously made a release)

<img width="1058" alt="Screenshot 2025-03-19 175613" src="https://github.com/user-attachments/assets/01c31742-fa4f-4863-8b1e-6837143cfdb1" />

<br>

<img width="1056" alt="Screenshot 2025-03-19 175749" src="https://github.com/user-attachments/assets/f14bf165-5fc4-42a2-9220-12d5d5626a84" />

<br>
<br>

Then click `Draft a new release`

<img width="1060" alt="Screenshot 2025-03-19 175843" src="https://github.com/user-attachments/assets/31b3e5ee-2bcb-47b9-8d17-7067a3da5640" />

<br>
<br>

On this page, we need to give the release a name. Click the `create tag` button, and in the text box enter a name. Something like `something-n`, so that you can increment the number each release. I called mine `wizard-testing-n`

<img width="620" alt="Screenshot 2025-03-19 175902" src="https://github.com/user-attachments/assets/faaa96c0-a3e3-41f9-bff4-f4b8fee85f45" />

<br>

When ready, click the button underneath the text box.

<img width="358" alt="Screenshot 2025-03-19 175920" src="https://github.com/user-attachments/assets/1eac6418-89c2-43b4-aeab-30389f1d6105" />


<br>
<br>

Then hit the `Publish release` button to submit it!

<img width="806" alt="Screenshot 2025-03-19 180914" src="https://github.com/user-attachments/assets/8af41fc2-f066-4ab4-8388-84b561baf1a5" />


<br>
<br>
<br>

Thats it! 

it will take a minute to build all the files it needs. You can see the progress in the `Actions` tab.

To use the release, open the Table Manager, and the `external/lu-tablemanager/` folder, add a new file called `settings.json` and enter your repo info:

```
{
  "configrepo": "n-i-x/vpx-standalone-alp4k"
}
```

so for me, its:

```
{
  "configrepo": "TheOminousOsie/vpx-standalone-alp4k"
}
```

You can see that name in `Your Profile`, its the same name you sent to the Legends Unchained bot, and its the name in the repo fork url!

<br>
<br>
<br>
<hr>

[Back to the top](#repo-content-pjax-container)

<br>
<br>



