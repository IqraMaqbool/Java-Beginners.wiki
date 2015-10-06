**What is an interface in java?**

An interface is a reference type in Java, it is similar to class, it is a collection of abstract methods. A class implements an interface, thereby inheriting the abstract methods of the interface.
Writing an interface is similar to writing a class. But a class describes the attributes and behaviours of an object. And an interface contains behaviours that a class implements.
**An interface is similar to a class in the following ways:**


* An interface can contain any number of methods.

* An interface is written in a file with a .java extension, with the name of the interface matching the name of the file.

* The byte code of an interface appears in a .class file.

* Interfaces appear in packages, and their corresponding bytecode file must be in a directory structure that matches the package name.

However, an interface is different from a class in several ways, including:

* You cannot instantiate an interface.

* An interface does not contain any constructors.

* All of the methods in an interface are abstract.

* An interface cannot contain instance fields. The only fields that can appear in an interface must be declared both static and final.

* An interface is not extended by a class; it is implemented by a class

* An interface can extend multiple interfaces.

**EXAMPLE**



/* File name : student.java */

interface student {

   public void Reading();

   public void  writing();

}


**Interfaces have the following properties:**

* An interface is implicitly abstract. You do not need to use the abstract keyword while declaring an interface.

* Each method in an interface is also implicitly abstract, so the abstract keyword is not needed.

* Methods in an interface are implicitly public.

A class uses the  **implements **  keyword to implement an interface. The implements keyword appears in the class declaration following the extends portion of the declaration.


/* File name : student.java */

public class studentIUB implements Animal{


   public void learning(){

      System.out.println("Best of luck students");

   }


   public void writing(){

      System.out.println("Good writing in the class");


   public static void main(String args[]){

      studentIUB m = newstudentIUB();

      m.learning();

      m.writing();

   }

} 

Q#2 **What is abstract  in java?**


Abstract classes are classes that contain one or more abstract methods. An abstract method is a method that is declared, but contains no implementation.A class that is declared using “abstract” keyword is known as abstract class

abstract class Abstractjava{

  
   public void myMethod(){

     
   }

   abstract public void anotherMethod();

}



**Another Example**

abstract class bike{

abstract void learning();

}

class  student{



void student(){system.out.println("Good luck for study");}


public static void main(string args[]{


student obj=newstudent();


obj.learning();



}

}

                              <================================================>