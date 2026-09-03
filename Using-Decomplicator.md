Decomplicator is a tool that can automate the process of setting up a build environment for HackerSM64, and simplify common decomp ROM hacking tasks, like building the ROM. It is intended to provide newcomers to decomp ROM hacking an easy way to get started on their project.

To get started, [download Decomplicator](https://github.com/LucretiaArc/Decomplicator). You can find the latest version by clicking the link in the project README, or from the Releases section on the right.

_Note: Decomplicator uses MinGW under the hood to build the ROM. You can also set up a MinGW environment separately, if you'd like, by following [this guide](https://github.com/HackerN64/HackerSM64/wiki/Setting-up-MinGW-for-WSL%E2%80%90less-build)._

## Setting up a new project

1. Open Decomplicator, select _Create new project_, then click _Next_.
<br><br><img width="428" height="341" alt="Decomplicator launch screen" src="https://github.com/user-attachments/assets/1c1e58e4-04c2-40c8-ac22-81f6fac5179d" />

2. Select HackerSM64 from the list of project templates, then click _Next_. 
<br><br><img width="428" height="341" alt="Decomplicator project template selection screen" src="https://github.com/user-attachments/assets/0a7056f1-636a-4f68-91dd-cea1a772e3b3" />

3. Select a folder to contain the project by clicking _Browse..._, then click _Next_.
<br><br><img width="428" height="341" alt="Decomplicator project folder selection screen" src="https://github.com/user-attachments/assets/a274ab37-0f16-47da-a998-4e4307777116" />

4. You need to provide your ROM for the US version of Super Mario 64 in order to create a ROM hack. To do this, click _Select ROM..._, then select your ROM. 
Click _Create Project_ to start the setup process.
<br><br><img width="428" height="341" alt="Decomplicator base ROM selection screen" src="https://github.com/user-attachments/assets/99390dd0-60d7-4320-afad-230d702f4d3d" />

5. Decomplicator will set up your project environment for you, downloading all the necessary software and setting up a local HackerSM64 repository in the folder you selected.
<br><br><img width="428" height="341" alt="Decomplicator project setup screen" src="https://github.com/user-attachments/assets/fb94c563-a8a4-48dc-8b83-d874848013af" />

6. When the setup process is complete, you will see a screen like the one below, which lists a few commonly used ROM hacking tools. When you're ready, click _Finish_.
<br><br><img width="428" height="341" alt="Decomplicator project setup success screen" src="https://github.com/user-attachments/assets/64dafd19-a745-43fa-9260-0aa94dad79b2" />

You can open the project later using the list of recent projects on the launch page of Decomplicator, or by opening the project file (decomplicator.toml) in your project folder using the _Open existing project_ option.

## Project actions
Several "actions" are provided, which allow you to easily complete common tasks related to your project. The one you will use the most often is _Build and Play_, which builds the ROM with your changes included, then opens it in your default emulator so that you can test your changes.

You should read through each of the actions to understand what they do. In particular, you should note the _Open Terminal_ button, which will open a terminal inside your project's build environment. If you need to run a command related to your project, you should use the terminal that appears when you click this button.
<br><br><img width="428" height="341" alt="Decomplicator project actions screen" src="https://github.com/user-attachments/assets/5b858717-b385-409c-971f-b37f375661fc" />

## Building the ROM
When you build the ROM (or perform most project actions), a window will appear with two large sections. Since most actions simply run one or more commands, you can see the output and errors from the command(s) in this window.
<br><br><img width="617" height="367" alt="image" src="https://github.com/user-attachments/assets/6ce9e9c9-3962-4a0d-bbaf-02563ab24f27" />

When you're done, click _Close_ to close the action window.