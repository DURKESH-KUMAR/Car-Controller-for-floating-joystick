# Car Controller for Floating Joystick

> A reusable Unity script for driving a car with an on-screen floating joystick.

`CarController.cs` turns joystick input into motor torque and steering on four `WheelCollider`s, and keeps the wheel models in line with the physics.

## Files

- `CarController.cs` - the car controller component

## How to use

1. Import a joystick package that provides a `FloatingJoystick` class, such as **Joystick Pack** from the Unity Asset Store.
2. Copy `CarController.cs` into your project's `Assets` folder.
3. Add it to a car that has a `Rigidbody` and four `WheelCollider`s.
4. In the Inspector, assign the wheel colliders, wheel transforms and floating joystick, then set `motorForce`, `breakForce` and `maxSteerAngle`.

The joystick's vertical axis accelerates and its horizontal axis steers. Braking uses the **Space** key, so connect it to a UI button for mobile builds.

## Author

**Durkesh Kumar S** - [GitHub](https://github.com/DURKESH-KUMAR) | [LinkedIn](https://www.linkedin.com/in/durkeshkumar)
