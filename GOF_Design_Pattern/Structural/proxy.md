# Proxy Structural design pattern

- The Proxy Design Pattern is a structural pattern that provides an object that acts as a substitute or placeholder for another object. A proxy controls access to the original object, allowing it to perform tasks before or after the request gets through to the original object.

There are several types of proxies, including:

1. `Virtual Proxy`: Delays the creation and initialization of expensive objects until needed.
2. `Remote Proxy`: Provides a local representative for an object that resides in a different address space (e.g., a network server).
3. `Protective Proxy`: Controls access to sensitive objects by performing authentication or authorization checks before forwarding requests.
4. `Smart Proxy`: Adds additional behaviors (like reference counting, loading or caching) when an object is accessed.

```c#
// The Subject interface declares common operations for both RealSubject and the Proxy.
public interface ISubject
{
    void Request();
}

// The RealSubject contains some core business logic.
public class RealSubject : ISubject
{
    public void Request()
    {
        Console.WriteLine("RealSubject: Handling Request.");
    }
}

// The Proxy has an interface identical to RealSubject and keeps a reference to an object of the RealSubject class.
public class Proxy : ISubject
{
    private RealSubject _realSubject;

    public Proxy(RealSubject realSubject)
    {
        _realSubject = realSubject;
    }

    // The most common applications of the Proxy pattern are lazy loading, caching, controlling the access, logging, etc.
    // Here, for example, we are adding a protection layer before the actual request is passed to the RealSubject.
    public void Request()
    {
        if (CheckAccess())
        {
            _realSubject.Request();
            LogAccess();
        }
    }

    public bool CheckAccess()
    {
        // Some real-world checks should go here.
        Console.WriteLine("Proxy: Checking access prior to firing a real request.");
        return true;
    }

    public void LogAccess()
    {
        Console.WriteLine("Proxy: Logging the time of request.");
    }
}

// The Client code is supposed to work with all objects (both subjects and proxies) via the Subject interface
// in order to support both real subjects and proxies. In real life, however, clients mostly work with their real subjects directly.
// In this case, to implement the pattern more strictly, you'd need to extend your proxy from some base class
// sharing the interface with the real subject.
public class Client
{
    public void ClientCode(ISubject subject)
    {
        // ...

        subject.Request();

        // ...
    }
}

// Example usage
public class Program
{
    public static void Main(string[] args)
    {
        Client client = new Client();

        Console.WriteLine("Client: Executing the client code with a real subject:");
        RealSubject realSubject = new RealSubject();
        client.ClientCode(realSubject);

        Console.WriteLine();

        Console.WriteLine("Client: Executing the same client code with a proxy:");
        Proxy proxy = new Proxy(realSubject);
        client.ClientCode(proxy);
    }
}
```

## 1. Virtual Proxy

- Imagine you have a heavy object that consumes a lot of memory or takes a lot of time to load. Instead of loading it upfront, you use a virtual proxy that will load the object on demand, when it's actually needed.

- Example: A high-resolution image viewer where images are only loaded when a user decides to view them.

```c#
public interface IImage
{
    void Display();
}

// RealSubject
public class HighResolutionImage : IImage
{
    public HighResolutionImage(string imagePath)
    {
        // Assume this is a costly operation that loads a high-resolution image from disk.
        LoadImageFromDisk(imagePath);
    }

    private void LoadImageFromDisk(string path)
    {
        // Loads image from disk - Heavy and slow operation.
        Console.WriteLine($"Loading image from {path}");
    }

    public void Display()
    {
        Console.WriteLine("Displaying high-resolution image.");
    }
}

// Virtual Proxy
public class ImageProxy : IImage
{
    private IImage _highResolutionImage;
    private string _imagePath;

    public ImageProxy(string imagePath)
    {
        _imagePath = imagePath;
    }

    public void Display()
    {
        if (_highResolutionImage == null)
        {
            // Image will only be loaded when display is called the first time.
            _highResolutionImage = new HighResolutionImage(_imagePath);
        }
        _highResolutionImage.Display();
    }
}
```

## 2. Remote Proxy

- This type of proxy acts as a local representative for an object that lives in a different address space. Think of it as a local ambassador for an object that exists on a remote server.

- Example: A database connection pool where the proxy provides a local handle to the database connection object that might be on another server.

```c#
// This is a simplified representation. In a real-world scenario,
// communication with the remote service would involve networking logic.

public interface IDatabase
{
    void Query(string request);
}

// RealSubject
public class RemoteDatabase : IDatabase
{
    public void Query(string request)
    {
        Console.WriteLine($"Executing query on remote database: {request}");
    }
}

// Remote Proxy
public class DatabaseProxy : IDatabase
{
    private IDatabase _remoteDatabase;

    public DatabaseProxy(IDatabase remoteDatabase)
    {
        _remoteDatabase = remoteDatabase;
    }

    public void Query(string request)
    {
        Console.WriteLine("Proxy translates the request to a network call...");
        _remoteDatabase.Query(request);
    }
}
```

## 3. Protective Proxy

- This proxy controls access to a sensitive object by checking the rights of the entities trying to access it.
- Example: An application with a user management system where only users with sufficient permissions can access certain features.

```c#
public interface IProtectedResource
{
    void AccessResource();
}

// RealSubject
public class ProtectedResource : IProtectedResource
{
    public void AccessResource()
    {
        Console.WriteLine("Accessing protected resource.");
    }
}

// Protective Proxy
public class ProtectionProxy : IProtectedResource
{
    private IProtectedResource _protectedResource;
    private string _userRole;

    public ProtectionProxy(IProtectedResource protectedResource, string userRole)
    {
        _protectedResource = protectedResource;
        _userRole = userRole;
    }

    public void AccessResource()
    {
        if (_userRole == "Admin")
        {
            _protectedResource.AccessResource();
        }
        else
        {
            Console.WriteLine("Access denied. User does not have sufficient permissions.");
        }
    }
}
```

## 4. Smart Proxy

- This proxy adds additional behaviors or responsibilities to an object when it is accessed. It can handle reference counting, logging, or caching, among other things.
- Example: A logging proxy that keeps track of the number of operations performed on an object.

```c#
public interface IService
{
    void PerformOperation();
}

// RealSubject
public class Service : IService
{
    public void PerformOperation()
    {
        Console.WriteLine("Service is performing an operation.");
    }
}

// Smart Proxy
public class LoggingProxy : IService
{
    private IService _service;
    private int _operationCount;

    public LoggingProxy(IService service)
    {
        _service = service;
    }

    public void PerformOperation()
    {
        _operationCount++;
        Console.WriteLine($"Operation count: {_operationCount}");
        _service.PerformOperation();
    }
}
```

- These examples illustrate how a proxy can act as an intermediary, providing different functionalities depending on the type of proxy. Each type can be tailored to specific scenarios, adding a layer of abstraction that can simplify, control, or enhance the interaction with the underlying object.
