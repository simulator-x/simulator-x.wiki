#Simulator X
[Simulator X](http://www.hci.uni-wuerzburg.de/projects/simulator-x.html) is an evolutionary platform for software technology research in the area of intelligent RIS. The current architecture incorporates some well known abstractions and good practices as well as some interesting experimental features ([Latoschik, 2011](#REF_latoschik2011)):

- Unified concurrency model based on actors.
- Shared entity model using a distributed state.
- Component architecture using the concurrency model.
- Functional/OOP approach based on Scala.
- Semantic binding for the integration of AI.
- Generic support for multimodal interfaces.

For more information about Simulator X and its concepts visit [http://www.hci.uni-wuerzburg.de/projects/simulator-x.html](http://www.hci.uni-wuerzburg.de/projects/simulator-x.html) or have a look at the [Related publications](#TOC_relatedPublications).

## Table of contents
- [Getting started](#TOC_gettingStarted)
	- [Setting up the environment](#TOC_settingUpTheEnvironment)
		- [Git](#TOC_git)
		- [Java](#TOC_java)
		- [IntelliJ](#TOC_intellij)
	- [Setting up the project](#TOC_settingUpTheProject)
- [Components](#TOC_components)
	- [Ontology](#TOC_ontology)
- [References](#TOC_references)
- [Related publications](#TOC_relatedPublications)
   	- [2015](#TOC_pub2015)
   	- [2014](#TOC_pub2014)
   	- [2013](#TOC_pub2013)
   	- [2012](#TOC_pub2012)
   	- [2011](#TOC_pub2011)
   	- [2010](#TOC_pub2010)
	- [2009](#TOC_pub2009)


<a name="TOC_gettingStarted"></a>
## Getting started

<a name="TOC_settingUpTheEnvironment"></a>
### Setting up the environment
This section describes how to setup a system to obtain, built and run Simulator X to ultimately develop own applications. The Simulator X project is hosted at [GitHub](https://github.com) and mainly developed using the programming language [Scala](http://www.scala-lang.org) in conjuction with the IDE [IntelliJ](http://www.jetbrains.com/idea/). To compile and run the Scala code an installation of the Java Development Kit (JDK) is required. Considering all dependancies the supported operating systems are (at least) Windows (7 and 8), Linux and MacOSX (10.6 and later).

<a name="TOC_git"></a>
#### Git
The Simulator X project is hosted at [GitHub](https://github.com) and can be accessed via the following project URL: [https://github.com/organizations/simulator-x](https://github.com/organizations/simulator-x)

To obtain the source code you will need to setup the version control system (VCS) [Git](https://git-scm.com/) on your system. See for example GitHub's [Getting Started](https://help.github.com/articles/set-up-git) for help.

Once Git is installed you can clone the repository with `git clone --recursive`.
Alternativly you can use a GUI client like [SmartGit](http://www.syntevo.com/smartgit/).

<a name="TOC_java"></a>
#### Java
Simulator X runs on the Java Virtual Machine (JVM). It is compatible with Oracles's Java 8 on all supported operating systems.

To compile and run Simulator X you need the [Java Development Kit](http://www.oracle.com/technetwork/java/javase/overview/index.html) (JDK) to be installed on you system and your *path* environment to be configured to contain your JDK's *bin* folder (*e.g. you should be able to execute `java` and `javac` in a terminal if your configuration is right*).

<a name="TOC_intellij"></a>
#### IntelliJ
The repository of Simulator X obtained from GitHub contains a preconfigured IntelliJ project as a easy starting point for the development own applications. In order to use this configuration you need to install at least the free community version of JetBrain's IDE [IntelliJ IDEA](http://www.jetbrains.com/idea/index.html) as well as the plugins *SBT* and *scala* (see JetBrain's [plugin page](http://www.jetbrains.com/idea/plugins/index.html) for a how-to).

<a name="TOC_settingUpTheProject"></a>
### Setting up the project

First you need to download the project files. Go to [Simulator X's project page](https://github.com/organizations/simulator-x) and obtain the files via one of GitHub's download alternatives. Store them at a nice place at your system (*Hint: Choosing a path containing no whitespaces or special characters prevents errors in some cases. In general any valid path should be fine.*)

The files you downloaded contain a IntelliJ project. Open IntelliJ, select *Open Project* and choose the root folder of the files you just downloaded. The Simulator X project should load as a result, presenting you IntelliJ's default project view.

![IntelliJ's default project view][intellij-default]
[intellij-default]: https://raw.githubusercontent.com/wiki/simulator-x/simulator-x/figures/intellij-default.png "IntelliJ's default project view"

You may need to add your Java SDK in the project settings menu (*File → Project Structure → SDKs*) and set this SDK as project SDK (*Project Settings → Project*).

![IntelliJ's project structure][intellij-project_structure]
[intellij-project_structure]: https://raw.githubusercontent.com/wiki/simulator-x/simulator-x/figures/intellij-project_structure.png "IntelliJ's project structure"

Now you need to refresh the SBT project (this might take a while).

![SBT refresh][intellij-sbt_refresh]
[intellij-sbt_refresh]: https://raw.githubusercontent.com/wiki/simulator-x/simulator-x/figures/intellij-sbt_refresh.png "SBT refresh"

When the SBT project is refreshed the run configurations have to be changed. Therefor, open the Run/Debug Configurations dialog (*Run → Edit Configurations*), open the default configuration of Applications (*Defaults → Application*), remove (**&#xff0d;**) *Make* as default behaviour before an application is launched and add (**&#65291;**) *Run SBT Action 'compile'* instead.

![Run/Debug Configuration dialog: remove Make][intellij-remove_make]
[intellij-remove_make]: https://raw.githubusercontent.com/wiki/simulator-x/simulator-x/figures/intellij-remove_make.png "Run/Debug Configuration dialog: remove Make"

![Run/Debug Configuration dialog: add SBT Action][intellij-add_sbt_compile]
[intellij-add_sbt_compile]: https://raw.githubusercontent.com/wiki/simulator-x/simulator-x/figures/intellij-add_sbt_compile.png "Run/Debug Configuration dialog: add SBT Action"

If necessary, increase the maximum heap size (recommended) by adding `-Xmx2g` (2g equals two GB; modify it to your needs. See [Specifying Heap Size Values
](https://docs.oracle.com/cd/E13222_01/wls/docs81/perform/JVMTuning.html#1109778) for more information) to *VM Options*.

Now close IntelliJ and discard all changes in the runConfigurations directory made by IntelliJ by `git checkout -- .idea/runConfigurations/` or using SmartGit.

When the changes are discarded you can reopen IntelliJ and test the setup by running Simulator X's basic example.

![Run basic example application][intellij-run_basic_example]
[intellij-run_basic_example]: https://raw.githubusercontent.com/wiki/simulator-x/simulator-x/figures/intellij-run_basic_example.png "Run basic example application"

After choosing wheather to use the editor component you should see a ball bouncing on a rotating table.

![Simulator X: Basic Example][simx-basic_example]
[simx-basic_example]: https://raw.githubusercontent.com/wiki/simulator-x/simulator-x/figures/simx-basic_example.png "Simulator X: Basic Example"

<a name="TOC_components"></a>
## Components

Components are documented in seperate wikis (see specific component below).

<a name="TOC_ontology"></a>
### Ontology

For further documentation have a look at the [Ontology Wiki](https://github.com/simulator-x/ontologygen/wiki)

<a name="TOC_references"></a>
## References

<a name="REF_latoschik2011"></a>
Latoschik, M. E., & Tramberend, H. (2011, March). Simulator X: A scalable and concurrent architecture for intelligent realtime interactive systems. In *2011 IEEE Virtual Reality Conference* (pp. 171-174). IEEE. [http://dx.doi.org/10.1109/VR.2011.5759457](http://dx.doi.org/10.1109/VR.2011.5759457)

<a name="TOC_relatedPublications"></a>
## Related publications

<a name="TOC_pub2015"></a>
### 2015

Wiebusch, D., & Latoschik, M. E. (2015). Decoupling the entity-component-system pattern using semantic traits for reusable realtime interactive systems. In *IEEE VR Workshop on Software Engineering and Architectures for Realtime Interactive Systems*.

Fischbach, M. (2015, November). Software techniques for multimodal input processing in realtime interactive systems. In *Proceedings of the 2015 ACM on International Conference on Multimodal Interaction* (pp. 623-627). ACM. [http://dx.doi.org/10.1145/2818346.2823308](http://dx.doi.org/10.1145/2818346.2823308)

<a name="TOC_pub2014"></a>
### 2014

Wiebusch, D., & Latoschik, M. E. (2014, March). A uniform semantic-based access model for realtime interactive systems. In *2014 IEEE 7th Workshop on Software Engineering and Architectures for Realtime Interactive Systems (SEARIS)* (pp. 51-58). IEEE. [http://dx.doi.org/10.1109/SEARIS.2014.7152801](http://dx.doi.org/10.1109/SEARIS.2014.7152801)

Latoschik, M. E., & Fischbach, M. (2014, June). Engineering variance: Software techniques for scalable, customizable, and reusable multimodal processing. In *International Conference on Human-Computer Interaction* (pp. 308-319). Springer International Publishing. [http://dx.doi.org/10.1007/978-3-319-07233-3_29](http://dx.doi.org/10.1007/978-3-319-07233-3_29)

Fischbach, M., Zimmerer, C., Giebler-Schubert, A., & Latoschik, M. E. (2014, September). [DEMO] Exploring multimodal interaction techniques for a mixed reality digital surface. In *2014 IEEE International Symposium on Mixed and Augmented Reality (ISMAR)*. [http://dx.doi.org/10.1109/ISMAR.2014.6948476](http://dx.doi.org/10.1109/ISMAR.2014.6948476)

Zimmerer, C., Fischbach, M., & Latoschik, M. (2014, November). Fusion of Mixed-Reality Tabletop and Location-Based Applications for Pervasive Games. In *Proceedings of the Ninth ACM International Conference on Interactive Tabletops and Surfaces* (pp. 427-430). ACM. [http://dx.doi.org/10.1145/2669485.2669527](http://dx.doi.org/10.1145/2669485.2669527)

Latoschik, M. E., & Stuerzlinger, W. (2014, March). On the Art of the Evaluation and Presentation of RIS-Engineering. In *2014 IEEE 7th Workshop on Software Engineering and Architectures for Realtime Interactive Systems (SEARIS)* (pp. 9-17). IEEE. [http://dx.doi.org/10.1109/SEARIS.2014.7152796](http://dx.doi.org/10.1109/SEARIS.2014.7152796)

Rehfeld, S., Tramberend, H., & Latoschik, M. E. (2014, November). Profiling and benchmarking event-and message-passing-based asynchronous Realtime Interactive Systems. In *Proceedings of the 20th ACM Symposium on Virtual Reality Software and Technology* (pp. 151-159). ACM. [http://dx.doi.org/10.1145/2671015.2671031](http://dx.doi.org/10.1145/2671015.2671031)

<a name="TOC_pub2013"></a>
### 2013

Rehfeld, S., Tramberend, H., & Latoschik, M. E. (2013, March). An actor-based distribution model for realtime interactive systems. In *2013 6th Workshop on Software Engineering and Architectures for Realtime Interactive Systems (SEARIS)* (pp. 9-16). IEEE. [http://dx.doi.org/10.1109/SEARIS.2013.6798103](http://dx.doi.org/10.1109/SEARIS.2013.6798103)

Giebler-Schubert, A., Zimmerer, C., Wedler, T., Fischbach, M., & Latoschik, M. E. (2013). Ein digitales Tabletop-Rollenspiel fur Mixed-Reality-Interaktionstechniken. In M. E. Latoschik, O. Staadt, & F. Steinicke (Eds.), *Virtuelle und Erweiterte Realitat, 10. Workshop der GI-Fachgruppe VR/AR* (pp. 181-184). Informatik. Shaker Verlag.

Fischbach, M., Neff, M., Pelzer, I., Lugrin, J.-L., & Latoschik, M. E. (2013). Input device adequacy for multimodal and bimanual object manipulation invirtual environments. In M. E. Latoschik, O. Staadt, & F. Steinicke (Eds.), *Virtuelle und Erweiterte Realitat, 10. Workshop der GI-Fachgruppe VR/AR* (pp. 145-156). Informatik. Shaker Verlag.

<a name="TOC_pub2012"></a>
### 2012

Fischbach, M., Treffs, C., Cyborra, D., Strehler, A., Wedler, T., Bruder, G., ... & Steinicke, F. (2012). A Mixed Reality Space for Tangible User Interaction. In *Proceedings of the GI Workshop on Virtual and Augmented Reality (GI VR/AR)* (pp. 25-36). [http://dx.doi.org/10.2370/9783844038682](http://dx.doi.org/0.2370/9783844038682)

Latoschik, M., & Tramberend, H. (2012, March). A scala-based actor-entity architecture for intelligent interactive simulations. *2012 5th Workshop on Software Engineering and Architectures for Realtime Interactive Systems (SEARIS)* (pp. 9-17). [http://dx.doi.org/10.1109/SEARIS.2012.6231175](http://dx.doi.org/10.1109/SEARIS.2012.6231175)

Fischbach, M., Wiebusch, D., Latoschik, M. E., Bruder, G., & Steinicke, F. (2012, September). Blending real and virtual worlds using self-reflection and fiducials. In *International Conference on Entertainment Computing* (pp. 465-468). Springer Berlin Heidelberg. [http://dx.doi.org/10.1007/978-3-642-33542-6_54](http://dx.doi.org/10.1007/978-3-642-33542-6_54)

Wiebusch, D., & Latoschik, M. E. (2012, March). Enhanced decoupling of components in intelligent realtime interactive systems using ontologies. In *2012 5th Workshop on Software Engineering and Architectures for Realtime Interactive Systems (SEARIS)* (pp. 43-51). IEEE.

Wiebusch, D., Fischbach, M., Latoschik, M. E., & Tramberend, H. (2012, December). Evaluating scala, actors, & ontologies for intelligent realtime interactive systems. In *Proceedings of the 18th ACM symposium on Virtual reality software and technology* (pp. 153-160). ACM. [http://dx.doi.org/10.1145/2407336.2407365](http://dx.doi.org/10.1145/2407336.2407365)

Wiebusch, D., Fischbach, M., Strehler, A., Latoschik, M. E., Bruder, G., & Steinicke, F. (2012). Evaluation von Headtracking in interaktiven virtuellen Umgebungen auf Basis der Kinect. In *Proceedings of the GI Workshop on Virtual and Augmented Reality (GI VR/AR)* (pp. 189-200). [http://dx.doi.org/10.2370/9783844038682](http://dx.doi.org/0.2370/9783844038682)

Fischbach, M., Wiebusch, D., Latoschik, M. E., Bruder, G., & Steinicke, F. (2012). smARTbox A Portable Setup for Intelligent Interactive Applications. *Mensch & Computer 2012 – Workshopband: interaktiv informiert–allgegenwärtig und allumfassend!?* (pp. 521-524). Oldenburg Verlag.

Fischbach, M., Latoschik, M. E., Bruder, G., & Steinicke, F. (2012, March). smARTbox: out-of-the-box technologies for interactive art and exhibition. In *Proceedings of the 2012 Virtual Reality International Conference* (p. 19). ACM. [http://dx.doi.org/10.1145/2331714.2331737](http://dx.doi.org/10.1145/2331714.2331737)

<a name="TOC_pub2011"></a>
### 2011

Latoschik, M. E., & Tramberend, H. (2011, March). Simulator X: A scalable and concurrent architecture for intelligent realtime interactive systems. In *2011 IEEE Virtual Reality Conference* (pp. 171-174). IEEE. [http://dx.doi.org/10.1109/VR.2011.5759457](http://dx.doi.org/10.1109/VR.2011.5759457)

Fischbach, M., Wiebusch, D., Giebler-Schubert, A., Latoschik, M. E., Rehfeld, S., & Tramberend, H. (2011). SiXton's curse - Simulator X demonstration. In *2011 IEEE Virtual Reality Conference* (pp. 255-256). IEEE. [http://dx.doi.org/10.1109/VR.2011.5759495](http://dx.doi.org/10.1109/VR.2011.5759495)

<a name="TOC_pub2010"></a>
### 2010

Wiebusch, D., Latoschik, M. E., & Tramberend, H. (2010). Ein Konfigurierbares World-Interface zur Kopplung von KI-Methoden an Interaktive Echtzeitsysteme. *Virtuelle und Erweiterte Realität, 7. Workshop of the GI special interest group VR/AR* (pp. 47-58). Shaker Verlag.

Latoschik, M. E., & Tramberend, H. (2010, September). Short paper: engineering realtime interactive systems: coupling & cohesion of architecture mechanisms. In *Proceedings of the 16th Eurographics conference on Virtual Environments & Second Joint Virtual Reality* (pp. 25-28). Eurographics Association. [http://dx.doi.org/10.2312/EGVE/JVRC10/025-028](http://dx.doi.org/10.2312/EGVE/JVRC10/025-028)

Lukas, L., Schwägerl, F., & Latoschik, M. E. (2010). Unifikationsbasierte Sprach-Gesten Fusion für Multimodale VR/AR-Schnittstellen. *Virtuelle und Erweiterte Realität, 7. Workshop of the GI special interest group VR/AR* (pp. 145-156). Shaker Verlag.

Rehfeld, S., & Latoschik, M. E. (2010). A comparison of parallelization methods for data flow networks. In *Software Engineering and Architectures for Realtime Interactive Systems (SEARIS), proceedings of the IEEE Virtual Reality 2010 workshop*.

<a name="TOC_pub2009"></a>
### 2009

Rehfeld, S., & Latoschik, M. E. (2009). Parallelisierung von Traverser-Operationen in Datenflussnetzen. *Virtuelle und Erweiterte Realität, 6. Workshop of the GI VR & AR special interest group* (pp. 73-89). Shaker Verlag.



