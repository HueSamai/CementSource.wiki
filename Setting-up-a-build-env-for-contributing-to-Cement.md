This page covers how to install the Cement source code for both Visual Studio Code, and Visual Studio, and getting it to build, so that you can test the changes you've made, and push and pull changes to and from GitHub.

## Things you'll need to download
[Install the .NET Development Framework](https://dotnet.microsoft.com/en-us/download)<br/>
[Install Git](https://git-scm.com/downloads)

## Visual Studio Code - [Download](https://code.visualstudio.com/download)

Start by clicking the download link above to install Visual Studio Code. 

Then create a directory anywhere on your PC to house the Cement source code.

If you are on Windows, open the folder and right click and select 'Open in terminal'.
Now we need to clone the git repo into the folder with the following command:
```console
git clone https://github.com/HueSamai/CementSource.git .
```

Then when it is done, to open it in VS code, we run the following command:
```console
code .
```

In VS Code, you will need to go to the extensions tab, by either clicking on the icon on the left, with 4 blocks on it, with one separated, or by clicking on the 'View' menu at the top and selecting 'Extensions', and then searching for and installing the 'C#' extension, so that your code gets highlighted and so that you have autocompletion and code navigation.

To build Cement, go to the 'Terminal' menu, and select 'New Terminal'.

In the newly created terminal, you can build Cement with:
```console
dotnet build
```

Goodluck, on your Cement journey!

## Visual Studio