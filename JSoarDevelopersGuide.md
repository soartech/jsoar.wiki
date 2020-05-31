# Introduction

The instructions here are only if you're interested in checking out JSoar and building it from source, or contributing to the JSoar source code. To use JSoar in a project, just grab the jars from a release and see [[JSoarUsersGuide]]

# Software Requirements

JSoar has the following software requirements:

- Java 1.8 or newer
- Maven 3.x or newer

# Coding Conventions

The coding conventions for the JSoar codebase are stored as Eclipse formatter rules in **[jsoar/eclipse-formatter.xml](https://github.com/soartech/jsoar/blob/master/eclipse-formatter.xml)**. 

To import into Eclipse:

    Window -> Preferences -> Java -> Code Style -> Formatter -> Import ...

Otherwise, basic rules are:

- NO TABS
- 4 spaces of indentation
- Opening braces on their own line
- WRITE TESTS
- Document public methods

# Getting JSoar into your IDE

JSoar is a maven project, so you should import it as a maven project into your IDE. You do not need the root pom.xml to be imported.

# Running the code

There are already Eclipse launch configurations set up in the tools/launches folder. If you're not using Eclipse, you should examine these files to see how to set things up in your IDE.

JSoar uses JUnit 4. Please run these tests so you know you haven't broken anything. New unit tests go in the src/test/java folder of the appropriate sub-project.

# Building a release

See the [README.md](https://github.com/soartech/jsoar/blob/maven/README.md).