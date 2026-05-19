# HPPS gradle framework

## Structural background

The gradle HPPS project is not a standard gradle project, as it contains builds for different native platforms and java. Further it has (currently) multiple separate apps, which share parts of the source code and/or are independent of each other. All constraints are listed in the following chapters:

### Applications

 - [client](../app/client/) - The main application of this repository
 - [configurator](../app/configurator/) - An application used to configure the tests and interact with the server
 - [server](../app/server/) - The HPPS server application
 - [TCK](../app/tck/) - A set of XML files, which are exported from the client and are required by the test editor.

 ### Target platforms

  - Windows x64 - Most builds are still for x86 processors, but the targeted platform is x64
  - Linux x64 - For easier debugging and development of the linux builds
  - Linux arm64 - To run on the PDA and RDC

### Releases

 - pure - The pure HPPS implementation without any specific additional behavior
 - customers - Each customer usually requires their own set of configurations and additional processes
 - stations - Some customers may even have multiple test stations with different configurations

 ### Modules

Features should be implemented as modules, so that they may be added to the application and releases, depending on the needs.

## 