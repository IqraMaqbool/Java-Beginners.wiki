**Q#1 What is modifier in Java?**

Modifiers are the keywords that we add to those definitions to change their meanings. The java language has a wide variety of modifuers, including the following:

**Java Access Modifier**

**Non Access Modifier**

To use a modifier we include its keyword in the definition of class, method,or variable. The modifier procedes the rest of statements,as in the following Example:

Public class className{

} private boolean flag;

static final double weaks=9.5;

protected static final int BOXWIDTH=42;

public static void main(string[] args){

}

** Access Control Modifiers:**

Java provide a number of access modifiers to set access level for classes,variables, methods and constructors.The four access level are:

* . Visible to the package,the default.No modifiers are needed.
* . Visible to the class only (private).
* . Visible to the world(public).
* . Visible to the package and all subclasses(protected).

**Non Access Modifiers:**

Java provide a number of non access modifiers to achieve many other functionality.

The static modifier to create class, methods and variables.
The final modifiers for finalizing the implementation of classes, methods and variables.
The abstract modifier for creatingabstract classes and methods.
The synchronized and volatile modifiers,which areused for threads.

**Q#2 What is Constructor in java?**

It is a special type of method that is used to intialize the object. java constructor is invoked at the time of object creation. It construct the values i.e. provides data for the object that is why it is known as constructor.

 ** Rules for creating java constructor:**

Constructer name must be same as its class name.
Constructor must have no explicit return type.

**Types of java constructor**

Default Constructor

Parameterized constructor

**Default Constructor:**

A constructor that have no parameter is known as default constructor. Example : public class Defaultconstructor{ public Defaultconstructor(){ System.out.println(" default constructor"); } public static void main(string[] aargs){ Defaultconstructor Value=new Defaultconstructor(); } }

**Parameterized Constructor:**

A constructor that have parmeter known as parameterizedconstructor. Example:

class Rectangle{

int length;

int width;

Rectangle (int len,int wid){

length=len; width=wid;

     }

} class RectangleDemo{

public static void main(string [] args)

{ Rectangle r1=new Rectangle(20,10);

System.out.println(Length of Rectangle1:"+r1.length); System.out.println("Width of Rectangle1:"+r1.width);

     }

}


                           <==================================================>