This page is a placeholder for the developer guide, that is currently under construction.

This guide will have information on:

1. [How to get the source code](#get-source-code)
2. [RODA build system (Apache Maven)](#roda-build-system)
3. [How the code is laid out](#code-structure)
4. [How to build and run](#build)
5. [How to set up the development environment](#dev-env)
6. [How to contribute](#contribute)

## <a id="get-source-code"></a> How to get the source code

You can easily get the source code by cloning the project into your machine (just needs git installed):
```bash
$ git clone https://github.com/keeps/roda.git roda.git
```

But, if you plan to change the code and publish it back, you will need to first fork the repository into your own GitHub account and then clone it into your machine. To learn how to do it, please check this [GitHub article](https://help.github.com/articles/fork-a-repo).

## <a id="roda-build-system"></a> RODA build system (Apache Maven)

Before the release of RODA source code in GitHub, RODA used Apache Ant as the build system. From now on (version 1.1.0), in order to simplify the build process (& dependency management), RODA is build using Apache Maven. 
Being a multi-module Maven project, in the root **pom.xml** is declared all the important information to all modules in RODA, such as:
* Modules to be included in the default build cycle
* Maven repositories to be used
* Dependency management (version numbers are declared here and inherited by the sub-modules)
* Plugin management (version numbers are declared here and inherited by the sub-modules)
* Profiles available (e.g., RODA installer is **ONLY** created when the profile **create-installer** is used, and if you are developing and you want to build RODA a little faster but with less optimizations you can also use the profile **dev**).
* Etc.

## <a id="code-structure"></a> How the code is laid out

RODA directory structure is as follows:
* **/code-style/** (checkstyle & Eclipse code formatter files)
* **/roda-client/** (client library of roda-core)
* **/roda-common/** (common components)
* **/roda-core/** (core web-services & plugins (converters, description, ingest, & others))
* **/roda-handle/** (Handle System capabilities)
* **/roda-installer/** (component that knows how to build the installer)
* **/roda-migrator/** (windows and linux web-services for file format migrations)
* **/roda-ui/** (Web User Interface (WUI) and RODA-in (SIP creator & uploader))
* **pom.xml** (root Maven **Project Object Model**)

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

**NOTE:** This is not a restrictive list of software to be used for developing RODA (as other software, like IDEs, can be used instead of the one suggested.) 

### How to import the code in Eclipse
1. Start Eclipse
2. Select "File > Import". Then, select "Maven > Existing Maven Projects" and click "Next"
3. In the "Root Directory", browse to RODA source code directory on your filesystem and select "Open"
4. Optionally, you can add it to a "Working set"
5. Click "Finish"

### How to re-deploy 

> This section is under construction
> It will contain:
> * Pre-requisites (get source, eclipse, eclipse plugins as checkstyle and jboss tools, jboss, mysql, etc.)
> * Configuration (configure eclipse plugins, import maven project, etc.)
> * Code change and re-deploy procedure

<!-- TODO rcastro -->

## <a id="contribute"></a> How to contribute

> This section is under construction
> Here it will be defined the criteria for contributing to the project, including a checklist of things to go over before submitting a contribution. For example:
> * Has unit tests (that covers at least 80% of the code)
> * Has documentation (at least 80% of public API)
> * Agrees to contributor license agreement, certifying that any contributed code is original work and that the copyright is turned over to the project
> 
> Also, it will be explained how to submit the code:
> 
> 1. [Fork the RODA GitHub project](https://help.github.com/articles/fork-a-repo)
> 2. Change the code and push into the forked project
> 3. [Submit a pull request](https://help.github.com/articles/using-pull-requests)