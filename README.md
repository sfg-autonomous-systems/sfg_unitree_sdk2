# SFG Unitree SDK 2

A CMake wrapper that automatically fetches, builds, and statically merges Eclipse CycloneDDS ([C](https://github.com/eclipse-cyclonedds/cyclonedds) and [C++](https://github.com/eclipse-cyclonedds/cyclonedds-cxx)) and the [Unitree SDK 2](https://github.com/unitreerobotics/unitree_sdk2) into a single, easy-to-integrate static library. 

## Why This Exists: Solving DDS Symbol Collisions

In robotics and ROS 2 environments, it is common to use a specific DDS vendor (such as **Fast DDS**) as your default middleware. However, the Unitree SDK 2 relies natively on **Eclipse CycloneDDS**. 

If a ROS 2 node dynamically links against Fast DDS as its middleware, and simultaneously tries to dynamically load the Unitree SDK (which in turn dynamically loads its own CycloneDDS instance), the dynamic linker will encounter a **runtime symbol collision**. One DDS vendor implementation will end up satisfying the symbols for both, resulting in runtime crashes or undefined behavior.

## License

While this repository is MIT-licensed, it is primarily a build tool that downloads and compiles third-party source code from external repositories. **If you distribute the compiled static library or any executable statically linked to it, you are responsible for complying with the licenses of the underlying dependencies.**
