# How to setup the AM2RLauncher and install the latest Community Updates 

## Windows
### Dependencies
For Windows, first make sure that you have .NET Framework 4.8 installed. If you're on Windows 10 or later, this is already preinstalled.  
If you don't have it installed, you can get it [here](https://dotnet.microsoft.com/download/dotnet-framework/net48).  
You also have to own a copy of `AM2R 1.1`. It *has* to be 1.1, no other version will work! Assistance with locating it will **NOT** be given, but the AM2RLauncher has a few checks to make sure it is the original one.

### Installation
1. Download the latest Windows release from the [release page](https://github.com/AM2R-Community-Developers/AM2RLauncher/releases). It's named `AM2RLauncher_X.X.X_win.zip` with `X.X.X` being the version. 
2. Extract the zip you download to some folder. This is usually done by **right clicking** the zip -> `Extract all`
3. Navigate to the folder you extracted it to and **double click** the AM2RLauncher
4. Click the green `DOWNLOAD` button and wait until it finishes downloading the patch files
5. Click the green `SELECT 1.1` button. Navigate to the folder where you have your AM2R 1.1 copy, and select the zip. If you get an error here, look at [[FAQ#im-getting-an-error-code-when-providing-am2r-11]].
6. Click the green `INSTALL` button and wait until it is finished.

You can now click the green `PLAY` button in order to launch the latest Community Updates.

## Linux
### Dependencies
First, make sure that you have .NET Core 6 or later installed. You can find installation instructions for most distros provided by Microsoft [here](https://docs.microsoft.com/dotnet/core/install/linux?WT.mc_id=dotnet-35129-website). If you can't find instructions for your distro, search your package managers repository for it.  
NOTE: Do **NOT** install .NET Core as a Snap! This will not work!  

Now make sure that the following dependencies are installed:
- `xdelta3` 
- `gtk3`
- `libappindicator3`
- `webkitgtk`
- `openssl`
- `fuse2`

As well as these dependencies to run AM2R:
- 32-bit version of `libpulse`
- 32-bit version of `openal`

### Installation
1. Download the latest Linux release from the [release page](https://github.com/AM2R-Community-Developers/AM2RLauncher/releases). It's named `AM2RLauncher_X.X.X_lin.zip` with `X.X.X` being the version. 
2. Extract the zip you download to some folder. This is usually done by **right clicking** the zip -> `Extract all`
3. Navigate to the folder you extracted it to, set `AM2RLauncher.Gtk` to be executable (right click -> properties -> permissions -> check "mark as executable") and then start it by **double click** the AM2RLauncher
4. Click the green `DOWNLOAD` button and wait until it finishes downloading the patch files
5. Click the green `SELECT 1.1` button. Navigate to the folder where you have your AM2R 1.1 copy, and select the zip. If you get an error here, look at [[FAQ#im-getting-an-error-code-when-providing-am2r-11]].
6. Click the green `INSTALL` button and wait until it is finished.

You can now click the green `PLAY` button in order to launch the latest Community Updates.