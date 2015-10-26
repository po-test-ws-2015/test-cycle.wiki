## How To create your own fixture

This guide should clarify how to build your own fixture for Testeditor / Fitnesse.

### Step 1 - Getting the core

Just clone - or fork and clone - the basic fixture repository of Testeditor `https://github.com/test-editor/fixtures`.

### Step 2 - Importing the projects

Now we will start importing the required Maven projects into our favorite IDE. In this case we will use Eclipse.

Use `File -> Import -> Maven -> Existing Maven Projects` and click `Next`. Now select the Root Directory where you cloned the fixture repository.

You will see a list of the available Maven projects. Select the projects `org.testeditor.fixture.parent` and `org.testeditor.fixture.core` and click on `Finish`.

### Step 3 - Building the core fixture

Before creating our own fixture, we'll need the core fixture jar. Just do a `mvn clean package` and the core fixture will be built in a subfolder called `target`. (e.g. `target/core-fixture-2.5.2-SNAPSHOT.jar`)

Using Eclipse you can create a run configuration for this step. `Run -> Run Configurations... -> Maven Build -> New` and select `org.testeditor.fixture.core` as `Base directory` with the `Goals` `clean package`. If you run this command, the jar should be built. Be sure to have JDK and not JRE as default environment of your workspace, else you have to change it globally and per project.

### Step 4 - Your own fixture

Now we are able to create our own fixture. The easiest way is to copy one of the available fixtures and customize the package names etc.

Be sure to edit the following files:
    - `pom.xml` (e.g. `web-fixture` to `mydriver-fixture`)
    - The folders containing the parent fixture name (e.g. `web` to `mydriver`)
    - all packages in `*.java` files (e.g. `org.texteditor.fixture.web` to `org.texteditor.fixture.mydriver`)
    - If there is a `content.txt` in `src/main/resources/te-artifacts/*/content.txt` you probably have to change it. (e.g. `src/main/resources/te-artifacts/HtmlWebFixture/content.txt` and change `org.testeditor.fixture.web` to `org.testeditor.fixture.mydriver` and `org.testeditor.fixture.web.HtmlWebFixture` to `|org.testeditor.fixture.mydriver.HtmlWebFixture|`)

Now you are nearly ready to do a first build of your fixture. But we need to add the core fixture to our maven repository or change it to be a system dependency. To make it a system dependency (the dirty way), just change the following lines in the `pom.xml`:

```xml
<dependency>
    <groupId>org.testeditor.fixture</groupId>
    <artifactId>core-fixture</artifactId>
    <version>${core.fixture.version}</version>
</dependency>
```

```xml
<dependency>
    <groupId>org.testeditor.fixture</groupId>
    <artifactId>core-fixture</artifactId>
    <version>${core.fixture.version}</version>
    <scope>system</scope>
    <systemPath>${basedir}/../core/org.testeditor.fixture.core/target/core-fixture-2.5.2-SNAPSHOT.jar</systemPath>
</dependency>
```

> Make sure to use the correct filename of your core fixture build ;)
