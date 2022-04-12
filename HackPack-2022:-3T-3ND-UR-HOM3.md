# 3T 3ND UR HOM3

This was a medium difficulty, ```rev``` challenge, and was the second apk reverse engineering challenge.

## 3T 3ND UR HOM3 Summary

[jadx](https://github.com/skylot/jadx) turns the totallynotinvasion.apk into Java code. This decompiler has a convenient feature of _Deobsfucation_, which renames method signatures and class names from a seemingly random string into something more manageable and readable. In the class _Main Activity_, there was a ```.equals()``` method that will verify if the date to invade is correct. This will be the condition we will need to reverse engineer to obtain the flag. By finding the Base64 resource string and following  flow of execution, we can reconstruct this program in Java. Once executed, the program will print the flag.

## 3T 3ND UR HOM3 Walkthrough

In order to inspect the code given in the totallynotinvasion.apk, I used [jadx](https://github.com/skylot/jadx). This will turn the apk into Java code. To begin inspection, look for the _AndroidManifest.xml_ file in the _Resources_ folder, this file lists the class that the program starts in. 

**Note:** In the toolbar of jadx-gui, there is a tool called _Deobfuscation_ (Default keyboard shortcut is Ctrl+Alt+D). This built-in feature made solving this challenge much easier by renaming classes and method signatures to single characters. The refactoring made traversing and understanding control flow simpler.

![](https://github.com/tcmullin/CTFWriteups/blob/main/images/3NDURHOM3_Start.JPG)

In the ```<action>``` tag, the class _Main Activity_ is where the program functionality is implemented. Looking through the _Main Activity_ class, I noticed the ```getInput()``` method uses the following call to validate a date:

```this.a.getText().toString().equals(new qg().c(pg.b().replaceAll("[^\\d]", "").substring(0,15), string))```

This program can be rewritten in java following control flow, but before this we must find the value of the variable named string. The string variable is initialized to 
```getResources().getString(R.string.j_res_0x7f0e001e)```.

This will get the string from the _strings.xml_ file with the name j_res_0x7f0e001e. Navigating to the Resources/resources.arsc/res/values we find the strings.xml file with the string "yhkO4KngYmdADJ/VWZDQoQ==" for the string retrieved by the above call.

Then, following the evaluation order, the below code can be constructed from the calls. Notice that the pg.b() is inlined into main. Main prints the value qg.c(...) would return to the ```.equals()``` call.

In the method call to pg.b(), another string is stored in R at R.mipmap.nggyu, but finding the string referenced is simple. Double clicking "nggyu" in the window will take you directly to this value.

Something to look for when transcribing code is differences in libraries used. For example, I did not have an Android SDK downloaded, so I used strictly java libraries to write this program. An inherit difference I noticed when doing this was that the android.util.Base64 was used as opposed to java.util.Base64. These functions do not take the same number of parameters. After looking through stack overflow posts, these functions _can_ decode differently, but using the .getBytes(StandardCharsets.UTF_8) can aid in reducing the chance of decoding differences. 

```
import java.math.BigInteger;
import java.nio.charset.StandardCharsets;
import java.security.MessageDigest;
import java.security.NoSuchAlgorithmException;
import java.util.Arrays;
import java.util.Base64;
import java.util.Locale;

import javax.crypto.Cipher;
import javax.crypto.spec.SecretKeySpec;

public class totallynotinvasion {

    public static void main ( final String[] args ) {
        //This is the method call to pg.b()
        //This is the value referenced by R.mipmap.nggyu
        final int l = 0x7f0d0003;
        final String valueOf = String.valueOf( l );
        MessageDigest messageDigest;
        try {
            messageDigest = MessageDigest.getInstance( "MD5" );
        }
        catch ( final NoSuchAlgorithmException e ) {
            e.printStackTrace();
            messageDigest = null;
        }
        messageDigest.update( valueOf.getBytes(), 0, valueOf.length() );
        String biginteger = new BigInteger( 1, messageDigest.digest() ).toString( 16 );
        System.out.println( biginteger.length() );
        while ( biginteger.length() < 32 ) {
            biginteger = "0" + biginteger;
        }
        System.out.println( c( biginteger.replaceAll( "[^\\d]", "" ).substring( 0, 15 ), "yhkO4KngYmdADJ/VWZDQoQ==" ) );
    }

    //This is qg.c()
    public static String c ( final String str1, final String str2 ) {
        try {

            return new String( a( str1.getBytes( "UTF-8" ),
                    Base64.getDecoder().decode( str2.getBytes( StandardCharsets.UTF_8 ) ) ) );
        }
        catch ( final Exception e ) {
            e.printStackTrace();
            return str2;
        }
    }
    
    //This is qg.a()
    private static byte[] a ( final byte[] bArr, final byte[] bArr2 ) {
        try {
            final String str = new String( bArr );
            System.out.println( bArr2.length );
            System.out.println( b( str.toLowerCase( Locale.ROOT ), str ) );
            final SecretKeySpec secretKeySpec = new SecretKeySpec( Arrays.copyOf( bArr, 16 ), "AES" );
            final Cipher instance = Cipher.getInstance( "AES/ECB/PKCS5Padding" );
            instance.init( 2, secretKeySpec );
            return instance.doFinal( bArr2 );
        }
        catch ( final Exception e ) {
            e.printStackTrace();
            return new byte[] { 1, 2 };
        }
    }

    //This is qg.b()
    private static String b ( final String str, final String str2 ) {
        try {
            return Base64.getEncoder()
                    .encodeToString( d( str.getBytes( StandardCharsets.UTF_8 ), str2.getBytes( "UTF-8" ) ) );
        }
        catch ( final Exception e ) {
            e.printStackTrace();
            return "Emotional Damage";
        }

    }

    //This is qg.d()
    private static byte[] d ( final byte[] bArr, final byte[] bArr2 ) {
        try {
            final SecretKeySpec secretKeySpec = new SecretKeySpec( bArr, "AES" );
            Arrays.copyOf( bArr, 16 );
            final Cipher instance = Cipher.getInstance( "AES/ECB/PKCS5Padding" );
            instance.init( 1, secretKeySpec );
            return instance.doFinal( bArr2 );
        }
        catch ( final Exception unused ) {
            return new byte[] { 6, 9 };
        }
    }
}
```
Running the above code will print the flag. 
