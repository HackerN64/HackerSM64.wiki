# This tutorial is currently a work in progress, and is not finished.

Welcome to HackerSM64! Whether this is your first time creating a ROM hack for Super Mario 64, an experienced hacker that's moving from binary tools such as ROM Manager, or even a decomp pro installing on a new computer, this is an important reference that you will likely need to use for all of the specific details of setting HackerSM64 up.

***

#### Table of Contents  
* [Installing WSL](#installing-wsl)
    * [Enabling WSL](#enabling-wsl)
    * [Installing the Ubuntu terminal](#installing-the-ubuntu-terminal)
    * [Setting up the Ubuntu terminal](#setting-up-the-ubuntu-terminal)

# Installing WSL
**Only follow this section if you are using a Windows computer! If you are using Linux, you can skip to [Installing Dependencies](#installing-dependencies).**

**OSX is not currently supported by this guide. You will need a Ubuntu virtual machine if you are on OSX.**

The building tools and dependencies that we use for decompilation projects such as this one are only able to be run on Linux. However, most people use Windows, creating a pretty big problem. Luckily, Microsoft provides functionality with Windows that allows you to run a Linux terminal through Windows itself. This is known as Windows Subsystem for Linux, or WSL for short. WSL is what most decomp hackers use for building their projects, and this part of the tutorial will cover installing it.

## Enabling WSL

First, you need to enable this functionality within Windows itself. Open up the _**Control Panel**_, and click on _**Programs and Features**_. On the sidebar of the Programs and Features window, there will be a link labelled _**Turn Windows features on or off**_. Click this.

![image](https://user-images.githubusercontent.com/20480418/168187166-5908b80d-8946-4f7c-96ec-56ef249d9e8b.png)

Alternatively, you can also use the Start menu search tool and type _**Turn Windows features on or off**_ to get to this point.

A new window called "Windows Features" will be opened, which has a long list of toggleable Windows features. Scroll to the bottom of this window, and make sure that _**Windows Subsystem for Linux**_ is checked. (You will also need PowerShell, but this should be checked by default.)

![image](https://user-images.githubusercontent.com/20480418/168187934-7ed574cc-2e26-4afd-bc8e-3d58573f9755.png)

You should now be prompted to restart your computer for this to finish enabling. Do this, then move to the following section.

## Installing the Ubuntu terminal

Although you have enabled WSL within your computer, this does not actually allow you to immediately start using it. You now need to download a separate program to access the terminal. On the Microsoft Store, a number of different Linux distributions are provided for use with WSL. For hacking, you should be using Ubuntu.

Open the _**Microsoft Store**_ on your computer. On its search bar, type in _**"ubuntu"**_. The first result that comes up, simply called "Ubuntu", should be the one that you want. Install this.

![image](https://user-images.githubusercontent.com/20480418/168188911-a6758cd3-f461-4196-82d4-0243093bf293.png)

## Setting up the Ubuntu terminal

Now, you can launch the newly downloaded _**Ubuntu**_ application. This will open a terminal not too unlike the Windows Command Line.
