# Class and Object
## Class
- A class is a user-defined data type. 
- It consists of data members and member functions, which can be accessed and used by creating an instance of that class. 
- It represents the set of properties or methods that are common to all objects of one type. 
- A class is like a blueprint for an object.
```
For Example: Consider the Class of Cars. There may be many cars with different names and brands but all of them will share some common properties like all of them will have 4 wheels, Speed Limit, Mileage range, etc. So here, Car is the class, and wheels, speed limits, mileage are their properties.
```

## Object
- It is a basic unit of Object-Oriented Programming and represents the real-life entities. 
- An Object is an instance of a Class. 
- When a class is defined, no memory is allocated but when it is instantiated (i.e. an object is created) memory is allocated. 
- An object has an identity, state, and behavior. 
- Each object contains data and code to manipulate the data.
- Objects can interact without having to know details of each other’s data or code, it is sufficient to know the type of message accepted and type of response returned by the objects. 
```
For example “Dog” is a real-life Object, which has some characteristics like color, Breed, Bark, Sleep, and Eats.
```
![]()

## Difference b/w class and object
| Class | Object |
| ----- | ------ |
| A class is a blueprint or template for creating objects | An object is an instance of a class |
| A class defines the structure, properties, and behavior (methods) that an object can have | An object is a specific instance of a class with its own set of values for the properties defined in the class. | 
| When a class is created, no memory is allocated | Objects are allocated memory space whenever they are created.|
| The class has to be declared first and only once. | An object is created many times as per requirement. |
| A class is a logical entity. | An object is a physical entity. |
| It is declared with the class keyword | It is created with a class name in C++ and with the new keywords in Java. |
| Class does not contain any values which can be associated with the field. | Each object has its own values, which are associated with it. |
| A class is used to bind data as well as methods together as a single unit. | Objects are like a variable of the class. |

### References
- [https://www.geeksforgeeks.org/difference-between-class-and-object/](https://www.geeksforgeeks.org/difference-between-class-and-object/)
---
# Interface and Abstraction 

Interface | Abstraction 
------ | ----- 
| **Interface** keyword is used.  | **abstract** keyword is used to define an abstract class. |
| Interface is not a class | Abstract is a class. |
| Interface is implemented | Abstract classes are inherited. |
| A class can inherit from more than one interface. ex. ```public class AV : IAV1, IAV2, IAV3{} ``` | A class can extend only one abstract class. |
| Allow multiple inheritance.| Abstract classes do not allow multiple inheritances |
| In interfaces, the body is definitely not found. The body is created in the inherited subclass. | Methods in abstract classes can have bodies or are marked abstract and override in the inheriting class. |
| Does not contain the constructor and static members. | Can contain the constructor and static members. |
| All elements in Interface must be implemented in the subclass. | In abstract classes, only abstract elements must be overridden in subclasses. Unsigned members do not have to be in subclasses. In this way, code clutter is avoided by keeping only the common features in the subclasses. |
| An interface can not have an access modifier, by default all are public. and we define these in implemented class. | All access modifier is accepted.  |
---

# Polymorphism
 
- Polymorphism means "one name many forms"
- In other words, one object has many forms or has one name with multiple functionalities.

### Types of Polymorphism

_There are two types of polymorphism in C#:_
- Static / Compile Time Polymorphism / Early binding
    - Overloading is the concept in which method names are the same with different parameters. 
    - The method/function has the same name but different signatures in overloading.
```c#
public class TestData
{
    public int Add(int a, int b, int c)
    {
        return a + b + c;
    }
    public int Add(int a, int b)
    {
        return a + b;
    }
}
```
- Dynamic / Runtime Polymorphism / late binding
    - When overriding a method, you change the behavior of the method for the derived class.


![](https://camo.githubusercontent.com/40913eb9b10c9753e24d704451994e1b0887620b59c525eabc7c90639a84c867/68747470733a2f2f66346e33783663352e737461636b7061746863646e2e636f6d2f55706c6f616446696c652f6666326630382f756e6465727374616e64696e672d706f6c796d6f72706869736d2d696e2d432d53686172702f496d616765732f706c6f796d6f72706869736d2e6a7067)


### Other points about polymorphism:

    Method Overriding differs from shadowing.
    Using the "new" keyword, we can hide the base class member."
    We can prevent a derived class from overriding virtual members.
    We can access a base class virtual member from the derived class

***In C#, by default, all the members of a class are sealed and cannot be redefined in the derived class. Use the virtual keyword with a member of the base class to make it overridable, and use the override keyword in the derived class to indicate that this member of the base class is being redefined in the derived class***

### Rules for Overriding:

    A method, property, indexer, or event can be overridden in the derived class.
    Static methods cannot be overridden.
    Must use virtual keyword in the base class methods to indicate that the methods can be overridden.
    Must use the override keyword in the derived class to override the base class method.


References:
- [https://www.c-sharpcorner.com/UploadFile/ff2f08/understanding-polymorphism-in-C-Sharp/](https://www.c-sharpcorner.com/UploadFile/ff2f08/understanding-polymorphism-in-C-Sharp/)
- [https://www.tutorialsteacher.com/csharp/method-overriding](https://www.tutorialsteacher.com/csharp/method-overriding)
---
