HackerSM64 has a few dependencies that need to be installed on your Linux filesystem in order to compile. 

In your Ubuntu terminal, run this command:

`sudo apt install -y binutils-mips-linux-gnu build-essential git libcapstone-dev pkgconf python3 gcc-mips-linux-gnu`

Note that, unlike the vanilla SM64 decompilation repository, this repository also requires the `gcc-mips-linux-gnu` package.

***

If you're using a Linux distro other than Ubuntu, these are the install strings you should use instead:

#### Fedora/CentOS/RHEL
 - `sudo dnf update`
 - `sudo dnf install binutils-mips64-linux-gnu base-devel git capstone-devel pkgconf python3 gcc-mips-linux-gnu`

#### Arch/Manjaro
 - `sudo pacman -Syu`
 - `sudo pacman -S git make capstone g++ gcc pkgconf`
 - You will also need to get `mips64-elf-binutils` and `mips64-elf-gcc` from the AUR.

<table>
  <tbody>
    <tr>
      <td align="center">Previous<br><b><a href=https://github.com/HackerN64/HackerSM64/wiki/Mounting-WSL-as-a-Network-Drive>Mounting WSL as a Network Drive</a></b>
      </td>
      <td align="center">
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