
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
First of all take a look at the [test plugins](https://github.com/Appyx/AlexaHomePlugins/tree/master/test/src/com/example/your/plugin).

Writing a plugin is really easy.
* Create a Java/Kotlin project
* Copy the package [at.rgstoettner.alexahome.plugin.v2](https://github.com/Appyx/AlexaHomePlugins/tree/master/test/src/at/rgstoettner/alexahome/plugin/v2) into your source directory.
* Create a class which implements or extends from one of the interfaces.
* Implement the methods.
* Create the folder [META-INF/services](https://github.com/Appyx/AlexaHomePlugins/tree/master/test/src/META-INF/services).
* Create a file inside that folder with the name: _at.rgstoettner.alexahome.plugin.v2.V2Device_
* List each class including its package name inside this file.
* Build the jar.
* Copy the jar into the plugins folder which will be created from the executor on the first startup.

If you want to use the DeviceProvider API you nedd an additional file with the name: _at.rgstoettner.alexahome.plugin.v2.V2DeviceProvider_

The framework looks for all defined classes inside these special files and loads them.

The DeviceProvider API is just another way of loading devices with the benefit that devices can be instantiated at runtime. So you don't have to create a class for each device. You could just read a configuration file, instantiate the devices yourself and provide them to the framework.


### Build Plugins

For building a jar the structure of the project is important. Your source directory should contain the following folders:
* [META-INF/services](https://github.com/Appyx/AlexaHomePlugins/tree/master/test/src/META-INF/services)
* [at/rgstoettner/alexahome/plugin/v2](https://github.com/Appyx/AlexaHomePlugins/tree/master/test/src/at/rgstoettner/alexahome/plugin/v2)
* _com/example/your/package/structure_

With IntelliJ IDEA you can easily create a jar:
* Go to _File/Project_ Structure
* In the section Artifacts click the plus icon
* Select _Jar/From modules with dependencies_
* Select _copy to the output directory and link via manifest_
* Enter the directory where the _META-INF_ folder is located (usually this is your source directory)
* Click OK
* Now on the right side in the _Output Layout_ section there should be a jar.
* Make sure to remove the Kotlin standard libraries by selecting them and pressing the minus button.
* Click OK
* Go to _Build/Build Artifacts_ and click _Build_
* Now you can copy your plugin from the output directory to the plugins folder of the executor.

TODO: external libraries

### Organizing Plugins
You can organize your plugins in different ways.

* Create a project which contains all your classes and build a big jar.
* Create a project fore each device and build a jar for each device.
* Combine the two methods.

With this approach you can create device groups which are logically grouped together.
For example, you could create a project for devices which communicate over network and a separate project for infrared devices.

