The building tools and dependencies that we use for decompilation projects such as this one are only able to be run on Linux. However, most people use Windows, creating a pretty big problem. Luckily, Microsoft provides functionality with Windows that allows you to run a Linux terminal through Windows itself. This is known as Windows Subsystem for Linux, or WSL for short. WSL is what most decomp hackers use for building their projects, and this part of the tutorial will cover installing it.

Installing WSL onto your computer is much simpler now, thanks to a recent Windows update. Before installing, make sure that your version of Windows is fully up to date (on either Windows 10 or 11). This will give you access to the command that streamlines the whole process for you.

Additionally, make sure that virtualization is enabled in your computer's BIOS. This can have different names depending on your CPU and motherboard vendor, but it's typically called either _**AMD SVM**_, _**AMD-V**_, or _**Intel VT-x**_.

Run a command line terminal as an administrator. Enter the command `wsl --install`. This will do most things that you need for installing WSL automatically, defaulting to the Ubuntu distribution. This will also automatically set your WSL version to WSL2, which is much faster than the version used in the past. If you had already installed WSL using the old method in the past and would like to upgrade to WSL2, follow [this guide](https://crouton.net/). <sup>(does not exist yet)</sup>

You can now restart your computer to fully finalize the installation.

<table>
  <tbody>
    <tr>
      <td align="center">Previous<br><b><a href=https://github.com/HackerN64/HackerSM64/wiki/Installing-HackerSM64>Installing HackerSM64</a></b>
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
      <td align="center">Next<br><b><a href=https://github.com/HackerN64/HackerSM64/wiki/Setting-up-the-Ubuntu-terminal>Setting up the Ubuntu terminal</a></b>
      </td>
    </tr>
  </tbody>
</table>