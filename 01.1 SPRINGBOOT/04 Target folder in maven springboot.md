

The `target/` folder is the default build output directory in a Maven project. Maven automatically generates it during the build process.

## Project Structure

- `src/` - Original source code and resources.
- `target/` - Generated build output. (jar file)
- `pom.xml` - Maven configuration and dependencies.

## Contents of the Target Folder

- `classes/` - Compiled Java classes and resources.
- `test-classes/` - Compiled test classes.
- `generated-sources/` - Automatically generated source code.
- `maven-status/` - Maven compilation status.
- `surefire-reports/` - Unit test reports.
- `*.jar` - Packaged application artifact.

## Build Flow

1. `./mvnw compile` - Compiles source code into `target/classes/`.
2. `./mvnw test` - Runs unit tests.
3. `./mvnw package` - Packages the application into a JAR or WAR.
4. `./mvnw clean` - Deletes the target directory.

## Deployment Using JAR

- Spring Boot can package the application as an executable JAR.
- The JAR contains compiled classes, resources, dependencies and an embedded server.
- Copy the JAR to the deployment server.
- Run the application using:

  `java -jar my-app.jar`

- A compatible Java runtime is required on the server.
- Maven and the original source code are not required to run the executable JAR.

## Key Interview Points

- The target folder is generated automatically by Maven.
- It can be safely deleted and regenerated.
- It should not be committed to Git.
- The JAR is a deployable artifact.
- Only the executable JAR needs to be transferred, not the entire target folder.