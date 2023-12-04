This page covers a good workflow for creating mods for Gang Beasts, using Cement. This isn't the only workflow you can use, but I think it makes your life the easiest.

To briefly explain, we are going to create a solution to house all of our Mod C# projects, and also make all of our Mods be stored in the same GitHub repo.

# Downloading Visual Studio
I'm leaving this blank for now. Just download Visual Studio as well as .NET

# Creating a solution and project
Open Visual Studio, and select the 'Create a new project' option on the right.

Then you want to select the 'Class Library' option, and click 'Next', in the bottom right corner.
![image](https://github.com/HueSamai/CementSource/assets/41068713/fd516ef4-6f07-428e-a207-c7d5f79e9f29)

Then fill out on the following page, your project name (the name of your Mod), your solution name (your solution houses all of your Mods, so it can be called something like MyCementMods, ModProjects, or anything else you find fitting), and then you can select a location, where your projects will be stored. Click 'Next'.
![image](https://github.com/HueSamai/CementSource/assets/41068713/5ed7a40a-5b94-4360-a59f-16dc70b99115)

On the next page, you will see a drop down of which .NET framework you want to use. Select '.NET standard 2.0'.
![image](https://github.com/HueSamai/CementSource/assets/41068713/9c65cd31-d8c4-4590-9670-1068d41c75d6)

Then click 'Create'. It will take a bit to create your project, just wait.

Once it's done you should see a screen like this:
![image](https://github.com/HueSamai/CementSource/assets/41068713/9142a77c-49d9-46f9-aeac-6d7c5a6d7f73)

Boom! You've created a project!

# Managing mods

## Creating a new mod project
To create a new mod project in your solution, right click on your solution in the Solution Explorer on the left, or click on File in the menu at the top, on the left. 

Then select 'Add', and 'New Project'. The menus will be similar to the above 'Creating a solution and project' section.

You must select a 'Class Library' project, like before, then click 'Next'. 
There won't be a solution name field, so just fill out the project name, which is the name of your mod, and DON'T change the location, then click 'Next', and then 'Create', on the next page.

## Adding dependencies
You are going to need to add dependencies, so that your project can access the code from other projects, especially from Cement and Gang Beasts.

I'm going to go through the process of adding the required Gang Beasts '.dll's, and the 'Cement.dll', which contains the source code of Cement, but the process for adding another dependency is the same.

Start by finding the project you want to add a dependency to in the solution explorer, and going to 'Dependencies'.
![image](https://github.com/HueSamai/CementSource/assets/41068713/59612279-955a-4dfa-ab57-4ff0695cdfe3)

Then right click on it and select, 'Add project reference'.
![image](https://github.com/HueSamai/CementSource/assets/41068713/c1eeb2fb-87cb-44b4-96d2-786511058517)

On the menu that popped up, select 'Browse'.
![image](https://github.com/HueSamai/CementSource/assets/41068713/41e37341-e146-4ae9-857c-64ff6a8ebcad)

Locate your Gang Beasts folder, go into the 'Gang Beasts_Data', and then the 'Managed' folder, and select the 'Assembly-CSharp.dll' file.
![image](https://github.com/HueSamai/CementSource/assets/41068713/1f86a3e6-634d-477a-859e-484e98e0fef2)

You also want to scroll down, hold in control (to select multiple files), and select the 'UnityEngine.CoreModule.dll'.

Then you can click 'Add', in the bottom right.
![image](https://github.com/HueSamai/CementSource/assets/41068713/c9685ae6-8c3c-4711-847b-2bc4dccef426)

Note: If you ever get an error saying you are missing a dependency, you will most probably find the '.dll' file in the 'Managed' folder. All of the Unity modules, for Physics, UI, Audio, etc. are found in this folder, and if you want to work with those things, you will need to add those dependencies.

Then to add the 'Cement.dll', click 'Browse' again, and go back to your Gang Beasts' folder, but this time, go into your 'BepInEx' folder, then 'plugins', then 'Cement', and then select the 'Cement.dll' file, and click 'Add' in the bottom right.
![image](https://github.com/HueSamai/CementSource/assets/41068713/e55cba86-ba41-4f2c-a87f-dafe502224e3)

Now you can click 'Ok', and then wait a bit for the menu to disappear and the '.dll' files to be added as dependencies.
![image](https://github.com/HueSamai/CementSource/assets/41068713/56571fb6-ed33-4c74-b2f2-db3981942dc0)

## Creating necessary files
All Cement mods need a '.cmt' file which contains data about your mod. Go [here](https://github.com/HueSamai/CementSource/wiki/Cement-Files-(.cmt)) to learn more about cement files.

Once you've read that, you will realise we need to create a 'message' and 'version' file, to store our mod's message and the latest version of our mod.
