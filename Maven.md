
# Maven

This section will give a brief intro to how Maven is used in the spring boot project

## Maven Intro
Maven is a powerful package management tool primarily used for Java projects. It simplifies the process of managing a project's dependencies, ensuring that the 
correct libraries and their versions are included and streamlines the build process which making it easier to manage complex projects.

A typical Maven pom.xml file might look like this:
```
    <properties>
        <java.version>19</java.version>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <version>2.1.0</version>
        </dependency>
    </dependencies>
```
Properties: This section allows you to define common values that can be reused throughout the pom.xml. For instance, <java.version>19</java.version> specifies the Java version for the project.

Dependencies: This is where you list the libraries your project relies on. Each dependency is identified by its groupId, artifactId, and version.
* groupId: Represents the organization or group that the dependency belongs to. 
* artifactId: The name of the library or project. 
* version: The version of the library.
You can search for and find various packages on the Maven Central Repository (https://central.sonatype.com). Once a dependency is listed in the pom.xml, Maven will automatically download and integrate the specified library into your project.

## Include Maven in Your Project
To include Maven in your project, follow these straightforward steps:
1. Install Maven: Ensure you have Maven installed on your system. If not, download and install it from the official Maven website.
2. Position the POM File: Place the pom.xml file in the root directory of your project. This file defines your project's dependencies and configurations.
3. Open with Maven: If you're using IntelliJ IDEA IDE, simply click on "Open project with maven". This action will allow the IDE to recognize and manage the project using Maven.

## Maven Commands and Deployment

The maven generated file is locate in the root folder called `target`

`mvn clean`: This command cleans the target/ directory, removing all files and previous builds.

`mvn compile`: Compiles your project's source code. File will be placed in target/classes/.

`mvn package`: Packages the compiled code into JAR file.

`mvn install`: Installs the packaged code into the local Maven repository, making it available for other local projects.

The generated JAR file will be used for application deployment.

## Resolving Maven Dependency Issues

From my own experience sometimes Maven struggles to download packages. If Java code shows an "import error" and Maven reports "package not found", This can be resolved by cleaning the local file and redownload:
1. **Ensure Connection**: Check your internet.
2. **Inspect `pom.xml`**: Confirm the package's `groupId`, `artifactId`, and `version`.
3. **Clear Local Cache**:
    - Navigate to Maven's local repository, typically found at `.m2/repository/`.
    - Delete the problematic package.
4. **Redownload**: Maven will attempt to fetch the package again on the next build.
5. **Retry Build**:  `mvn clean install`