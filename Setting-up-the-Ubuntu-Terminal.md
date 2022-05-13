Now, you can launch the newly installed _**Ubuntu**_ application. This will open a terminal not too unlike the Windows Command Line. After some final automatic Ubuntu installation, you will be prompted to create a user account to use with WSL. Enter any username you want as the UNIX username. Once this is entered, you will next need to create a password.

**IMPORTANT: You will not be able to see this password as you type it - there will be no visual feedback whatsoever, not even star characters.** 

Make sure that this password is as secure and memorable as any other password you use online. Write it down somewhere, such as in a password manager. If you use a password manager to generate the password and need to paste it in, you will need to _**right click**_ in the Ubuntu terminal window to paste it. In Ubuntu, CTRL+V will _**not**_ work for pasting.

![image](https://user-images.githubusercontent.com/20480418/168194019-1825e112-391e-42fc-b148-3d2079a91b20.png)

<sup><sup>todo: get a screenshot for this that isn't stolen from Rovert's tutorial</sup></sup>

You will now have access to the full Ubuntu terminal, but there are still some more preliminary steps you will need to do to finish setting it up.

First, enter the command `sudo apt update` into the terminal. (You can paste this into the terminal in the same way as before: by right clicking.) As this is an administrative ("sudo", or "superuser do") command, you will be prompted for the password that you previously entered, which can be typed or pasted (still with no visual feedback). This will now update Ubuntu to the latest version.

Next, enter the command `sudo apt upgrade`. (You will not need to enter your password again, as you just entered it before.) This command will upgrade any built-in packages that came with Ubuntu, such as Python. After it gathers information about these packages, you will be prompted with `Do you want to continue? [Y/n]`; simply enter `y`. After downloading and installing these, WSL itself will now be fully set up.

<table>
  <tbody>
    <tr>
      <br>
      <td align="center">Previous<br><b><a href=https://github.com/HackerN64/HackerSM64/wiki/Installing-WSL>Installing WSL</a></b><br>
      <span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span>
      <span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span>
      <span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span>
      <span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span>
      </td>
      <td align="center">
        <br>
        <b>Setting up the Ubuntu Terminal<br>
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
      <td align="center">Next<br><b><a href=https://github.com/HackerN64/HackerSM64/wiki/Mounting-WSL-as-a-Network-Drive>Mounting WSL as a Network Drive</a></b>
      </td>
    </tr>
  </tbody>
</table>