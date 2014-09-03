This guide will have information on:

1. [How to get the source code](#-How-to-get-the-source-code)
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
* Profiles available (e.g., RODA installer is **ONLY** created when the profile **create-installer** is used, and if you are developing and you want to build RODA a little faster but with less optimizations you can also use the profile **dev**).
* Etc.

## <a id="code-structure"></a> How the code is laid out

RODA core is structured as follows:
* **code-style** - checkstyle & Eclipse code formatter files
* **roda-common** - this module contains common components used by other projects
* **roda-core/** - this module contains core web-services, core plugins, fedora client utility and RODA authentication & authorization filter for fedora web application
  * **roda-core-services** - this project is the core application (web-services)
  * **roda-plugins** - this module contains core plugins sub-divided in sub-modules (converters, description, ingest & others)
  * **roda-plugins/converters** - this module contains roda core migration plugins 
  * **roda-plugins/description** - this module contains roda core description objects manipulation plugins 
  * **roda-plugins/ingest** - this module contains roda core ingest task plugins 
  * **roda-plugins/maintenance** - this module contains roda core maintenance plugins (automatic reject SIPs, etc)
  * **roda-plugins/statistics** - this module contains roda core statistical data gatherer plugin 
  * **roda-plugins/misc** - this module contains roda core miscellaneous plugins 
  * **fedora-client-utility** - this module contains Fedora client library used by RODA core to connect to Fedora Commons.
  * **roda-fedora-security** - this module contains a servlet filter for Fedora Commons web application that does authentication and authorization of users based on RODA's user/group/roles.
* **roda-client** - this project is the core web-services client library
* **roda-ui/** - this module contains user interface components Web User Interface (WUI) and RODA-in (SIP creator & uploader)
  * **roda-wui** - this project is the Web User Interface (WUI) web application
  * **roda-in** - this project is a desktop application for creating SIPs and submit them to RODA core 
  * **roda-in-installer** - this project is a web application that packages *roda-in* application and alows producers to download it for several platforms
* **roda-migrator/** - this module contains file-format migration components 
  * **roda-migrator-services** - this project contains GNU/Linux file-format migration web-services web application
  * **roda-migrator-win** - this project contains Windows file-format migration web-services web application
  * **roda-migrator-client** - this project contains migration web-services client library
* **roda-handle** - this project is a RODA implementation of Handle System server
* **roda-installer** - this project is the RODA installer (it produces RODA installer package)
* **pom.xml** - root Maven Project Object Model

## <a id="build"></a> How to build and run

The prerequisites to build RODA are:
 * Git client
 * Apache Maven
 * Apache Ant
 * OpenJDK 6 JDK

To install all dependencies in Debian based systems execute:
```bash
$ sudo apt-get install git maven ant openjdk-6-jdk
```

To compile, go to the RODA sources and execute the command:
```bash
$ mvn clean install -Pcreate-installer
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