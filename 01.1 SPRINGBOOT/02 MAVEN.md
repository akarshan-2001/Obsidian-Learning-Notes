

It is a build tool...and give as and executable project

It is developed by Apache

It automatically downloads direct and indirect dependencies from https://mvnrepository.com/ and installs all the needed dependency while installing maven in the name of resolving dependency




-------

# mvn vs mvnw & COMMANDS

#### mvn (Maven)
- Executes the locally installed Maven.
- Requires Maven to be installed and configured on the system.
- Uses the system's Maven version.

#### mvnw (Maven Wrapper)
- A project-level script that executes a specific Maven version.
- Automatically downloads Maven if it is not already cached.
- Ensures consistent Maven versions across developers and CI/CD.
- Does not require a separate Maven installation.

#### Differences

| Feature | mvn | mvnw |
|---|---|---|
| Maven installation | Required | Not required |
| Maven version | System-configured | Project-configured |
| JDK required | Yes | Yes |
| Version consistency | Not guaranteed | Guaranteed |

## Maven Wrapper Files
- `mvnw` - Linux/macOS shell script.
- `mvnw.cmd` - Windows command script.
- `.mvn/wrapper/maven-wrapper.properties` - Specifies the Maven distribution URL and version.

## Common Commands

### Maven
- `mvn clean` - Deletes the target directory.
- `mvn compile` - Compiles source code.
- `mvn test` - Runs unit tests.
- `mvn package` - Creates a JAR or WAR.
- `mvn install` - Installs the artifact into the local .m2 repository.
- `mvn spring-boot:run` - Runs the Spring Boot application.

### Maven Wrapper
- `./mvnw clean package` - Cleans and packages the application.
- `./mvnw spring-boot:run` - Runs the Spring Boot application.
- `./mvnw -v` - Displays Maven and Java versions.

## Key Interview Points
- Both execute the same Maven build lifecycle.
- `mvnw` is a wrapper script, not a separate build tool.
- Prefer Maven Wrapper when available.
- Commit wrapper files to Git.
- On Windows, use `mvnw.cmd`.
 
