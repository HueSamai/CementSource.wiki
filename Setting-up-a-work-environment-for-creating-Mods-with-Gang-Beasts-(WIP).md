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

## Adding necessary files
We need to add helper files for our Cement mod, which will be hosted somewhere online, so that Cement can access information of our mods, such as the Latest version of our mods, to know if it should install a later version, the message to display when our mod is loaded, and the latest version of the Cement file for our mod, so that if we ever add new dependencies or parameters, the cement file gets updated automatically.

You should go [here](https://github.com/HueSamai/CementSource/wiki/Cement-Files-(.cmt)) to read more about Cement files, and how they are read by Cement,  so that you know what you need for your mod to work.

To Add any file, right click on the Project you want to add the file to, then click on 'Add', and then 'New Item...'.
![image](https://github.com/HueSamai/CementSource/assets/41068713/74a6a6b2-6942-4343-845d-99dc193b13c3)

A menu will pop up with a list of options to pick from. Pick the 'Text File' one.
![image](https://github.com/HueSamai/CementSource/assets/41068713/e8c4afc9-2cbe-4872-90dd-d3040a23f462)

If you can't find the 'Text File' option, you can always search for it in the top right.

At the bottom there will be a field to enter a name for your text file, as well as an extension. Any extension will work here, except for no extension. If no extension is provided it will default to '.txt'.

When you've given your file the name and extension, you can click 'Add', in the bottom right.
![image](https://github.com/HueSamai/CementSource/assets/41068713/5b24f65c-d053-4477-ba24-08a19e8343ab)

Now let's create all the files we need. You don't have to do them in any specific order. 

* You need to create a file to store the Latest Version of your mod. This can be called anything but I usually call mine 'version.txt'
* You need to create a file to store the message that your mod displays. I usually call this 'message.txt'.

Note: You don't actually need to a file for the message of your mod, but it is better practice to have one, in case you want to change it. Otherwise you can just have a static message in the Cement file. Also if your message file is modified, you don't need to publish a new version of the mod, because Cement fetches the message every time it loads the game, so it will automatically update, without you issuing a new version. Don't worry if you don't know how to publish a new version, it will be discussed later on.

* You need to create a cement file. This file MUST have the '.cmt' extension, so when adding a file, make sure you delete the '.txt' extension and give it a '.cmt' one. The name of this file can be anything, but obviously it would be the best practice to call it the name of your mod.

Now we're all done with adding all the files we need! We still need to fill out their contents, but in order to do that you need to read the section on 'Hosting files on GitHub' first, and then return here. If you've already setup a GitHub repo for your project, then you don't need to do it again.



# Hosting files on GitHub

In order for our Cement files to work, we need a site to host them on. GitHub is a very good choice, and also has version control, as well as allowing multiple creators to collaborate. If you don't know how Cement files work, click [here](https://github.com/HueSamai/CementSource/wiki/Cement-Files-(.cmt)) to go to the wiki page on them. You only need to setup a GitHub repo once, for your whole solution, so only when you create your first mod. After that, it will be setup for all your other mods you create in that solution.

Firstly you need to go to [GitHub](https://github.com), the site you are currently on, and create an account. Then go [here](https://git-scm.com/downloads) to download git, which allows you to publish changes to GitHub.

Then in Visual Studio, click on 'Git', at the top, and then 'Create Git Repository...'. This will create a new repository, to which we can upload our mod files to, for ALL our mods. Therefore, we can have all our mods in on place instead of having a new repo, for every single mod we make.


![image](https://github.com/HueSamai/CementSource/assets/41068713/e242607f-1125-425e-a247-8d75c3891b3b)


Make sure on the left you select 'GitHub' as the remote location.
![image](https://github.com/HueSamai/CementSource/assets/41068713/9cad9c3e-1a3f-45a4-ba4d-92633c67db41)

IMPORTANT! Make sure 'Private repository' is UNCHECKED. You NEED your repo to be public, otherwise Cement won't be able to access them and therefore won't be able to download them.
![image](https://github.com/HueSamai/CementSource/assets/41068713/3634905b-b5a7-4c66-9c8e-7bf1a680890b)

Under account, if you don't have any account selected, click on the button next to 'Account' and then click on 'Add a new account', it will ask to open your browser, and then might want you to log in to GitHub, and also click on an Allow button, to allow Visual Studio to access some parts of your account. This is just so that Visual Studio can push files to GitHub for you.
![image](https://github.com/HueSamai/CementSource/assets/41068713/a407c895-4945-4166-a6f8-898afa0b0b4e)

Then click on 'Create and Push' in the bottom right of the menu.
![image](https://github.com/HueSamai/CementSource/assets/41068713/33e9edbc-b4fd-4d87-91c7-34556dbf16db)
