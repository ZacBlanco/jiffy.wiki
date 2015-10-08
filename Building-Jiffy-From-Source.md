# Building Jiffy with Maven

Jiffy requires [Apache Maven](http://maven.apache.org) to build the JAR libraries. I'm assuming that you've already installed the JDK and JRE.

If you don't have maven installed already then use the following links to learn how to install it:

- [Windows](https://maven.apache.org/guides/getting-started/windows-prerequisites.html)
- [OS X/ Linux](https://maven.apache.org/install.html)

To build Jiffy using Maven, open a terminal or command prompt. Use the `cd` command to navigate to the root directory of the project. i.e.

```
cd ~/{path}/{to}/jiffy
```

Then run the command:

```
mvn clean install
```

This command will compile Jiffy and run the unit tests to make sure the build is successful. The jars for each can be found in `.../jiffy/{module-name}/target`