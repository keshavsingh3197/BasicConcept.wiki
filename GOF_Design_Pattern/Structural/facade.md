# Facade structural design pattern

- It involves creating a facade class that encapsulates the complexities of the subsystem and provides a simpler interface to the clients. This allows clients to interact with the subsystem without being concerned about its internal complexities, promoting loose coupling and easier maintainability.

## Example

```text
For example, When someone calls the restaurant, suppose, for ordering pizza or some other food, then the operator on behalf of the restaurant gives the voice interface which is actually the facade for their customers.

Customers place their orders just by talking to the operator and they don’t need to bother about how they will prepare the pizza, what all operations will they perform, on what temperature they will cook, etc.
```

```c#
// Subsystem Classes
public class SubsystemA
{
    public string OperationA1() => "Subsystem A, Method A1\n";
    public string OperationA2() => "Subsystem A, Method A2\n";
}

public class SubsystemB
{
    public string OperationB1() => "Subsystem B, Method B1\n";
    public string OperationB2() => "Subsystem B, Method B2\n";
}

// Facade Class
public class Facade
{
    private readonly SubsystemA _subsystemA;
    private readonly SubsystemB _subsystemB;

    public Facade(SubsystemA subsystemA, SubsystemB subsystemB)
    {
        _subsystemA = subsystemA;
        _subsystemB = subsystemB;
    }

    public string Operation()
    {
        string result = "Facade initializes subsystems:\n";
        result += _subsystemA.OperationA1();
        result += _subsystemB.OperationB1();
        result += "Facade orders subsystems to perform the action:\n";
        result += _subsystemA.OperationA2();
        result += _subsystemB.OperationB2();
        return result;
    }
}

// Client Code
public class Client
{
    public static void Main()
    {
        SubsystemA subsystemA = new SubsystemA();
        SubsystemB subsystemB = new SubsystemB();
        Facade facade = new Facade(subsystemA, subsystemB);
        
        // The client code works with complex subsystems through a simple interface provided by the Facade.
        Console.WriteLine(facade.Operation());
    }
}
```

## References

- [https://www.c-sharpcorner.com/article/facade-design-pattern-using-c-sharp/](https://www.c-sharpcorner.com/article/facade-design-pattern-using-c-sharp/)
