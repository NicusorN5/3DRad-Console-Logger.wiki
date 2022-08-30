# Why?

Because of a very specific limitation of 3D Rad, we'll have to do some conversions there and there...

I will explain each line of this script to fully understand it.

# How does it work?

This, below is just the function declaration. Nothing interesting.
```cpp
int SetTextParam(string text,int offset)
{
```

A for loop that clears old data.
```cpp
   for(int k = offset; k < 200;k++) iDLLArraySet(k,0);
```
Gets the string lenght, using a vanilla 3D Rad function.
```cpp
   int lim = iStringLen(text); //gets string length
```
This is the algorithm itself. Each element of the array is going to be the ASCII value of each character in the string.
```cpp
   int i;
   for(i = offset ; i < lim+offset ; i++)
   {
```
This line sets the array value to the character, with the offset taken in consideration.
```cpp
      iDLLArraySet(i,text[i-offset]);
   }
```
Null terminate the string.
```cpp
   iDLLArraySet(i+1,0);
```
We finished our job. We return the length in case it might be used elsewhere, like an extra string parameter.
```cpp
   return lim;
}
```

Finally, we call the function.

First example. The function is `void StringFunctionExample(string s);`
```cpp
SetTextParam("Hello DLL!",0);
iDLLCall(DLLHandle,"StringFunctionExample",0);
```

Second example. The function is `void StringFunctionSecondExample(int a,int b, string s);`

```cpp
iDLLArraySet(0,2);
iDllArraySet(1,4);
SetTextParam("Pineapple",2);
iDLLCall(DLLHandle,"StringFunctionSecondExample",0);
```

Third example. The function is `void StringStringFunc(string a,string b);`
```cpp
int l1 = SetTextParam("Pineapple",0);
SetTextParam("Apple",l1);
iDLLCall(DLLHandle,"StringStringFunc",0);
```