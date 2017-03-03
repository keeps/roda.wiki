This guide will have information on:

1. [How to get the source code](#how-to-get-the-source-code)
2. [RODA build system (Apache Maven)](#roda-build-system)
3. [How the code is laid out](#code-structure)
4. [How to build and run](#build)
5. [How to set up the development environment](#dev-env)
6. [How to contribute](#contribute)

## How to get the source code

You can easily get the source code by cloning the project into your machine (just needs git installed):
```bash
$ git clone https://github.com/keeps/roda.git roda.git
```

If you plan to contribute to RODA, you will need to first fork the repository into your own GitHub account and then clone it into your machine. To learn how to do it, please check this [GitHub article](https://help.github.com/articles/fork-a-repo).

## <a id="roda-build-system"></a> RODA build system (Apache Maven)

RODA uses [Apache Maven](http://maven.apache.org/) build system. Being a multi-module Maven project, in the root **pom.xml** is declared all the important information to all modules in RODA, such as:
* Modules to be included in the default build cycle
* Maven repositories to be used
* Dependency management (version numbers are declared here and inherited by the sub-modules)
* Plugin management (version numbers are declared here and inherited by the sub-modules)
* Profiles available (There are a lot of usable profiles. One that only includes the core projects (**core**), other that includes user interface projects (**wui**) and some other ones that, for example, can include external plugins projects that can be integrated in RODA (**all**)).
* Etc.

## <a id="code-structure"></a> How the code is laid out

RODA core is structured as follows:
* **code-style** - checkstyle & Eclipse code formatter files
* **roda-common/** - this module contains common components used by other projects
  * **roda-common-data** - this module contains all RODA related model objects used in all other projects
  * **roda-common-utils** - this module contains base utilities to be used by other projects
* **roda-core/** - this module contains model, index and storage services & core plugins
  * **common** - this module contains roda-core utilities
  * **index** - this module contains all about indexing RODA entities
  * **migration** - this module contains all about migrate RODA entities when changes occur
  * **model** - this module contains all about using RODA entities like CRUD
  * **roda-plugins** - this module contains core plugins sub-divided in sub-modules (characterization, reindex, ingest & others)
  * **roda-plugins/characterization** - this module contains roda core description objects manipulation plugins 
  * **roda-plugins/ingest** - this module contains roda core ingest task plugins 
  * **roda-plugins/reindex** - this module contains index maintenance roda core plugins
  * **roda-plugins/antivirus** - this module contains roda core plugins related to antivirus 
  * **roda-plugins/base** - this module contains roda core miscellaneous plugins 
  * **storage** - this module contains all about how to maintain RODA entities independently of the storage type used 
* **roda-ui/roda-wui** - this project contains the Web User Interface (WUI) web application and the web-services REST. Basically the components to allow user to interact directly with RODA
* **pom.xml** - root Maven Project Object Model

## <a id="build"></a> How to build and run

The prerequisites to build RODA are:
 * Git client
 * Apache Maven
 * Apache Ant
 * Oracle Java 8

To install all dependencies in Debian based systems execute:
```bash
$ sudo add-apt-repository ppa:webupd8team/java
$ sudo apt-get update
$ sudo apt-get install oracle-java8-installer
$ sudo apt-get install oracle-java8-set-default
$ sudo apt-get install git maven ant
```

To compile, go to the RODA sources and execute the command:
```bash
$ mvn clean install
```

After a successful compile, the installer will be available at `roda-installer/roda-installer.zip`. To install, uncompress the archive and follow the instructions on the file INSTALL.txt that is inside.

## <a id="dev-env"></a> How to set up the development environment

### Needed software/tools
Besides the software needed to build RODA ([see the build section](#build)), you need:
* Eclipse for Java ([Download page](http://www.eclipse.org/downloads/))
* Eclipse Maven Plugin ([Download & install instructions](http://www.eclipse.org/m2e/download/))

Optionally you may install the following tools:
* Google Plugin for Eclipse ([Download & install instructions](https://developers.google.com/eclipse/docs/getting_started)) is usefull to develop and test graphical user interface developments.

**NOTE:** This is not a restrictive list of software to be used for developing RODA (as other software, like IDEs, can be used instead of the one suggested.) 

### How to import the code in Eclipse
1. Start Eclipse
2. Select "File > Import". Then, select "Maven > Existing Maven Projects" and click "Next"
3. In the "Root Directory", browse to RODA source code directory on your filesystem and select "Open"
4. Optionally, you can add it to a "Working set"
5. Click "Finish"

## <a id="contribute"></a> How to contribute

1. [Fork the RODA GitHub project](https://help.github.com/articles/fork-a-repo)
2. Change the code and push into the forked project
3. [Submit a pull request](https://help.github.com/articles/using-pull-requests)

To increase the changes of you code being accepted and merged into RODA source here's a checklist of things to go over before submitting a contribution. For example:
* Has unit tests (that covers at least 80% of the code)
* Has documentation (at least 80% of public API)
* Agrees to contributor license agreement, certifying that any contributed code is original work and that the copyright is turned over to the project

### Translations

If you would like to translate RODA to a new language please read [Internationalization guidelines](Internationalization-guidelines).

### External plugins

To create new external plugins and import them to RODA it is necessary to:
* Create a new Maven project that depends on roda-core and declare the plugin class qualified name on _pom.xml_ like, for example: [pom.xml](https://github.com/keeps/roda/blob/master/roda-core/roda-plugins/characterization/roda-plugin-characterization-droid/pom.xml)
* The plugin class must extend **Plugin** interface and implement the necessary methods like, for example: [Droid plugin](https://github.com/keeps/roda/blob/master/roda-core/roda-plugins/characterization/roda-plugin-characterization-droid/src/main/java/org/roda/core/plugins/plugins/characterization/DroidPlugin.java)
* After create the plugin, it is necessary to compile the new project to generate a jar file
* That jar file should then be included under RODA base installation folder specifically in **config/plugins/**