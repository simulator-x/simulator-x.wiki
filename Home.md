#Simulator X
Simulator X is an evolutionary platform for software technology research in the area of intelligent RIS. The current architecture incorporates some well known abstractions and good practices as well as some interesting experimental features ([Latoschik, 2011](#ref:latoschik2011)):

- Unified concurrency model based on actors.
- Shared entity model using a distributed state.
- Component architecture using the concurrency model.
- Functional/OOP approach based on Scala.
- Semantic binding for the integration of AI.
- Generic support for multimodal interfaces.

## Table of contents
- [Getting started](#toc:gettingStarted)
	- [Setting up the environment](#toc:settingUpTheEnvironment)
		- [Git](#toc:git)
		- [Java](#toc:java)
		- [IntelliJ](#toc:intellij)
	- [Setting up the project](#toc:settingUpTheProject)
- [References](#toc:references)

<a name="toc:gettingStarted"></a>
## Getting started

<a name="toc:settingUpTheEnvironment"></a>
### Setting up the environment
This section describes how to setup a system to obtain, built and run Simulator X to ultimately develop own applications. The Simulator X project is hosted at [GitHub](https://github.com) and mainly developed using the programming language [Scala](http://www.scala-lang.org) in conjuction with the IDE [IntelliJ](http://www.jetbrains.com/idea/). To compile and run the Scala code an installation of the Java Development Kit (JDK) is required. Considering all dependancies the supported operating systems are (at least) Windows (7 and 8), Linux and MacOSX (10.6 and later).

<a name="toc:git"></a>
#### Git
The Simulator X project is hosted at [GitHub](https://github.com) and can be accessed via the following project URL: [https://github.com/organizations/simulator-x](https://github.com/organizations/simulator-x)

To obtain the source code you will likely need to setup the version control system (VCS) git on your system. See for example GitHub's [Getting Started](https://help.github.com/articles/set-up-git) for help.

<a name="toc:java"></a>
#### Java
Simulator X runs on the Java Virtual Machine (JVM). It is compatible with Oracles's Java 6 on all supported operating systems. In addition it is compatible with Oracles's Java 7 on Windows systems.

To compile and run Simulator X you need the Java Development Kit (JDK) to be installed on you system and your _path_ environment to be configured to contain your JDK's _bin_ folder (_E.g. you should be able to execute `java` and `javac` in a terminal if your configuration is right._).

<a name="toc:intellij"></a>
#### IntelliJ
The repository of Simulator X obtained from GitHub contains a preconfigured IntelliJ project as a easy starting point for the development own applications. In order to use this configuration you need to install at least the free community version of JetBrain's IDE [IntelliJ IDEA](http://www.jetbrains.com/idea/index.html) as well as the plugins _SBT_ and _scala_ (see JetBrain's [plugin page](http://www.jetbrains.com/idea/plugins/index.html) for a how-to).

<a name="toc:settingUpTheProject"></a>
### Setting up the project

<a name="toc:references"></a>
## References

<a name="ref:latoschik2011"></a>
Latoschik, M. E., & Tramberend, H. (2011). Simulator X: A scalable and concurrent architecture for intelligent realtime interactive systems. In 2011 IEEE Virtual Reality Conference (pp. 171-174). IEEE. [http://dx.doi.org/10.1109/VR.2011.5759457](http://dx.doi.org/10.1109/VR.2011.5759457)
