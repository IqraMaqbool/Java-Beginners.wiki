**Q#1: What is string in java?**

Strings, which are widely used in Java programming, are a sequence of characters. In the Java programming language, strings are objects.

The Java platform provides the String class to create and manipulate strings.


public class StringDemo{

   public static void main(String args[]){

      char[] helloArray = { 'h', 'e', 'l', 'l', 'o', '.'};

      String helloString = new String(helloArray); 
 
      System.out.println( helloString );

   }

}


**Method in string :**


**String toUpperCase()**

Converts all of the characters in this String to upper case using the rules of the default locale.

string toLowerCase()

Converts all of the characters in this String to lower case using the rules of the default locale.

## startsWith()

This method checks if this string starts with given prefix. It returns true if this string starts with given prefix else returns false.

endsWith():

This method checks if this string ends with given suffix. It returns true if this string ends with given suffix else returns false.

equals():

This method compares the two given string. If any character is not matched, it returns false. If all characters are matched, it returns true.

**charAt():**

This method returns a char value at the given index number. The index number starts from 0.

**compareTo():**

This method compares the given string with current string. If first string is greater than second string, it returns positive number.If first string is less than second string, it returns negative number and if first string is equal to second string, it returns 0.

**concat():**

This method combines the two string .

**replace():**

This method returns a string replacing all the old character to new character.

**length():**

This method determine the length of the string. It returns count of total number of characters.

**String trim()**

Returns a copy of the string, with leading and trailing whitespace omitted.

Q#2 Difference between Mutable and immuatable in java?

**Mutable Objects: ** 

When you have a reference to an instance of an object, the contents of that instance can be altered.
Mutable classes like StringBuffer or your own custom class where it doesn't have above all qualities. when your object state is changed your hashcode is changed. This means any thread can change your object state and thus resulting in inconsistency.


**Immutable Objects:** 

unchanging over time or unable to be changed.
 When you have a reference to an instance of an object, the contents of that instance cannot be altered.
String, Integer or any other wrapper classes are immutable - meaning the object state is not changed and hashcode remains same. You can also create your own immutable class.


                                  <===============================>