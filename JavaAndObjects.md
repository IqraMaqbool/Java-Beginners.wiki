_**Q#:1 What is class in java?**

==>  "A class is a group of objects that has common properties. It is a template or blueprint from which                objects are created".
   A class in java can contain: 
*     data member
*     method_
*     constructor
*      block
*      class and interface_

    Syntax to declare a class:

    class <class_name>{  
        data member;  
         method;  
}  

**_**Q#:1 What is Object in java?****


==>"An entity that has state and behavior is known as an object e.g. chair, bike, marker, pen, table, car etc. It can be physical or logical (tengible and intengible). The example of integible object is banking system".

An object has three characteristics:

state:  represents data (value) of an object.
behavior:  represents the behavior (functionality) of an object such as deposit, withdraw etc.
identity:  Object identity is typically implemented via a unique ID. The value of the ID is not visible to the external user. But,it is used internally by the JVM to identify each object uniquely.

For Example: Pen is an object. Its name is Reynolds, color is white etc. known as its state. It is used to write, so writing is its behavior.
Object is an instance of a class. Class is a template or blueprint from which objects are created. So object is the instance(result) of a class.

_****Q#:3 Different Between Object and class in java?_****


==> Different Between Object and class:
1)	Object is an instance of a class., however	
Class is a blueprint or template from which objects are created.
2)Object is a real world entity such as pen, laptop, mobile, bed, keyboard, mouse, chair etc,
however	Class is a group of similar objects.
3) Object is a physical entity
 however	Class is a logical entity.
4)	Object is created through new keyword mainly e.g.
Student s1=new Student();   
however Class is declared using class keyword e.g.
class Student{}.
5)	Object is created many times as per requirement,
	however  Class is declared once.
6)	Object allocates memory when it is created,however	
Class doesn't allocated memory when it is created.
7)	There are many ways to create object in java such as new keyword, newInstance() method, clone() method, factory method and deserialization,however	
There is only one way to define class in java using class keyword.

Example:
==>In this example, we have created a Student class that have two data members id and name. We are creating the object of the Student class by new keyword and printing the objects value.

class Student{
  
 int id;   //data member (also instance variable)
  
 String name;    //data member(also instance variable)
  
  
  public static void main(String args[]){ 
 
  Student s =new Student();     //creating an object of Student  

  System.out.println(s.id);  

  System.out.println(s.name); 
 
 }  

}

**Q#:4   What is primitive data type in java?**

==>"The Java programming language is statically-typed, which means that all variables must first be declared before they can be used" .
int gear = 1;

In java primitive type is predefined and named by reserved keywords. 
primitive types and reference types these are two types in java.primitive type direct contain value 
and reference type refer to object. 

pirmitive type are 8 in java:
 
* Data Type      Default Size
* Boolean       1 byte
* char          2 byte
* byte		1 byte
* short		2 byte
* int		4 byte
* long		8 byte
* float		4 byte
* double        8 byte


**Byte**: The byte data type is an 8-bit signed two's complement integer. It has a minimum value of -128 and a maximum value of 127 (inclusive). The byte data type can be useful for saving memory in large arrays, where the memory savings actually matters. 

**Short**: The short data type is a 16-bit signed two's complement integer. It has a minimum value of -32,768 and a maximum value of 32,767 (inclusive).

**Int**: By default, the int data type is a 32-bit signed two's complement integer, which has a minimum value of -231 and a maximum value of 231-1. In Java SE 8 and later, you can use the int data type to represent an unsigned 32-bit integer, which has a minimum value of 0 and a maximum value of 232-1. Use the Integer class to use int data type as an unsigned integer. 

**Long**: The long data type is a 64-bit two's complement integer. The signed long has a minimum value of -263 and a maximum value of 263-1. In Java SE 8 and later, you can use the long data type to represent an unsigned 64-bit long, which has a minimum value of 0 and a maximum value of 264-1. 

**Float**: The float data type is a single-precision 32-bit IEEE 754 floating point. Its range of values is beyond the scope of this discussion, but is specified in the Floating-Point Types, Formats, and Values section of the Java Language Specification. As with the recommendations for byte and short, use a float (instead of double) if you need to save memory in large arrays of floating point numbers.

**Double**:The double data type is a double-precision 64-bit IEEE 754 floating point. Its range of values is beyond the scope of this discussion, but is specified in the Floating-Point Types, Formats, and Values section of the Java Language Specification. 

**Boolean**: The boolean data type has only two possible values: true and false. Use this data type for simple flags that track true/false conditions. 

**Char**: The char data type is a single 16-bit Unicode character. It has a minimum value of '\u0000' (or 0) and a maximum value of '\uffff' (or 65,535 inclusive).


**Q#:5What is Non primitive Data type in java?**


==>Non-primitive data types are not defined by the programming language, but are instead created by the programmer. They are sometimes called "reference variables," or "object references," since they reference a memory location, which stores the data. In the Java programming language, non-primitive data types are simply called "objects" because they are created, rather than predefined. While an object may contain any type of data, the information referenced by the object may still be stored as a primitive data type.
Non primitive data types are any instantiable class as well as arrays. 
Class types, Object types and Reference types all mean exact same; an object of a class. Examples : Object of a class Car, String, Integer,etc.

The reference types are:

*     class types
*     interface types
*     array types


**Q#:6 Different between primitive and Non primitive Data type in java?**


==>1)Primitive types or basic types: byte, short, int, long, float, double, char, boolean
These are defined by the language utility and memory gets allocated for variables of these basic types at the time of their declaration itself.

However, reference types like objects, arrays,  etc are defined by programmers and are allocated memory dynamically using new operator.

2)Assignment - the primitive value is copied in primitive type where as in reference type the address is copied

3)Comparisons - the primitive values are compared in primitive type where as in reference type the addresses are compared to check if they point to same object.

4)Return - the primitive value is returned in primitive type where as in reference type the address is returned.

                          <===================================================>