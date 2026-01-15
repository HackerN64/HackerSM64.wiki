HackerSM64 has a few dependencies that need to be installed on your Linux filesystem in order to compile. 

New Ubuntu installations likely need their package lists updated to find new packages. To update package lists, run the following command:

`sudo apt update`

To install the required dependencies, run this command (**Ubuntu 25.04 and previously**):

`sudo apt install -y binutils-mips-linux-gnu build-essential git libcapstone-dev pkgconf python3 gcc-mips-linux-gnu`

**On Ubuntu 25.10** custom MIPS toolchain has to be used. Install the other dependencies

`sudo apt install -y build-essential git libcapstone-dev pkgconf python3 ripgrep unzip`

Download the toolchain for your platform (x86_64 or ARM64)

x86_64: https://github.com/aglab2/winn64libs/releases/download/2.0/n64libs-nix.zip

ARM64: https://github.com/aglab2/winn64libs/releases/download/2.0/n64libs-nix-arm64.zip

```
cd ~
wget https://github.com/aglab2/winn64libs/releases/download/2.0/n64libs-nix.zip
unzip ./n64libs-nix.zip
```

Extract the toolchain and place it in /opt (assuming extracted zip in Downloads folder)
```
sudo mv ~/sdk /opt/n64-sdk
```

Add toolchain path to PATH in ~/.bashrc or other rc script for your shell interpreter
```
echo PATH=\$PATH:/opt/n64-sdk/bin >> ~/.bashrc
```

Restart the terminal to apply ~/.bashrc changes. You should be able to see
```
 $ mips-n64-gcc --version
mips-n64-gcc (GCC) 14.3.0
Copyright (C) 2024 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
```

You should be able to build the repo using `make`:
```
 $ make -j12
...
0f81cb60eb00cdb535d874526e548355315641d3  build/us_n64/sm64.z64
Build succeeded.
==== Build Options ====
Version:        us
Microcode:      f3dzex
Console:        n64
```

***

If you're using a Linux distro other than Ubuntu or Debian, these are the install strings you should use instead:

#### Fedora/CentOS/RHEL
 - `sudo dnf update`
 - `sudo dnf install binutils-mips64-linux-gnu base-devel git capstone-devel pkgconf python3 gcc-mips64-linux-gnu`

#### Arch/Manjaro/Steam Deck
##### We have an unofficial PKGBUILD now!
 - Use a quicker build script to both install dependencies and build the game!
    - Baseroms must be placed in your home folder (`/home/(username)/` or `~/`)
    - Download the [PKGBUILD](https://gist.githubusercontent.com/someone2639/27783d5990290ff81c8f1326cbc8efcf/raw/d32ee124b2bdc819e87ca0cf826802941b26dba4/PKGBUILD) and place in a new folder
    - Run `makepkg -s` in that folder
    - Your repository will live in `(that folder)/src/HackerSM64-develop-2.1.0` for you to play around with (or move to an easier location)
##### Grab Dependencies Manually
 - `sudo pacman -Syu`
 - `sudo pacman -S git make capstone gcc pkgconf`
 - You will also need some packages from the AUR:
    - First, get `mips64-elf-gcc-stage1`
    - Next, install `mips64-elf-binutils` and `mips64-elf-gcc`
    - If you do not want to use AUR, follow the same steps as Ubuntu to install a custom toolchain.

<table>
  <tbody>
    <tr>
      <td align="center">Previous<br><b><a href=https://github.com/HackerN64/HackerSM64/wiki/Mounting-WSL-to-Drive>Mounting WSL to Drive</a></b>
      </td>
      <td align="center">
        <br>
        <b>Installing Dependencies<br>
        <i><a href=https://github.com/HackerN64/HackerSM64/wiki/Installing-HackerSM64>Installing HackerSM64</a></b></i><br>
        <span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span>
        <span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span>
        <span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span>
        <span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span>
        <span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span>
        <span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span>
        <span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span>
        <span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span>
        <span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span>
        <span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span>
        <span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span>
      </td>
      <td align="center">Next<br><b><a href=https://github.com/HackerN64/HackerSM64/wiki/Setting-up-a-Hack-Repository>Setting up a Hack Repository</a></b>
      </td>
    </tr>
  </tbody>
</table>