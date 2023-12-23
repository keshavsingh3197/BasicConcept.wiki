# Factory Creational Design Pattern

![Factory](../../Asset/GOF/003-03-01-GOF-Creational-Factory.png)

```c#
// IVehicle interface declaration
public interface IVehicle
{
    void Drive();
}

// Implementations of IVehicle
public class Car : IVehicle
{
    public void Drive()
    {
        Console.WriteLine("Driving a car.");
    }
}

public class Bike : IVehicle
{
    public void Drive()
    {
        Console.WriteLine("Riding a bike.");
    }
}

// VehicleFactory class
public static class VehicleFactory
{
    public static IVehicle CreateVehicle(string vehicleType)
    {
        switch (vehicleType.ToLower())
        {
            case "car":
                return new Car();
            case "bike":
                return new Bike();
            default:
                throw new ArgumentException("Invalid vehicle type", nameof(vehicleType));
        }
    }
}

// Client code
class Program
{
    static void Main(string[] args)
    {
        IVehicle vehicle = VehicleFactory.CreateVehicle("car");
        vehicle.Drive();
        
        vehicle = VehicleFactory.CreateVehicle("bike");
        vehicle.Drive();
    }
}
```
