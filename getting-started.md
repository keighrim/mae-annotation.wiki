# MAE user's guide
1. [[Introduction|Home]]
1. Getting Started
    1. [Requirements](#requirements)
    1. [Download](#download)
    1. [Run](#running)
    1. [Build](#building-from-the-source)
1. [[Defining an Annotation Task|defining-dtd]]
1. [[Annotation Workflow|annotation]]
1. [[Adjudication Workflow|adjudication]]
1. [[IAA calculator|IAA-Calculator]]
 
## Getting Started

### Requirements

#### To Run: Java

MAE is written in JAVA. Thus, to run MAE, users need JAVA. Different versions of MAE requires different minimum Java versions. In short, Java 8 or later works for all MAE. For details see the table below. Annotators can download and install Java from [Oracle](http://java.com/en/download/) (cross-platform) or an open source alternative, [OpenJDK](http://openjdk.java.net/install/) project (for GNU/linux)

 MAE | minimum Java required 
:---:|:---:
0.x| Java 6 
1.0| Java 7 
2.0| Java 7 
2.1| Java 8 

For Windows and GNU/Linux users using a higher resolution display and the system provided UI scaling, **Java 9 is recommended** as Java 8 doesn't work with system HiDPI configuration (HiDPI scaling on MacOS is fine). See [below](#running) for detailed instructions. 

#### To Compile from the Source Code: Maven
NOTE: First off, most users don't need to build MAE from scratch. They can grap an executable `jar` file and run. See [below](#download).

Stating from v1.0, MAE is using [Maven](https://maven.apache.org/) to build. That is, Maven is required to compile MAE from the source.

#### Unicode Font
To provide robust support for Unicode characters, MAE is using [DejaVu Sans](http://dejavu-fonts.org/wiki/Main_Page) font as the default. However, the font is not embedded in MAE, so users need to install it for richer Unicode rendering.

### Download 
Use [releases](https://github.com/keighrim/mae-annotation/releases) page to download an executable binary (`jar`) or release package (`zip`).

### Running
To run MAE, users need to run `mae-<VERSION>.jar` file. The exact file name can vary depend on the version.

Simply double click `.jar` file in file explorers, to run. 

It can run from command line, which will print out runtime logs;
    
    > java -jar <MAE>.jar

If you are on Windows and using HiDPI UI scaling, Java 9 (or later) will take care of scaling MAE to make everything is readable. Just be sure to use the proper version. 

    > /path/to/java9/bin/java -jar <MAE>.jar 

If you are on GNU/Linux and using HiDPI UI scaling, you might need to set a system property in addition to using Java 9 (or later). 

    > /path/to/java9/bin/java -Dsun.java2d.uiScale=2 -jar <MAE>.jar 
    > # change value of sun.java2d.uiScale as you need 

### Building from the Source

Get the source code by cloning the repository ([git](https://git-scm.com/) is required).

    > git clone https://github.com/keighrim/mae-annotation

[Once Maven is ready](https://maven.apache.org/install.html), building is fairly easy.

    > cd mae-annotation
    > mvn package

This will generate an executable `mae-<VERSION>.jar` file in `target` directory

For the most recent, pre-release, and *unstable* version, compile from [`develop`](https://github.com/keighrim/mae-annotation/tree/develop) branch.

    > git checkout develop
    > mvn package
