<a id="top"></a>
**Table of Contents** <br>

- [What is VPX Standalone for 4KP?](#what-is-vpx-standalone-for-4kp)   <br>

- [Do you support the HDP?](#do-you-support-the-hdp)   <br>

- [How does it work?](#how-does-it-work)   <br>

- [Can this replace my OTG PC / Buying Native 4KP Tables?](#can-this-replace-my-otg-pc--buying-native-4kp-tables)   <br>

- [So what exactly are we building here?](#so-what-exactly-are-we-building-here)   <br>

- [What security is in place to protect the VPX community?](#what-security-is-in-place-to-protect-the-vpx-community)   <br>

- [Do I have to pay?](#do-i-have-to-pay)   <br>

- [❤ Donate](#-donate)   <br>

[Jump to the bottom](#bottom)

<br>

<!-- LARGE GAP -->
<p align="center">
<picture>
  <source media="(max-width: 500px)" srcset="https://github.com/user-attachments/assets/896cc8a1-cca4-4d50-8838-ee1854aaee98">
  <img src="https://github.com/user-attachments/assets/6cfe524a-0724-49b4-ac52-3a97a8dcf848" alt="steps">
</picture>
</p>


## _What is VPX Standalone for 4KP?_
VPX Standalone for 4KP (VPXS or VPXS 4KP for short) is a community driven project to get VPX tables running directly on the AtGames Legends 4KP pinball machine, using only a USB drive!

The main goals of the project:  <br>

- _Get VPXS tables running, and optimised, for the 4KP!_ <br>

- _Build supporting tools that make it as easy as possible for the average person to install VPX tables!_ <br>

- _Build a lovely supporting community alongside the project!_ <br>

<br>

![20250217_162537222](https://github.com/user-attachments/assets/2d47d4c1-8ee7-4431-8cc3-4469cba0b368)

<br>
<br>
<br>


<!-- LARGE GAP -->
<p align="center">
<picture>
  <source media="(max-width: 500px)" srcset="https://github.com/user-attachments/assets/896cc8a1-cca4-4d50-8838-ee1854aaee98">
  <img src="https://github.com/user-attachments/assets/6cfe524a-0724-49b4-ac52-3a97a8dcf848" alt="steps">
</picture>
</p>


## _Do you support the HDP?_
Yes, we do!

<br>
<br>
<br>


<!-- LARGE GAP -->
<p align="center">
<picture>
  <source media="(max-width: 500px)" srcset="https://github.com/user-attachments/assets/896cc8a1-cca4-4d50-8838-ee1854aaee98">
  <img src="https://github.com/user-attachments/assets/6cfe524a-0724-49b4-ac52-3a97a8dcf848" alt="steps">
</picture>
</p>


## _How does it work?_

Simply install the `Table Manager` onto your USB, plug it into your 4KP, load the Table Manager app on your 4KP.

Once its loaded you will see a website URL. Navigate to that website on your PC install VPXS tables right onto your machine!

<br>

<details>
<summary>ℹ️ How does it work on a technical level?</summary>

<br>

AtGames Legends 4KP has the ability to run 'General Loader' apps. These programs can technically be anything, and allow developers to build custom apps that can be ran directly on the 4KP. <br><br>

Alongside that, the VPX developer community has released 'VPX Standalone', a version of VPX that can be ran on any device. <a href="https://github.com/vpinball/vpinball/tree/master/standalone">[Link to VPXS project]</a> <br><br>
Leveraging the 4KP's general loader functionality, and VPX Standalone's ability to run on any device, Nix and cth77 found a way to get a VPX Standalone build running on general loader via a USB drive!

<br>
<br>

</details>


<br>
<br>
<br>

<!-- LARGE GAP -->
<p align="center">
<picture>
  <source media="(max-width: 500px)" srcset="https://github.com/user-attachments/assets/896cc8a1-cca4-4d50-8838-ee1854aaee98">
  <img src="https://github.com/user-attachments/assets/6cfe524a-0724-49b4-ac52-3a97a8dcf848" alt="steps">
</picture>
</p>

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

<!-- LARGE GAP -->
<p align="center">
<picture>
  <source media="(max-width: 500px)" srcset="https://github.com/user-attachments/assets/896cc8a1-cca4-4d50-8838-ee1854aaee98">
  <img src="https://github.com/user-attachments/assets/6cfe524a-0724-49b4-ac52-3a97a8dcf848" alt="steps">
</picture>
</p>


## _So what exactly are we building here?_

There are 3 components to VPXs on the 4KP: <br>
- Table Manager <br>
- Launcher <br>
- Bundle <br>

<br>

<u><b>Table Manager</b></u> <br>
The Table Manager is a application that runs on the 4KP and starts a local website on your home network. <br>
Navigating to the website on your own PC/Mobile gives you tools to edit files on your USB, add new VPX tables, and other utilities. <br>
This is the 'secret sauce' to making VPXS so easy to use on the 4KP. No more difficult VPX folder structures!!

<br>

<u><b>Launcher</b></u> <br>
The launcher is the General Loader application Nix built that runs the VPXS bundle. <br>
There is one launcher for every VPXS table you have installed on your machine. <br>
Launchers have built in DRM and security features to protect the VPX community. <br>

<br>

<u><b>Bundle</b></u> <br>
The bundle is the specific version of VPXS that we run. <br>
This is a big collaboration between the VPX developers, the VPX standalone developers, and ourselves! <br>
They build the main VPX/VPXS versions, and we make our own tweaks to get it working smoother and faster specifically on the 4KP. <br>
Any useful fixes or changes we make are then passed back into the main VPXS builds for everyone to benefit from!





<br>
<br>
<br>

<!-- LARGE GAP -->
<p align="center">
<picture>
  <source media="(max-width: 500px)" srcset="https://github.com/user-attachments/assets/896cc8a1-cca4-4d50-8838-ee1854aaee98">
  <img src="https://github.com/user-attachments/assets/6cfe524a-0724-49b4-ac52-3a97a8dcf848" alt="steps">
</picture>
</p>

## _What security is in place to protect the VPX community?_

The safety of the VPX community is taken extremely seriously within this project.
Below are just a few of the ways we are taking security into consideration: <br>

- Your 4KPs UUID numbers are recorded, and this gives us the ability to block unauthorised machines. <br>

- The launcher contain further DRM measures to further prevent reselling of USB drives. <br>

- Tables can only be added via the Table Manager. This means you cannot add tables directly via plugging the USB into a computer, further preventing USB stick sellers. <br>

- Direct links, to safe trusted websites, are used for all table file download links. MD5 Hash's are commonly provided for Rom files so that those a little more technically minded can confirm you have the correct file. <br>

- The Table Manager Wizard uses the [Virtual Pinball Spreadsheet](https://virtualpinballspreadsheet.github.io/) to get even safer direct links  <br>

- Table authors are given credit on every table added to the repository. <br>

- The Table Manager Wizard download links have cool-down timers to make it difficult to bulk load tables (aka given a folder of files to upload via Table Manager) <br>

<br>
<br>
<br>

<!-- LARGE GAP -->
<p align="center">
<picture>
  <source media="(max-width: 500px)" srcset="https://github.com/user-attachments/assets/896cc8a1-cca4-4d50-8838-ee1854aaee98">
  <img src="https://github.com/user-attachments/assets/6cfe524a-0724-49b4-ac52-3a97a8dcf848" alt="steps">
</picture>
</p>

## _Do I have to pay?_

_<ins>**Do not pay for this software!**</ins>_

VPX Standalone, the Table Manager, Legends Unchained Launcher, and all files required to install tables are free! 

<br>
<br>
<br>

<!-- LARGE GAP -->
<p align="center">
<picture>
  <source media="(max-width: 500px)" srcset="https://github.com/user-attachments/assets/896cc8a1-cca4-4d50-8838-ee1854aaee98">
  <img src="https://github.com/user-attachments/assets/6cfe524a-0724-49b4-ac52-3a97a8dcf848" alt="steps">
</picture>
</p>

## _❤ Donate_

If you like what we're doing, consider making a donation to one of the below charities chosen by the team:


> [!TIP]
> CHECK OUT OUR TILTIFY FUNDRAISER!! 🩷🔥 <br>
> [St Jude's Fundraiser!](https://tilt.fyi/IA4CYXE3nM)



- **n-i-x** and **cth77's** charity of choice is [St Jude's](https://tilt.fyi/IA4CYXE3nM)
- **Wraiths** is [Child's Play](https://www.childsplaycharity.org/) and [MSF/Doctors Without Borders](https://msf.org.uk/)
- and **Osies** is [Trans Actual](https://transactual.org.uk/) and [Mermaids](https://mermaidsuk.org.uk/)


<br>
<br>
<br>
<hr>

[Back to the top](#top)

<a id="bottom"></a>

<br>
<br>
