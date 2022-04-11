# 3T 3ND UR HOM3

This was a medium difficulty, ```rev``` challenge, and was the second apk reverse engineering challenge.

## 3T 3ND UR HOM3 Summary

To turn the totallynotinvasion.apk into Java code, I used the tool [jadx](https://github.com/skylot/jadx). This decompiler has a convenient feature of _Deobsfucation_, which renames method signatures and class names from a seemingly random string into something more manageable and readable. In the class _Main Activity_, there was a ```.equals()``` method that will verify if the date to invade is correct. This will be the method we will need to reverse engineer to obtain the flag. 