Writes the specified text into the console, with the new line constant.

# Function definition mnemonic
```cpp
void ConsoleWriteLine(string filename);
```

# Arguments
`arg[0->strlen(str)]` - The filename string. See [String to float array algorithm](https://github.com/NicusorN5/3DRad-Console-Logger/wiki/ConsoleSetLogFile/StringToFloatAlgorithm)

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
SetTextParam("Hello everyone!",0);
iDLLCall(DLLHandle,"ConsoleWriteLine",0);
```