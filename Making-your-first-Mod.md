Before reading this page you are going to want to first read the wiki page on [setting up a mod project](https://github.com/HueSamai/CementSource/wiki/Setting-up-a-work-environment-for-creating-Cement-mods).

If you've already read that, then you're good to go and to begin programming!

> **_NOTE:_** nothing explained in the wiki page on setting up a modding environment will be explained in full detail on this page. So if you have forgotten how to do something, go back to that wiki page.

# Explanation of how code gets loaded into Gang Beasts

The programming language we are going to be using is C# (pronounced CSharp, not C hashtag). C# code is stored in files with the `.cs` file extension. These files contain human readable versions of our code, but in order for the computer to understand and run the code we need to `compile` it. Compiling is the process of turning human readable code, into machine code (code that the computer can actually understand). We also want Cement to be able to load our code, so we compile it into a Dynamiced Linked Library or DLL for short. DLL's are just another file type (with the `.DLL` file extension) which store code, but they can't execute code on their own and need to be loaded in by an executable, such as Gang Beasts, which is where Cement comes in. 

Luckily, all of the compiling of our code is handled for us by Visual Studio, using a C# compiler (a program that compiles C# code), and the loading of the code into Gang Beasts, is handled by Cement. So all we have to do, is actually code our mod.

# Coding our mod

## Opening a C# file in the editor
A C# file (`.cs` file) is created for us automatically by Visual Studio when we create a new project, called `Class1.cs`. You probably noticed this C# file while creating all the other files. In order to start coding, we need to open up this file in the editor.

In the solution explorer, find the C# file you want to open (it will be under one of your projects).
![image](https://github.com/HueSamai/CementSource/assets/41068713/2fecb1f9-3b57-41e4-8da9-d12ae5e5de85)

Double click on it to open it in the editor.

Your screen should look something similar to this:
![image](https://github.com/HueSamai/CementSource/assets/41068713/e5434d1d-2a2e-4877-bd01-68362d49fa90)

## Explanation of the structure of C#
In C#, we organise code in `namespaces`. `Namespaces` contain `classes`, which we'll get to in a second. We divide classes into namespaces so that we can tell the compiler which bits of libraries or code our program uses to function. This is where the `using` keyword comes in. 

When you create a new C# file you will see at the beginning it will have one or more `using` statements. Mine has just one:

```csharp
using System;
```

`Using` statements, always come first in our C# file, above anything else.

This just tells the compiler that we want to use classes that are found in the `System` namespace. If we didn't include this at the top, we wouldn't be able to use classes from there, and if we tried to we would get an error. We refer to this as including a namespace.

We include a namespace by typing `using`, followed by the name of the namespace we want to include, in this case `System`, and then we put a semi-colon at the end to let the compiler know this is the end of a statement.

>**IMPORTANT:** ALL statements end with a `semi-colon`. I will touch on this later again.

>**_NOTE:_** You don't have to define classes in namespaces. You can leave out the namespace and then the class is global, and if people are using a DLL, which contains your class, they can write code using it, without including a namespace (putting a `using` statement at the top).

We are going to have to tell the compiler we want to include the `CementTools` namespace, so that we can have access to the classes in Cement, which will allow us to program mods.

First try and do this yourself, and then check back to see if you could figure it out on your own.

You can include the `CementTools` namespace by typing in the line after the first `using` statement the following line of code:

```csharp
using CementTools;
```
