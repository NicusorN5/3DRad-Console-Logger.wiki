Write some text to the console.

# Function definition mnemonic
```c
void ConsoleWrite(string);
```
# Arguments
`arg[0->strlen(str)]` - The filename string. See [String to float array algorithm](https://github.com/NicusorN5/3DRad-Console-Logger/wiki/String-to-float-array-algorithm)

# Using this function inside 3D Rad
```cpp
///You will need a function like this to convert the string to a float array, because of how `iDLLCall` works.
int SetTextParam(string text,int offset)
{
   for(int k = offset; k < 200;k++) iDLLArraySet(k,0);

   int lim = iStringLen(text); //gets string length
   int i;
   for(i = offset ; i < lim+offset ; i++)
   {
      iDLLArraySet(i,text[i-offset]);
   }
   iDLLArraySet(i+1,0);
   return lim;
}

//finally calling the function (inside Main() for example)
SetTextParam("Hello World!",0);
iDLLCall(DLLHandle,"ConsoleWrite",0);
```
# Notes

This function doesn't add a new line. Either use the ASCII constants in the strings or use  [ConsoleWriteLine](https://github.com/NicusorN5/3DRad-Console-Logger/wiki/ConsoleWriteLine)