## How do I compile AM2RLauncher from source?
Have the following dependencies installed:  
- Windows: .NET Framework 4.8 SDK
- Linux/Mac: .NET Core 5.0 SDK or later

After that:
- Windows: Open the solution with at least Visual Studio 2019 or use the `buildall.bat` file
- Linux: Navigate to inside the `AM2RLauncher` folder and execute `dotnet publish AM2RLauncher.Gtk -p:PublishSingleFile=true -p:DebugType=embedded -c release -r ubuntu.18.04-x64 --no-self-contained -o LinuxBuild`
- Mac: Use Visual Studio for Mac, which will likely crash after compilation. ALternatively navigate to inside the `AM2RLauncher` folder and execute `dotnet publish AM2RLauncher.Mac -c release`. The .app file will be found in `AM2RLauncher.Mac/bin/release/[framework]/`  
Note that Mac is currently for testing purposes only.
