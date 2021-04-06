Write some text with the specified console flag to the console.

# Function definition mnemonic
```c
void ConsolePrintColouredText(int,string);
```
# Arguments
`arg[0]` - Colour code. See the notes.

`arg[1->strlen(str)]` - The filename string. See [String to float array algorithm](https://github.com/NicusorN5/3DRad-Console-Logger/wiki/String-to-float-array-algorithm)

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
iDLLArraySet(1,4); // color = 4
SetTextParam("Hello World!",1); // str = "hello world..."
iDLLCall(DLLHandle,"ConsolePrintColouredText",0);
```
# Notes

1.) To insert a color as an argument, you'll have to convert from hexadecimal to base 10 the color code.

2.) A list of colors is [here](https://www.geeksforgeeks.org/color-cmd-command/).