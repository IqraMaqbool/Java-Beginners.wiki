**4 major principles of Object-Oriented Programming**

**Encapsulation**

**Abstraction**

**Inheritance**

**Polymorphism**

==> **Polymorphism**

Polymorphism means one name, many forms.  Polymorphism manifests itself by having multiple methods all with the same name, but slighty different functionality

There are 2 basic types of polymorphism. 

 * Overridding, also called run-time polymorphism.
 * overloading, which is referred to as compile-time polymorphism.

This difference is, for method overloading, the compiler determines which method will be executed, and this decision is made when the code gets compiled. Which method will be used for method overriding is determined at
runtime based on the dynamic type of an object.

==> **Inheritance**

In object-oriented programming, Inheritance means the inheritance of another object's interface, and possibly its implementation as well. Inheritance is accomplished by stating that a new class is a subclass of an existing class. The class that is inherited from is called the superclass. The subclass always inherits the superclass's complete interface. It can extend the interface but it cannot delete any operations from the interface. The subclass also inherits the superclass's implementation, or in other words, the functions that implement the superclass's operations.

**Benefits of Inheritance**

A programmer can tailor a derived class as needed by adding new variables or methods, or by modifying the   inherited ones.
Software reuse is a fundamental benefit of inheritance.

 **Abstraction**

Abstraction is the process of hiding the details and exposing only the essential features of a  particular concept or object without including the background details or explanation. Classes use the concept of abstraction and are defined as a list of abstract attributes such as size, wait, and cost, and function operate on these attributes. 
Eg:-When we change the gear of a car, we know the gears will be changed without knowing how they are functioning internally. Abstraction focuses on the outside view of an object (i.e. the interface). The attributes are sometimes called data members because they hold information. The functions that operate on these data are sometimes called methods or member function.  
Computer scientists use abstraction to understand and solve problems and communicate their solutions with the computer in some particular computer language. This allows you to reduce a complex operation into generalization that retains the base characteristics of the operation.
For example, an abstract interface can be a well-known definition that supports data access operations using simple methods such as Get and Update. Another form of abstraction could be metadata used to provide a mapping between two formats that hold structured data. 
Abstraction is something we do every day e.g Looking at an object, we see those things about it that have meaning to us.
 We abstract the properties of the object, and keep only what we need E.g. students get "name" but not "color of eyes"


**BENEFITS OF ABSTRACTION**

Computer scientists use abstraction to understand and solve problems and communicate their solutions with the computer in some particular computer language.

This allows you to reduce a complex operation into a generalization that retains the base characteristics of the operation. For example, an abstract interface can be a well-known definition that supports data access operations using simple methods such as Get and Update.


   ** Encapsulation **

The whole idea behind encapsulation is to hide the implementation details from users. If a data member is private it means it can only be accessed within the same class. No outside class can access private data member (variable) of other class. However if we setup public getter and setter methods to update (for e.g. void setSSN(int ssn))and read (for e.g.  int getSSN()) the private data fields then the outside class can access those private data fields via public methods. This way data can only be accessed by public methods thus making the private fields and their implementation hidden for outside classes. That’s why encapsulation is known as data hiding.


                                   <==================================>
