In order to build the ROM, the tools and dependencies that are needed can only be run on Linux. However, most people use Windows, creating a pretty big problem. Luckily, Microsoft provides functionality with Windows that allows you to run a Linux terminal through Windows itself. This is known as Windows Subsystem for Linux, or WSL for short. WSL is what most decomp hackers use for building their projects, and this part of the tutorial will cover installing it.

Installing WSL onto your computer is much simpler now, thanks to a recent Windows update. Before installing, make sure that your version of Windows is fully up to date (on either Windows 10 or 11). This will give you access to the command that streamlines the whole process for you.

Additionally, make sure that virtualization is enabled in your computer's BIOS. This can have different names depending on your CPU and motherboard vendor, but it's typically called either _**AMD SVM**_, _**AMD-V**_, or _**Intel VT-x**_.

Run a command line terminal as an administrator. Enter the command `wsl --install Ubuntu-24.04`. This will do most things that you need for installing WSL automatically, defaulting to the Ubuntu distribution. This will also automatically set your WSL version to WSL2, which is much faster than the version used in the past. **_NOTE: You may omit `Ubuntu-24.04` from the install arguments to install the latest version of Ubuntu, however you will need to follow the advanced toolchain setup later on in this tutorial._**

You can now restart your computer to fully finalize the installation.

***

### Alternative: Upgrading from WSL1

If you had already installed WSL in the past using the old method (such as through Rovert's May 2021 tutorial), you are very likely using WSL1, meaning that your compilation time will be much slower. To check, run `wsl -l -v` in a Command Prompt window. If your WSL version is listed as 1, follow these steps to upgrade:

1. Open _**Windows PowerShell**_ as an administrator. Run this command to ensure that the virtual machine feature is enabled on your computer:
    * `dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart`
2. Restart your computer.
3. Download and run **[this installer](https://wslstorestorage.blob.core.windows.net/wslblob/wsl_update_x64.msi)**, or if you're on an ARM64 machine, **[this one](https://wslstorestorage.blob.core.windows.net/wslblob/wsl_update_arm64.msi)**.
4. Enter `wsl --set-default-version 2` in Command Prompt.
5. Finally, enter `wsl --set-version <distro name> 2` as well, replacing `<distro name>` with the name of your distribution as shown from `wsl -l -v` before, such as `Ubuntu`.

<table>
  <tbody>
    <tr>
      <td align="center">Previous<br><b><a href=https://github.com/HackerN64/HackerSM64/wiki/Installing-HackerSM64>Installing HackerSM64</a></b>
      </td>
      <td align="center">
        <br>
        <b>Installing WSL<br>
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
        <span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span>
      </td>
      <td align="center">Next<br><b><a href=https://github.com/HackerN64/HackerSM64/wiki/Setting-up-the-Ubuntu-Terminal>Setting up the Ubuntu Terminal</a></b>
      </td>
    </tr>
  </tbody>
</table>