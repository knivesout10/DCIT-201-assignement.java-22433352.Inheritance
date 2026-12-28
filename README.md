# Transport Fares

## How to run

    javac *.java
    java VehicleTest

## Class hierarchy

    Vehicle
    |-- Trotro
    |-- Taxi
    |-- IntercityBus
        |-- VipBus

## Trying to override getRegistrationNumber()

I added this method to Taxi:

    @Override
    public String getRegistrationNumber() {
        return "TAXI";
    }

The compiler reported:

    Taxi.java:22: error: getRegistrationNumber() in Taxi cannot override getRegistrationNumber() in Vehicle
        public String getRegistrationNumber() {
                      ^
      overridden method is final
    1 error

### Explanation

`getRegistrationNumber()` is declared `final` in Vehicle, so no subclass may
override it. This guarantees that every vehicle reports the registration number
it was created with. Without `final`, a subclass could return a different or
false number. After seeing the error, I removed the method from Taxi.