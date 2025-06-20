# Info
For now, this is still in a very experimental stage and mostly aligned to my own needs/setup. I will update this accordingly when I feel like it.

I am using JetBrains Rider 2025.1 for this project and I don't plan to put in any effort to make this work in any other way. If you want to use other tools, feel free to do so but I cannot support this (unless you help me implement this without breaking stuff).

## Directory.Build.props
You have to update some paths in the TDUIMOD/Directory.Build.props file
* GameAbsoluteDir needs to point to your installation directory of Tower Dominion
* Net6Dir needs to point to your local installation of dotnet 6. For some reason, compilation does not work when using what MelonLoader creates for some files

## Building the project
When building the project, the game will start right after. If you don't like this, comment out the part in the TDUIMOD/TowerDominionUIMod.csproj accordingly

## Unity preparation
Install Unity 2022.3.21f1
In order to correctly use the Unity project, you need to copy some of the game assets to this project. Make sure the paths are correct and do not change. No original game assets should ever make it into this repo. The .gitignore file will be updated whenever needed.

Use AssetRipper to extract the assets of the game. Copy the following directories into the Unity Project:
* Sprite
* Texture2D

Build the Addressables in Unity by going to:

`Window -> Asset Management -> Addressables -> Groups`

In this window, find the Build dropdown on the top right, click `New Build -> Default Build Script`