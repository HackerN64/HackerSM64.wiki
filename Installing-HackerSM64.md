# This tutorial is currently a work in progress, and is not finished.

Welcome to HackerSM64! Whether this is your first time creating a ROM hack for Super Mario 64, an experienced hacker that's moving from binary tools such as ROM Manager, or even a decomp pro installing on a new computer, this is an important reference that you will likely need to use for all of the specific details of setting HackerSM64 up.

***

#### Table of Contents  
* [Installing WSL](#installing-wsl)
    * [Enabling WSL](#enabling-wsl)
    * [Installing the Ubuntu terminal](#installing-the-ubuntu-terminal)
    * [Setting up the Ubuntu terminal](#setting-up-the-ubuntu-terminal)
    * [Upgrading to WSL2](#upgrading-to-wsl2)

# Installing WSL
**Only follow this section if you are using a Windows computer! If you are using Linux, you can skip to [Installing Dependencies](#installing-dependencies).**

**OSX is not currently supported by this guide. You will need a Ubuntu virtual machine if you are on OSX.**

The building tools and dependencies that we use for decompilation projects such as this one are only able to be run on Linux. However, most people use Windows, creating a pretty big problem. Luckily, Microsoft provides functionality with Windows that allows you to run a Linux terminal through Windows itself. This is known as Windows Subsystem for Linux, or WSL for short. WSL is what most decomp hackers use for building their projects, and this part of the tutorial will cover installing it and setting it up.

## Enabling WSL

Installing WSL onto your computer is much simpler now, thanks to a recent Windows update. Before installing, make sure that your version of Windows is fully up to date (on either Windows 10 or 11). This will give you access to the command that streamlines the whole process for you.

Additionally, make sure that virtualization is enabled in your computer's BIOS. This can have different names depending on your CPU and motherboard vendor, but it's typically called either _**AMD SVM**_, _**AMD-V**_, or _**Intel VT-x**_.

Run a command line terminal as an administrator. Enter the command `wsl --install`. This will do most things that you need for installing WSL automatically, defaulting to the Ubuntu distribution. This will also automatically set your WSL version to WSL2, which is much faster than the version used in the past. If you had already installed WSL using the old method in the past and would like to upgrade to WSL2, follow [this guide](https://crouton.net/). <sup>(does not exist yet)</sup>

You can now restart your computer to fully finalize the installation.

## Setting up the Ubuntu terminal

Now, you can launch the newly installed _**Ubuntu**_ application. This will open a terminal not too unlike the Windows Command Line. After some final automatic Ubuntu installation, you will be prompted to create a user account to use with WSL. Enter any username you want as the UNIX username. Once this is entered, you will next need to create a password.

**IMPORTANT: You will not be able to see this password as you type it - there will be no visual feedback whatsoever, not even star characters.** 

Make sure that this password is as secure and memorable as any other password you use online. Write it down somewhere, such as in a password manager. If you use a password manager to generate the password and need to paste it in, you will need to _**right click**_ in the Ubuntu terminal window to paste it. In Ubuntu, CTRL+V will _**not**_ work for pasting.

![image](https://user-images.githubusercontent.com/20480418/168194019-1825e112-391e-42fc-b148-3d2079a91b20.png)

<sup><sup>todo: get a screenshot for this that isn't stolen from Rovert's tutorial</sup></sup>

You will now have access to the full Ubuntu terminal, but there are still some more preliminary steps you will need to do to finish setting it up.

First, enter the command `sudo apt update` into the terminal. (You can paste this into the terminal in the same way as before: by right clicking.) As this is an administrative ("sudo", or "superuser do") command, you will be prompted for the password that you previously entered, which can be typed or pasted (still with no visual feedback). This will now update Ubuntu to the latest version.

Next, enter the command `sudo apt upgrade`. (You will not need to enter your password again, as you just entered it before.) This command will upgrade any built-in packages that came with Ubuntu, such as Python. After it gathers information about these packages, you will be prompted with `Do you want to continue? [Y/n]`; simply enter `y`. After downloading and installing these, WSL itself will now be fully set up.

