Unloads the console. The opposite of [InitializeConsole](https://github.com/NicusorN5/3DRad-Console-Logger/wiki/InitializeConsole)

# Function definition mnemonic
```cpp
void ConsoleUnload();
```
# Arguments
No arguments.

# Using this function inside 3D Rad
```cpp
iDLLCall(DLLHandle,"ConsoleUnload",0);
```
# Notes
Not calling this when deinitializing the script, will make the console remain stuck. Closing the remaining console will close 3D Rad.