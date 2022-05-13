As WSL has its own filesystem, it can be notoriously hard to access through Windows Explorer or through the file interfaces of Blender and other programs. This led to the practice of hackers putting their decomp repositories on their regular Windows-accessible drives, which is actually much slower for compilation, meaning that you'll be stuck waiting for much longer to test out even small changes you make to your hack. Mounting your WSL filesystem as a network drive circumvents this problem, allowing you to have easy access to your files while also keeping a lightning-fast build time.

First, you will want to type the command `cd ~ && explorer.exe .` in your Ubuntu terminal. This will open a Windows Explorer window in your Linux home directory.

Next, you will want to click on `wsl$` in the address bar:

![image](https://user-images.githubusercontent.com/79979276/162232620-72229f2f-3351-45af-9ee4-a3496c55589f.png)

Then, right click the folder called `Ubuntu` (or whatever version you're using) and select _**Map network drive...**_

![image](https://user-images.githubusercontent.com/79979276/162231306-ed0dd283-92f8-4ce7-83a6-5a09f7ad7e61.png)

A window with the same name will appear. Select an unused drive letter to map the folder to (such as `U:` for Ubuntu), and select Finish.

![image](https://user-images.githubusercontent.com/79979276/162233025-9ddc0772-6767-43fe-8d93-9246eb29b0f0.png)

Now, your WSL drive will always be available from Windows applications! For even easier access, you can also pin your user home directory (located at `U:\home\[username]`) to Windows Explorer's Quick Access menu to quickly get to your repositories.

<table>
  <tbody>
    <tr>
      <td align="center">Previous<br><b><a href=https://github.com/HackerN64/HackerSM64/wiki/Setting-up-the-Ubuntu-Terminal>Setting up the Ubuntu Terminal</a></b>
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
      <td align="center">Next<br><b><a href=https://github.com/HackerN64/HackerSM64/wiki/Installing-Dependencies>Installing Dependencies</a></b>
      </td>
    </tr>
  </tbody>
</table>