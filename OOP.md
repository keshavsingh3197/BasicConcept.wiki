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
