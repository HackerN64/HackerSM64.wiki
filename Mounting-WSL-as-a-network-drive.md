
# Mounting WSL as a network drive

The purpose of this is to allow you to easily access your WSL files in Windows explorer, or through Blender/other program's file interfaces. This is essential because it allows you to have your repo directly inside of WSL, which can prevent various permission issues, while **dramatically** speeding up compilation time!

___

- In the WSL terminal type `cd ~ && explorer.exe .` (This will open an explorer window in your Linux home directory)
- Click `wsl$` in the Address Bar:  <br />

![image](https://user-images.githubusercontent.com/79979276/162232620-72229f2f-3351-45af-9ee4-a3496c55589f.png)

- right click the `Ubuntu` folder (or whatever distro/version of Linux that you have) and select `Map network drive...`

![image](https://user-images.githubusercontent.com/79979276/162231306-ed0dd283-92f8-4ce7-83a6-5a09f7ad7e61.png)

- Now just choose a fake drive letter and hit finish! <br />

![image](https://user-images.githubusercontent.com/79979276/162233025-9ddc0772-6767-43fe-8d93-9246eb29b0f0.png)

Now, your WSL drive will always be available from Windows applications!