Sets the color of the text that is going to be given.

# Function definition mnemonic
```cpp
void ConsoleSetColor(int);
```
# Arguments
`arg[0]` - The color flag. See [ConsolePrintColouredText](https://github.com/NicusorN5/3DRad-Console-Logger/wiki/ConsolePrintColouredText)

# Using this function inside 3D Rad
```cpp
iDLLArraySet(0,4); //sets the color flag to 4
iDLLCall(DLLHandle,"ConsolePrintColouredText",0);
```