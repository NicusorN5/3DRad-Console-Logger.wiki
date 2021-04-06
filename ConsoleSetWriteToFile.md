Toggles the writing to file feature. (Untested)

# Function definition mnemonic
```c
void ConsoleSetWriteToFile(bool);
```
# Arguments
`arg[0]` = `bool` : Toggle value. 0 = false, 1 = true.

# Using this function inside 3D Rad
```c
iDLLArraySet(0,1);
iDLLCall(DLLHandle,"ConsoleSetWriteToFile",0);
```
# Notes
Might cause low framerates, because the file buffer is flushed at each writing. I recommend using the console and then clicking the console to freeze 3D Rad's drawing/updating loop, so the values can be easily seen.