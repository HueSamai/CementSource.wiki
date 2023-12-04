This page covers a good workflow for creating mods for Gang Beasts, using Cement. This isn't the only workflow you can use, but I think it makes your life the easiest.

To briefly explain, we are going to create a solution to house all of our Mod C# projects, and also make all of our Mods be stored in the same GitHub repo.

# Downloading Visual Studio
I'm leaving this blank for now. Just download Visual Studio as well as .NET

# Creating a solution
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
To create a new mod project in your solution, right click on your solution in the Solution Explorer on the left, or click on File in the menu at the top, on the left. 

Then select 'Add', and 'New Project'. The process will be similar to the above ![Creating a solution](https://github.com/HueSamai/CementSource/wiki/Setting-up-a-work-environment-for-creating-Mods-with-Gang-Beasts-(WIP)#creating-a-solution) section.
