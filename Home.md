# Welcome to the vpx-standalone-alp4k wiki! 

Visit the [Mox's Game Room Discord](https://discord.gg/UMCCp7XZ) for beta access, and live up-to-date information. 

The goal of this wiki is to document knowledge ranging from the basics for casual users to development troubleshooting advice. It will be constantly under construction, and will take a little while to fully flesh out. If you have any ideas or requests for a wiki page, please let us know in the #beta-testers channel in Mox's Discord!

<br>

## What is VPX Standalone for 4KP?
VPX Standalone for 4KP (VPXs for short) is a community driven project to get VPX tables running directly on the AtGames Legends 4KP pinball machine, using only a USB drive!

<br>

### How does it work?

AtGames Legends 4KP has a subset of features called 'Advanced Features'. One of those features allows you to run external applications on the 4KP.
Alongside that, recently the VPX developer community has released 'VPX Standalone', a version of VPX that can be ran on any device.

Leveraging the 4KP's external applications functionality, and VPX Standalone's ability to run on any device, we have found a way to get a VPX Standalone build running via a USB drive!

<br>

### So what exactly are we building here?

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

### What security is in place to protect the VPX community?

The safety of the VPX community is taken extremely seriously within this project.
Below are just a few of the ways we are taking security into consideration:
- When you join the beta, your 4KPs UUID must be provided. This prevents reselling of the USB drives as they will not run on unauthorised machines.
- The applications contain further DRM measures to further prevent reselling of USB drives.
- Tables are added to the USB via a 'Table Manager' application that is ran directly from the 4KP. This means that the USB storage can be encrypted, and direct editing of the files via a PC prohibited .
- Direct links, to safe trusted websites, are used for all table file download links. MD5 Hash's are commonly provided for Rom files so that those a little more technically minded can confirm you have the correct file.
- And future versions of the Table Manager will use the [Virtual Pinball Spreadsheet](https://virtual-pinball-spreadsheet.web.app/) to get even safer direct links
- Table authors are given credit on every table added to the repository

<br>

### Do I have to pay?

<ins>**Do not pay for this software!**</ins>

VPX Standalone and the Legends Unchained Launcher are free!

If you like what we're doing, consider making a donation of any amount to St. Jude at https://www.stjude.org/give.html.

