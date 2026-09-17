<a id="top"></a>

[Jump to the bottom](#bottom)

<br>

![bg2](https://github.com/user-attachments/assets/90f785bb-3c86-4f8f-b5dd-ff95e371b7f7)


## ⚠️ PLEASE READ FIRST ⚠️
Manually added puppacks are <u>_not_</u> supported by the VPXS 4KP team. <br>
We will not be able to help you diagnose issues on manually added puppacks. <br>

This is because pup packs are very complicated and the support took up a lot of our time... time that we can be using to get the tables on the Wizard. 

<u>Please use the Wizard to install puppacks wherever possible.</u>

The purpose of this wiki page is to give you all the tools you need to resolve any issues yourself.

<br>

![bg2](https://github.com/user-attachments/assets/90f785bb-3c86-4f8f-b5dd-ff95e371b7f7)

<br>
<br>
<br>
<br>


**Table of Contents**
- [Basic Puppack Overview](#basic-puppack-overview)
   - [General Installation Steps](#general-installation-steps)<br><br>
- [Detailed Walkthrough (John Wick)](#detailed-walkthrough-john-wick)
   - [Step 1) Install the Basic Table as Normal](#step-1-install-the-basic-table-as-normal)
   - [Step 2) Carefully read through the README instructions](#step-2-carefully-read-through-the-readme-instructions)
   - [Step 3) Download the Pup Pack Files](#step-3-download-the-pup-pack-files)
   - [Step 4) Download the 'use_these_pup_files.zip'](#step-4-download-the-use_these_pup_fileszip)
   - [Step 5) Merge the Pup Pack Files and the 'use_these_pup_files' Files Together](#step-5-merge-the-pup-pack-files-and-the-use_these_pup_files-files-together)
   - [Step 6) Create 'pupvideos' and Upload our Pup Folder](#step-6-create-pupvideos-and-upload-our-pup-folder)
   - [Step 7) Delete any b2s Files](#step-7-delete-any-b2s-files)<br><br>
- [Common Issues](#common-issues)
   - [I don't have any Backglass](#i-dont-have-any-backglass)
   - [My Table is Flickering](#my-table-is-flickering)

<br>
<br>

![bg](https://github.com/user-attachments/assets/0aa3b425-430d-45d4-bbe2-228c74a20bc1)

# _Basic Puppack Overview:_

<br>

![bg2](https://github.com/user-attachments/assets/50455bbe-98c1-4201-9071-9129d08e05ee)

This is a high level overview of how manually installing a pup pack works in VPXS.

The basic idea is we are going to download the pup pack media, replace the necessary files in there, and upload it to our USB.

<br>
<br>

<img width="650" src="https://github.com/user-attachments/assets/e615de48-0d9a-442d-a3d4-b209c6d4fcaa" />

<br>
<br>

There are 3 major components to a PUP pack: 
1) The downloaded pup pack media from VPU/VPF etc. <br><br>
2) The `use_these_pup_files.zip` file for that table found in the repository <br><br>
3) The 'important' folder with all our pup pack files in, placed in the right place on our USB! <br>
   This important folder will always placed within the `external/vpx-{table}/pupvideos/` folder.


<br>
<br>
<br>

![bg2](https://github.com/user-attachments/assets/a4ce4b1d-0cc8-415a-ad33-3690bc108f69)

## _General Installation Steps:_

The basic premise of installing a pup pack is:

1) Download the pup pack media

2) Extract the pup pack media zip/rar file so that you have all the unzipped files

3) Within the pup pack media, there should be specific folder we need. <br>
   > Deadpool for example its the _'jpsdeadpool'_ folder (From the instructions: `Extract the folder 'jpsdeadpool' from the puppack zip`)

4) Take that folder and put it somewhere you can find later

5) Download the `use_these_pup_files.zip` for that table from the repository

6) Extract the `use_these_pup_files.zip` folder so you have the unzipped files. <br>
   You should see files (and potentially additional folders), not just a single folder.<br>
   If there is just a single folder then look inside that folder.

7) Copy those files into the important pup pack media folder. 
   > Deadpool for example you would copy the files into the _'jpsdeadpool'_ folder.

8) **YOU SHOULD GET A WARNING THAT YOU ARE GOING TO OVERRIDE FILES!** <br>
   This is really important, if you don't then you've not copied the files correctly and need to try again. <br>
   Click 'Ok' / 'Override'

9) Upload that folder into your TM within the standard puppack folder `pupvideos` (`external/vpx-{table}/pupvideos/`)
   > Deadpool for example its `external/vpx-deadpool/pupvideos/jpsdeadpool/{all the files/folders}`

10) Delete any `.directb2s` files you have in the `external/vpx-{table}` folder

<br>
<br>
<br>
<br>
<br>
<br>
<br>

![bg](https://github.com/user-attachments/assets/0aa3b425-430d-45d4-bbe2-228c74a20bc1)

# _Detailed Walkthrough (John Wick):_

> ***Note:*** As of the time of writing this article, John Wick is not in the Wizard. <br> That may change in the future, but the general steps will remain similar for other manual puppack tables.

<br>

![bg2](https://github.com/user-attachments/assets/50455bbe-98c1-4201-9071-9129d08e05ee)

## _Step 1) Install the Basic Table as Normal_

The first step is installing the table as normal. Take all the files from the repo, and use the [Add Table - Manual](https://github.com/LegendsUnchained/vpx-standalone-alp4k/wiki/%5B04%5D-Table-Manager-%E2%80%90-Other-Features#add-table---manual) page, and follow any README instructions to install the table.

<br>
<br>
<br>

![bg2](https://github.com/user-attachments/assets/50455bbe-98c1-4201-9071-9129d08e05ee)

## _Step 2) Carefully read through the README instructions_

At the time of writing, John Wicks README steps look like this:

![Screenshot 2025-05-07 173609](https://github.com/user-attachments/assets/a1da09dd-593c-4d9f-b695-9483005e3a10)


<br>

The first step here is just getting an understanding of our basic pup pack parts from above ([Basic Puppack Overview](#basic-puppack-overview)):
- ***Pup pack download:*** <br>
   That is on line 5 `Download the puppack JWPUP.rar from link listed above.`

- ***USB folder location:*** <br>
   This is on lines 7, and 8. `Extract the folder johnwick from the puppack archive, and put it in the pupvideos folder.` <br>
   So the folder location will be `external/vpx-johnwick/pupvideos/johnwick`

- ***use_these_pup_files.zip:*** <br>
   That information is on line 8 `Unzip the use_these_pup_files.zip and place them inside the pupvideos/johnwick folder, and overwrite files if prompted.`

<br>

So given the above information in the readme: 
1) We will be downloading a zip called `JWPUP.rar`
2) We will extract it and get the important folder `johnwick`
4) We will upload the `johnwick` folder into the normal `pupvideos` folder
3) We will download the `use_these_pup_files.zip` from the repo and extract it
5) We will copy the extracted `use_these_pup_files.zip` files into `pupvideos/johnwick` and override

<br>
<br>
<br>

![bg2](https://github.com/user-attachments/assets/50455bbe-98c1-4201-9071-9129d08e05ee)

## _Step 3) Download the Pup Pack Files_

Following the instructions, we need to download the pup pack folder from our downloads table in the README.

> Download the puppack JWPUP.rar from link listed above.

<img width="300" alt="Untitle2d" src="https://github.com/user-attachments/assets/5fdb4899-b9df-4a54-9bd3-5bcd607666e2" />

<br>

Once downloaded, extract the files. 

<img width="300" alt="Untitle3d" src="https://github.com/user-attachments/assets/63a7b22c-afbe-4c06-b430-5bef6f353988" />

<br>
<br>
<br>
<br>

![bg2](https://github.com/user-attachments/assets/50455bbe-98c1-4201-9071-9129d08e05ee)

## _Step 4) Download the 'use_these_pup_files.zip'_

While on the repo README page, [John Wicks README](https://github.com/LegendsUnchained/vpx-standalone-alp4k/tree/main/external/vpx-johnwick), the files for the table are at the top of the screen above the preview image/title.

![Screenshot 2025-05-07 200237](https://github.com/user-attachments/assets/d0e18f3c-af17-456a-8e8b-172ca6ed87be)

<br>
<br>

Click on the `use_these_pup_files.zip` file name

<img width="300" alt="Untit23led" src="https://github.com/user-attachments/assets/f9af468c-b64e-4134-96ae-fdf65d3aa070" />

<br>
<br>
<br>

Then on the download button:

<img width="700" alt="Untit3233led" src="https://github.com/user-attachments/assets/10ef0948-a24d-42f0-b16b-cfb75a62605a" />

<br>
<br>

Finally, extract those files too: 

<img width="300" src="https://github.com/user-attachments/assets/9856ea90-4bcf-4fc8-a6fa-8ef9f84b8abb" />

<br>
<br>
<br>
<br>

![bg2](https://github.com/user-attachments/assets/50455bbe-98c1-4201-9071-9129d08e05ee)

## _Step 5) Merge the Pup Pack Files and the 'use_these_pup_files' Files Together_

Before uploading the folder to the TM, lets override the files with the ones in our `use_these_pup_files` folder!

First things first, lets just have a look inside the `use_these_pup_files` folder and make sure there is no unnecessary root folder.

<img width="600" alt="Screenshot 2025-05-12 132026" src="https://github.com/user-attachments/assets/12e55c05-ebae-41d3-b709-b582db029aa9" />

<br>
<br>

That looks good! We always want the `playlists.pup`, `screens.pup`, and `triggers.pup` in the root of the folder, so we are good to go here!

Next lets have a look in our pup pack folder `JWPUP`... we learned earlier that the 'important folder' in there is `johnwick`. 

<img width="431" alt="Screenshot 2025-05-12 132407" src="https://github.com/user-attachments/assets/b87643ab-aea6-4bc8-9ea7-01f78afb474c" />

<br>
<br>

This also looks good! we can see our `playlists.pup`, `screens.pup`, and `triggers.pup` files that we want to override in the root of our important folder `johnwick`!

<br>

So what we want to do, is copy everything within the `use_these_pup_files` folder, and paste it into the `johnwick` folder!

It will ask us if we want to override files, ***WE NEED TO CLICK 'YES'!***

<img width="600" alt="Screenshot 2025-05-12 132823" src="https://github.com/user-attachments/assets/a1fd32c2-4a58-4083-8ee0-68455278eb10" />

<br>
<br>
<br>

<img width="600" alt="Screenshot 2025-05-12 132823" src="https://github.com/user-attachments/assets/9a066cff-d75b-471d-b019-607aaf6b75f6" />

<br>
<br>
<br>

<img width="400" alt="Untitled" src="https://github.com/user-attachments/assets/7f45c1ea-32eb-46ce-aec4-456219c7daa8" />

<br>
<br>
<br>

There we go! the folder is now ready. Lets load the TM back up and navigate to our `external/vpx-johnwick` folder!

<br>
<br>

![bg2](https://github.com/user-attachments/assets/50455bbe-98c1-4201-9071-9129d08e05ee)

## _Step 6) Create 'pupvideos' and Upload our Pup Folder_

We are getting there! One of the final steps is uploading our edited puppack folder to the `external/vpx-johnwick` folder in the Table Manager!

So here in the root of the folder, click on the `📁 New Folder` button. 

<img width="600" alt="Untitl223ed" src="https://github.com/user-attachments/assets/b2659ab4-53d3-4929-98e0-3075487ae910" />

<br>
<br>
<br>

And this <u>***HAS***</u> to be called `pupvideos` specifically. The folder naming here is really really important.

<img width="500" alt="Screenshot 2025-05-12 135952" src="https://github.com/user-attachments/assets/e35dbd73-e370-425b-b837-779f62ac6777" />

<br>
<br>
<br>

Once created we will automatically be placed inside the folder.

This is where we want to drag our 'important', edited, `johnwick` pup pack folder! 

You can select the `johnwick` folder on your PC, and just drag it right into the `pupvideos` page!

This will take a while!

<img width="1200" alt="Unti1212tled" src="https://github.com/user-attachments/assets/73b9ff03-df56-489c-81e2-85fec9c51025" />

<br>
<br>
<br>

<img width="576" alt="Screenshot 2025-05-12 140802" src="https://github.com/user-attachments/assets/af0b10bd-991f-4641-9f03-b5d700556714" />

<br>
<br>
<br>

That should be it! 

You can take this moment to double check that the files are right. Open one of the files in the `use_these_pup_files` folder from earlier and see if the same file in the TM matches!

<img width="800" alt="Unti1212tled" src="https://github.com/user-attachments/assets/fbea6878-12ef-4c18-a24e-061d191734fb" />


<br>
<br>
<br>
<br>

![bg2](https://github.com/user-attachments/assets/50455bbe-98c1-4201-9071-9129d08e05ee)

## _Step 7) Delete any b2s Files_

One last step, and this one isn't always *needed* but best to do, is to delete any `.directB2S` files you might have for the table!

This table didn't have one, but I added one for an example below. 

If your table does, then just make sure to delete the file!

<img width="800" alt="Unti122212tled" src="https://github.com/user-attachments/assets/b14cd07a-9894-4357-abc4-41810dcdac72" />

<br>
<br>
<br>

_I hope this helped!! Good Luck and..._

<img width="300" src="https://github.com/user-attachments/assets/99297b59-572e-4d76-9f06-af70052113a8"/>


<br>
<br>
<br>
<br>
<br>
<br>
<br>

![bg](https://github.com/user-attachments/assets/0aa3b425-430d-45d4-bbe2-228c74a20bc1)

# _Common Issues:_

<br>

![bg2](https://github.com/user-attachments/assets/50455bbe-98c1-4201-9071-9129d08e05ee)

## _I don't have any Backglass_

The most likely reason for this is that you have not got the folder structure correct. 

Make sure to re-read the repo README instructions again very carefully. 

The basic folder structure is `/External/vpx-{table}/pupvideos/{puppack folder}/{puppack files}`

<br>

**_Note:_** One fringe issue that can cause this is that you do not have the latest Table Manager version, and so the Wizard does not have pup pack support. <br>
Make sure to always be on the latest version of the TM, and restart the app once updating.


<br>
<br>
<br>

![bg2](https://github.com/user-attachments/assets/50455bbe-98c1-4201-9071-9129d08e05ee)

## _My Table is Flickering_

There are 2 potential issues that cause the table to flicker. 

You may need to fix both issues before the flickering stops.

1) _The `.directB2S` file is still in the tables folder._ <br><br>
   This file needs deleting as it can cause backglass conflicts. <br>
   Delete it and try loading the table again.

<br>
<br>

2) _You did not override the files correctly when copying the `use_these_pup_files.zip` files_ <br><br>
   The files in the `use_these_pup_files.zip` folder are essential to getting the pup packs running nicely. <br>
   Sometimes the pup packs will still load, but they wont be working correctly. <br>
   Look carefully at the files found within `use_these_pup_files.zip`, check the names of the files, and confirm on your files if they have been overriden. <br>
   If not, override them again to be sure. 

<br>
<br>
<br>
<hr>

[Back to the top](#top)

<a id="bottom"></a>

<br>
<br>