# Using the New Simulation Config System

## Motivation:

This guide focuses on the use of the new system to select between different implementations of an interface at runtime.

In order to simplify the process of runtime configuration, as well as simplify incorporation of simulated(fake) code, the config system has been designed to parse the text files in the configurations directory. This allows for certain settings and features to be set and enabled at runtime and for larger portions of the code to be independant of the particular implementation of an object/driver.

In particular this is allows for easy switching between simulated code and the real implentation, replacing the commandline argument method used in previous years.

## Summary (TL;DR):

* Register the implementation with the InterfaceFactory and provide a helper function to create object.
* Add new interface to `interfaces.hpp`.
* Create the object by requesting an instance from `sys.config`.
* Use the object as normal.

## Details:

In order to use the new interface infrastructure optimally the following should be done.

* Firstly, classes to be simulated should inherit from a common interface.
* The interface must be added to the list contained within interfaces.hpp in the utils directory.
* All functions that will be called must be present in the interface and implemented in all implementations.
* Instead of checking a flag to determine which instance to create (eg. real vs fake), instead call a function from within `sys.config` that will construct and provide the requested object based on the parsed configurations text file.  
**Note**: This means that the code calling these functions does not know which implementation of the interface it is receiving.
* Any code specific to one implementation should be refactored so that it is independant of which implementation it receives. Anything specific to each implementation should be handled in the functions called.

The created object can then just be used as normal without worrying about which implementation of the interface has actually been created.

**Note**: Due to the way the system is structured, the constructor cannot take arguments. One way around this is to use an init function to initialise the created object with the necessary arguments.

## Example:
This example can be found in the hyped codebase at the moment with the implementation files and interface in src/demo and the demo executable (factory.cpp) in the run directory.

If I had two classes called `Implementation1` and `Implementation2` which both implement the same functionality in different ways, both inheriting from a class called `DemoInterface`, and I wanted to select between them at runtime I could use the interface infrastructure to achieve this.

**First**, within the .cpp file for each implementation (but outside of the class declaration) provide a helper function that calls the implementation's constructor. It must then be registered with the interface factory passing the name and helper function.

This is demonstrated in the code for Implementation1:

```c++
class Implementation1 : public DemoInterface {
  ...
};

namespace {
// this is how the config system will create the instance of Implementation1
DemoInterface* createImplementation1()
{
  return new Implementation1();
}
// register the implementation with the factory
bool reg_impl = utils::InterfaceFactory<DemoInterface>
                ::registerCreator("Implementation1", createImplementation1);
}
```

Implementation1 and DemoInterface can just be replaced with the specific implementation and interface this is being implemented for.


**Next**, the interface must be added to utils/interfaces.hpp. This file contains comments that explain how exactly to add the new interface. The part to edit looks something like this:

```c++
#define INTERFACE_LIST(V) \
  V(sensors, ImuInterface)
```

The format used is `V('namespace', 'InterfaceName')`. So after adding the demo, which is in namespace 'demo', the code would look like this:

```c++
#define INTERFACE_LIST(V) \
  V(sensors, ImuInterface) \
  V(demo, DemoInterface)
```

The the rest of the overhead is taken care of by the macros, and so now the interface can be used.

**Finally**, in order to use the interface we must obtain an instance. The config code handles this as it determines what we actually recieve, so the object would be "created" like this:

```c++
demo::DemoInterface* demo = sys.config->interfaceFactory.getDemoInterface();
```

What this function returns is determined by the config.txt file which is parsed at runtime. There is a section in the config.txt file with the heading `InterfaceFactory` this is where the implementations can be selected. The format is `InterfaceName ImplementationName`. So selecting Implementation1 for the DemoInterface would look like this:

```
> InterfaceFactory
DemoInterface Implementation1
```
Changing to Implementation2 just requires changing `Implementation1` to `Implementation2` in the above.