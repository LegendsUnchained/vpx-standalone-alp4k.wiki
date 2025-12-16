
**Table of Contents**
- [What is VPX Standalone for 4KP?](#what-is-vpx-standalone-for-4kp)  
- [Do you support the HDP?](#do-you-support-the-hdp)  
- [How does it work?](#how-does-it-work)  
- [Why isn't this public yet?](#why-isnt-this-public-yet)
- [Can this replace my OTG PC / Buying Native 4KP Tables?](#can-this-replace-my-otg-pc--buying-native-4kp-tables)  
- [So what exactly are we building here?](#so-what-exactly-are-we-building-here)  
- [What security is in place to protect the VPX community?](#what-security-is-in-place-to-protect-the-vpx-community)  
- [Do I have to pay?](#do-i-have-to-pay)  


<br>

![bg](https://github.com/user-attachments/assets/edad943a-5a85-4eaa-b369-0a1b275322f3)


## _What is VPX Standalone for 4KP?_
VPX Standalone for 4KP (VPXS or VPXS 4KP for short) is a community driven project to get VPX tables running directly on the AtGames Legends 4KP pinball machine, using only a USB drive!

The main goals of the project: 
- _Get VPXS tables running, and optimised, for the 4KP!_
- _Build supporting tools that make it as easy as possible for the average person to install VPX tables!_
- _Build a lovely supporting community alongside the project!_

<br>

![20250217_162537222](https://github.com/user-attachments/assets/2d47d4c1-8ee7-4431-8cc3-4469cba0b368)

<br>
<br>
<br>

![bg](https://github.com/user-attachments/assets/edad943a-5a85-4eaa-b369-0a1b275322f3)


## _Do you support the HDP?_
I'm sorry, but currently we only support the 4KP. 
This project was already in it's second year when the HDP came out, so we would rather focus on finishing the project then increase the scope.

Maybe in the future we can look into it!

<br>
<br>
<br>

![bg2](https://github.com/user-attachments/assets/b8ccd057-27b0-48be-9f23-073cce1df9e6)


## _How does it work?_

For you, it will be simply a case of copying the 'Table Manager' folder onto your USB, plugging it in, and then using the Wizard to install tables!

But if you would like a more in-depth explanation of how this all works then:

> AtGames Legends 4KP has a subset of features called 'Advanced Features'. One of those features allows you to run external applications on the 4KP.
Alongside that, recently the VPX developer community has released 'VPX Standalone', a version of VPX that can be ran on any device. ([Link to VPXS project](https://github.com/vpinball/vpinball/tree/master/standalone)) <br><br>
Leveraging the 4KP's external applications functionality, and VPX Standalone's ability to run on any device, we have found a way to get a VPX Standalone build running via a USB drive!

<br>
<br>
<br>

![bg2](https://github.com/user-attachments/assets/b8ccd057-27b0-48be-9f23-073cce1df9e6)

## _Why isn't this public yet?_

The point of the project is not to simply _'run VPX tables on the 4KP'_... The goal is to vastly simplify how difficult it is to get a VPX table running for everyday users.

Anyone who's tried it knows just how insanely hard it is to get VPX running nicely on OTG, and even harder to *keep* it running nicely

We are building supporting tools like the Table Manager and Wizard to specifically make it almost 'fool proof' to install a VPX table, and one that is tweaked specifically for the 4KP with the best FPS, POV, and bug fixes. 

Having a library of tables, that can all be installed in ~30 seconds or less, with no VPX knowledge needed. _That's_ the goal!


<br>
<br>
<br>

![bg2](https://github.com/user-attachments/assets/b8ccd057-27b0-48be-9f23-073cce1df9e6)

## _Can this replace my OTG PC / Buying Native 4KP Tables?_

VPXS <u>does not</u> run tables as well as a dedicated gaming PC will. <br>
VPXS <u>does not</u> run tables as well as the native tables will run.

A lot of tables run great, but the 4KP does not have the power that a gaming PC will have, and VPXS is a new software with its own quirks. 

If you want a perfect full VPX experience, and every table playable and running at 60FPS (max framerate of the 4KP)... VPXS will not be able to replace your full PC or replace the native tables provided by AtGames.

This project is for those that want to get fun tables added to their 4KP without needing the technical knowledge, or hardware, that setting up a OTG PC VPX requires.  

Running VPXS from USB is really convenient, the Table Manager makes adding tables really easy, and there are hundreds of tables that run well.  

This is the 'everyman' solution to VPX gameplay on the 4KP.


<br>
<br>
<br>

![bg2](https://github.com/user-attachments/assets/b8ccd057-27b0-48be-9f23-073cce1df9e6)


## _So what exactly are we building here?_

There are 3 components to VPXs on the 4KP:
- VPX Standalone
- Legends Unchained Launcher
- Legends Unchained Table Manager

<br>

<u><b>VPX Standalone</b></u> <br>
VPX Standalone, as mentioned earlier, is a version of VPX that can run on any device. It can be found here: [VPXS GitHub](https://github.com/vpinball/vpinball/tree/master/standalone). <br>
**VPXS is <u>not</u> developed by us.** <br>
We take no credit for this application, we are simply using what the talented developers over at VPX have made!

<br>

<u><b>Legends Unchained Launcher</b></u> <br>
Legends Unchained Launcher, is a application that runs on the 4KP, and effectively tells the 4KP to start VPX. <br>
This application was developed by us! <br>
You can find a tutorial on how to create your own General Loader app if you are curious here: [Wagner Tutorial](https://wagnerstechtalk.com/algl/)

<br>

<u><b>Legends Unchained Table Manager</b></u> <br>
Legends Unchained Table Manager, is a application that runs on the 4KP, that starts a local website on your home network. Navigating to the website on your own PC/Mobile gives you tools to edit files on your USB, add new VPX tables, and other utilities. <br>
Table Manager is also developed by us! New features are being added constantly.



<br>
<br>
<br>

![bg2](https://github.com/user-attachments/assets/b8ccd057-27b0-48be-9f23-073cce1df9e6)

## _What security is in place to protect the VPX community?_

The safety of the VPX community is taken extremely seriously within this project.
Below are just a few of the ways we are taking security into consideration:
- When you join the beta, your 4KPs UUID must be provided. This prevents reselling of the USB drives as they will not run on unauthorised machines.
- The applications contain further DRM measures to further prevent reselling of USB drives.
- Tables are added to the USB via a 'Table Manager' application that is ran directly from the 4KP. This means that the USB storage can be encrypted, and direct editing of the files via a PC prohibited .
- Direct links, to safe trusted websites, are used for all table file download links. MD5 Hash's are commonly provided for Rom files so that those a little more technically minded can confirm you have the correct file.
- The Table Manager Wizard uses the [Virtual Pinball Spreadsheet](https://virtualpinballspreadsheet.github.io/) to get even safer direct links
- Table authors are given credit on every table added to the repository

<br>
<br>
<br>

![bg2](https://github.com/user-attachments/assets/b8ccd057-27b0-48be-9f23-073cce1df9e6)

## _Do I have to pay?_

_<ins>**Do not pay for this software!**</ins>_

VPX Standalone and the Legends Unchained Launcher are free!

If you like what we're doing, consider making a donation of any amount to St. Jude at https://www.stjude.org/give.html.


<br>
<br>
<br>
<hr>

[Back to the top](#repo-content-pjax-container)

<br>
<br>
