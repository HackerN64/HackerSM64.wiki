# This tutorial is currently a work in progress, and is not finished.

Welcome to HackerSM64! Whether this is your first time creating a ROM hack for Super Mario 64, an experienced hacker that's moving from binary tools such as ROM Manager, or even a decomp pro installing on a new computer, this is an important reference that you will likely need to use for all of the specific details of setting HackerSM64 up.
| Operating System | Where to Start |
| :---:            | ---
| <img src="https://camo.githubusercontent.com/05eece38536aac5c8437e2cb46362e545443a80922c5e28463530726a6d186ac/68747470733a2f2f6564656e742e6769746875622e696f2f537570657254696e7949636f6e732f696d616765732f7376672f77696e646f77732e737667" width="25" /><br>Windows | If your computer is running Windows, start at the **[Installing WSL](https://github.com/HackerN64/HackerSM64/wiki/Installing-WSL)** page.
| <img src="https://camo.githubusercontent.com/c100a44b540f6bcea3f7bae169d5f75b44e8994a83deeaf2e9b7e7f9523c8bd3/68747470733a2f2f6564656e742e6769746875622e696f2f537570657254696e7949636f6e732f696d616765732f7376672f7562756e74752e737667" width="25" /><br>Ubuntu | If your computer is running Ubuntu, start at the **[Installing Dependencies](https://github.com/HackerN64/HackerSM64/wiki/Installing-Dependencies)** page.
| <img src="https://camo.githubusercontent.com/875b2967090ac970937698e92e1bfeefdc6168b9afb428aabfe321e19d549d74/68747470733a2f2f6564656e742e6769746875622e696f2f537570657254696e7949636f6e732f696d616765732f7376672f6c696e75782e737667" width="25" /><br>Other Linux | If your computer is running a Linux distro other than Ubuntu, it's possible that some commands in this guide will be different for your system (especially if it's not Debian-based). Proceed with caution and start at the **[Installing Dependencies](https://github.com/HackerN64/HackerSM64/wiki/Installing-Dependencies)** page.
| <img src="https://camo.githubusercontent.com/8224804e28d6c0e0ff71792abdd5c129578f42d497bba17734f2e21b1cf134e6/68747470733a2f2f6564656e742e6769746875622e696f2f537570657254696e7949636f6e732f696d616765732f7376672f6170706c652e737667" width="25" /><br>macOS | If your computer is running macOS, set up a virtual machine for Ubuntu. This will not be covered by this guide. Afterwards, start at the **[Installing Dependencies](https://github.com/HackerN64/HackerSM64/wiki/Installing-Dependencies)** page.

## Setting up the Ubuntu terminal

Now, you can launch the newly installed _**Ubuntu**_ application. This will open a terminal not too unlike the Windows Command Line. After some final automatic Ubuntu installation, you will be prompted to create a user account to use with WSL. Enter any username you want as the UNIX username. Once this is entered, you will next need to create a password.

**IMPORTANT: You will not be able to see this password as you type it - there will be no visual feedback whatsoever, not even star characters.** 

Make sure that this password is as secure and memorable as any other password you use online. Write it down somewhere, such as in a password manager. If you use a password manager to generate the password and need to paste it in, you will need to _**right click**_ in the Ubuntu terminal window to paste it. In Ubuntu, CTRL+V will _**not**_ work for pasting.

![image](https://user-images.githubusercontent.com/20480418/168194019-1825e112-391e-42fc-b148-3d2079a91b20.png)

<sup><sup>todo: get a screenshot for this that isn't stolen from Rovert's tutorial</sup></sup>

You will now have access to the full Ubuntu terminal, but there are still some more preliminary steps you will need to do to finish setting it up.

First, enter the command `sudo apt update` into the terminal. (You can paste this into the terminal in the same way as before: by right clicking.) As this is an administrative ("sudo", or "superuser do") command, you will be prompted for the password that you previously entered, which can be typed or pasted (still with no visual feedback). This will now update Ubuntu to the latest version.

Next, enter the command `sudo apt upgrade`. (You will not need to enter your password again, as you just entered it before.) This command will upgrade any built-in packages that came with Ubuntu, such as Python. After it gathers information about these packages, you will be prompted with `Do you want to continue? [Y/n]`; simply enter `y`. After downloading and installing these, WSL itself will now be fully set up.

