Resets the current color.

# Function definition mnemonic
```cpp
void ConsoleResetColor();
```
# Arguments
No arguments.

# Using this function inside 3D Rad
```cpp
iDLLCall(DLLHandle,"ConsoleResetColor",0);
```
# Notes
This won't set the default color set from the Windows Registry (`regedit`), but the default color code from a fresh Windows installation, this being `7`.