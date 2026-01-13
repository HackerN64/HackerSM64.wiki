HackerSM64 has a few dependencies that need to be installed on your Linux filesystem in order to compile. 

New Ubuntu installations likely need their package lists updated to find new packages. To update package lists, run the following command:

`sudo apt update`

To install the required dependencies, run this command:

`sudo apt install -y binutils-mips-linux-gnu build-essential git libcapstone-dev pkgconf python3 gcc-mips-linux-gnu`

Note that this repository also requires the `gcc-mips-linux-gnu` package. **This package is no longer provided by apt in Ubuntu 25.10 or newer, meaning you'll either need to downgrade, grab it from elsewhere, or compile it yourself! This process will not be covered in this guide until we have a better solution in place.**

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