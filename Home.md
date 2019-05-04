# MAE user's guide
1. Introduction
    1. [Features](#features)
    1. [License](#license)
    1. [Contributors](#contributors)
    1. [Contact](#contact)
1. [[Getting Started|getting-started]]
1. [[Defining an Annotation Task|defining-dtd]]
1. [[Annotation Workflow|annotation]]
1. [[Adjudication Workflow|adjudication]]
1. [[IAA calculator|IAA-Calculator]]

## Introduction 

MAE (Multi-document Annotation Environment) is a annotation tool for natural language text annotation. 

### Features

* Flexibility in defining custom annotation tasks, 
* Arbitrary tag anchoring, including
    * discontiguous text spans, 
    * non-consuming tags, 
* Easy creation of links between extent entities
* Visually supported adjudication of multiple annotations
* Stand-off XML output in line with Linguistic Annotation Framework ([Ide and Romary, 2004](http://anthology.aclweb.org/W/W03/W03-0804.pdf))

### License 
MAE is a free software: you can redistribute it and/or modify it under the terms of the [GNU General Public License](http://www.gnu.org/licenses/gpl.html) as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.

Also, current MAE is written using open source software below.

#### Open Source Software Used in MAE

* [Maven](https://maven.apache.org/) ([apache2](http://www.apache.org/licenses/))
* [Apache common-io](https://commons.apache.org/) ([apache2](http://www.apache.org/licenses/))
* [Xerial sqlite3-JDBC driver](https://bitbucket.org/xerial/sqlite-jdbc) ([apache2](http://www.apache.org/licenses/))
* [LogBack logging framework](http://logback.qos.ch/) ([LGPL 2.1](http://logback.qos.ch/license.html))
* [SLF4J logging framwork](http://www.slf4j.org/) ([MIT](http://www.slf4j.org/license.html))
* [ORMlite](http://ormlite.com/) ([open source license](http://ormlite.com/javadoc/ormlite-core/doc-files/ormlite_9.html#License)) 
* [DKPro Statistics](https://dkpro.github.io/dkpro-statistics/) ([apache2](http://www.apache.org/licenses/))

### Contributors

* [Keigh Rim](https://github.com/keighrim) ([Rim, 2016](http://sigsem.uvt.nl/isa12/ISA12Proceedings.pdf#page=85))
* [Amber Stubbs](http://amberstubbs.net/) ([Stubbs, 2011](https://aclweb.org/anthology/W/W11/W11-0416.pdf))


### Contact

Please use the [issue tracker](https://github.com/keighrim/mae-annotation/issues) on the project repository for reporting bug or feedback. 
