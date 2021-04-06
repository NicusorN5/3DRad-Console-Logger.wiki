Initializes the console, so writing values is possible.

# Function definition mnemonic
```cpp
void InitializeConsole();
```
# Arguments
No arguments needed.

# Using this function inside 3D Rad
```cpp
iDLLCall(DLLHandle,"InitializeConsole",0);
```

# Notes
1.)To deinitialize the console, see [ConsoleUnload](https://github.com/NicusorN5/3DRad-Console-Logger/wiki/ConsoleUnload). 

2.) Not using ConsoleUnload will result in the console still being open while editing the project.

3.) Closing the console, will close 3D Rad (or the game project if that's the case).