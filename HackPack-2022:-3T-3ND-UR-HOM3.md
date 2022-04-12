# 3T 3ND UR HOM3

This was a medium difficulty, ```rev``` challenge, and was the second apk reverse engineering challenge.

## 3T 3ND UR HOM3 Summary

[jadx](https://github.com/skylot/jadx) turns the totallynotinvasion.apk into Java code. This decompiler has a convenient feature of _Deobsfucation_, which renames method signatures and class names from a seemingly random string into something more manageable and readable. In the class _Main Activity_, there was a ```.equals()``` method that will verify if the date to invade is correct. This will be the condition we will need to reverse engineer to obtain the flag. By finding the Base64 resource string and following  flow of execution, we can reconstruct this program in Java. Once executed, the program will print the flag.

## 3T 3ND UR HOM3 Walkthrough

In order to inspect the code given in the totallynotinvasion.apk, I used [jadx](https://github.com/skylot/jadx). This will turn the apk into Java code. To begin inspection, the _Main Activity_ class is where the program functionality is implemented.

Looking through the function ```getInput()```, I noticed that there is a string initialized to be equivalent to the string with the id: 

