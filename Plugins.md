
### Languages and Libraries
You can use Java or Kotlin to write a plugin.
AlexaHome is written in Kotlin so you don't need to add the Kotlin standard libraries.
The classes will be loaded and the framework already knows the functions of the Kotlin stdlib.
Other libraries than the standard java and kotlin libraries need to be included in the jar (see build section).
Google's Gson library for parsing JSON is also included by default.

You still need the standard libraries in your source because without it, the compiler would not know what to do.
Just make sure that they are not included in the artifact you build.

### Plugin Lifecycle
Each plugin has a simple lifecycle. The plugin is just a jar-container filled with some classes.
Multiple plugins(jar-containers) are supported simultaniously (see organizing plugins section).

Each class which implements a framewok-interface and resides inside a jar-container will be loaded several times.
Note that the device inside the plugin can be created and destroyed anytime. 

All classes that implement a framework-interface will be loaded on the following events:

* Startup of executor
* Device discovery with Alexa app
* Device discovery with your voice

If a class is already loaded then it will be destroyed and reloaded.
Each load/reload phase triggers the constructor of the class.

### Coding Plugins
First of all take a look at the [current plugins](https://github.com/Appyx/AlexaHomePlugins).

Writing a plugin is really easy.
* Clone the AlexaHomePlugins directory
* Create a class which implements or extends from one of the interfaces.
* Implement the methods.
* List each class including its package name inside the _src/main/resources/META-INF/services/_ file that represents the supertype of your class.
* Build the jar with `gradle fatJar`.
* Copy the jar from _build/libs_ into the plugins folder which will be created from the executor on the first startup.

The framework looks for all defined classes inside these special files and loads them.

The DeviceProvider API is just another way of loading devices with the benefit that devices can be instantiated at runtime. So you don't have to create a class for each device. You could just read a configuration file, instantiate the devices yourself and provide them to the framework.

Note that besides the standard `compile` comfiguration of gradle there exists now a `provided` configuration as well. This means that the executor provides the libraries for you. The provided libraries are excluded in the build process.

### Organizing Plugins
You can organize your plugins in different ways.

* Create a project which contains all your classes and build a big jar.
* Create a project fore each device and build a jar for each device.
* Combine the two methods.

With this approach you can create device groups which are logically grouped together.
For example, you could create a project for devices which communicate over network and a separate project for infrared devices.

