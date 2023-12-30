Before reading this page you are going to want to first read the wiki page on [setting up a mod project](https://github.com/HueSamai/CementSource/wiki/Setting-up-a-work-environment-for-creating-Cement-mods).

If you've already read that, then you're good to go and to begin programming!

***

<b>
Note: nothing explained in the wiki page on setting up a modding environment will be explained in full detail on this page. So if you have forgotten how to do something, go back to that wiki page.
</b>

***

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
Okay so before we get to coding, let me explain quickly how code is structured in C#. 

***

<b>
Note: This section is going to contain a lot of information. It's okay if you don't fully get all of it. This is just to help you make a little more sense of what's going on. Don't feel like you have to memorise any of this.

Also, a lot of the terminology used is NOT accurate or correct, but is just used to make understanding the code a lot easier.
</b>

***

At the beginning of our C# file we tell the compiler which namespaces (sections of libraries of code) our code needs. That's why the first line of this automatically generated C# file is:
```csharp
using System;
```

Namespaces (sections of code) are stored in `.DLL` files.

Libraries provide the foundation of our project, so that we can develop projects more easily. Instead of also building the foundation, we can just focus on building the house, the part that actually matters.

It's telling the compiler we are going to use the `System` namespace in our code.

Next you will see a block like this:
```csharp
namespace WhateverYouCalledYourProject
{
   ...
}
```

This is telling C# we want to define our own namespace. Namespaces are just a way of grouping `classes` (we'll get to them in a second) and dividing them into sections. You don't have to pay too much attention to it. The `keyword` (a word that has a special meaning in a programming context) `namespace`, tells C# we want to define a new namespace and the word after it, is the name of our new namespace. Names in C# can't have any spaces.

Something important you see here is that code is sectioned by curly brackets `{}`. This is something important to know. Whenever you see a pair of curly brackets it means it's a section of code. In this case, this section of code shows which classes should belong to the namespace with the name of `WhateverYouCalledYourProject`. The open curly brace `{` shows it's the start of a new section and the closed curly brace `}`, shows us it's the end of a section. Where there is a start, there must be an end.

Inside of our namespace, we can define `classes`. `Classes` are difficult to explain right away, but they are blueprints for how an `object` should be made. An `object` is just a container which can hold data, and provides `methods` (lists of instructions) to manipulate that data. A class definition, tells C# what data an object creating from that class holds, and defines methods of manipulating the data of that object.

For example, we can define a Counter class that holds a number, which we can refer to as `a` for instance. Then, in our class definition, we can define a `method`, called `Count` which adds 1 to `a`.
