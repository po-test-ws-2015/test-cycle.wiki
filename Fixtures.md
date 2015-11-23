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

### Step 5 - "Installing" your fixture

To be able to use your fixture in Test Editor you need to copy your built fixture and the needed dependencies.

Just copy `${FIXTURE_ROOT}/target/${FIXTURE_NAME}-fixture-${VERSION_STRING}.jar` to `${TESTEDITOR_PATH}/plugins/org.testeditor.fixture.lib_${VERSION}/fixture` and all the libs from `${FIXTURE_ROOT}/target/libs` to `${TESTEDITOR_PATH}/plugins/org.testeditor.fixture.lib_${VERSION}/lib`.

### Test Editor and Fitnesse files

> We didn't find any way to create a Project in Test Editor using our fixture, so we created a default one and needed to edit the project files.

So to really use the fixture in Test Editor, you have to create a new project and in it create a TestSuite and TestCase. Now we need to edit this project to use our fixture.

In `${HOME}/.testeditor/${PROJECT_NAME}/FitNesseRoot/${PROJECT_NAME}/ScenarioLibrary` you will find the `content.txt`. Here you have to copy your content.txt of your fixture.

Also be sure to replace the Files `AllActionGroups.xml` and `TechnicalBindingTypeCollection.xml` in `${HOME}/.testeditor/${PROJECT_NAME}` with the new ones.

### File specific information

#### content.txt

The `content.txt` should look like this (`'''` are comments):

```
'''Import our package'''
|import|
|org.testeditor.fixture.appium|

'''Tell fitnesse the name of our fixture '''
!|Library|
|org.testeditor.fixture.appium.AppiumFixture|

-!|script|
|setTimeout|10|
|setElementlist|${ELEMENT_LISTE}|

'''Define all available methods and their parameters.'''
'''Make sure you have similar namings and texts in the other files to work properly.'''

'''AbstractAppiumFixture - Start App (startApp)'''
!|scenario|Starte App.|
|startApp;|

'''AbstractAppiumFixture - Stop App (stopApp)'''
!|scenario|Stoppe App.|
|stopApp;|

'''AbstractAppiumFixture - Click element (doClick)'''
!|scenario|Tippe Element|element|an.|
|doClick;|@element|

'''AbstractAppiumFixture - Check element's existence (elementExists)'''
!|scenario|Prüfe ob Element|element|existiert.|
|elementExists;|@element|

'''AbstractAppiumFixture - Input text element (doTextinput)'''
!|scenario|Tippe Text|text|in Element|element|ein.|
|doTextinput;|@element|@text|
```

#### TechnicalBindingTypeCollection.xml

The `TechnicalBindingTypeCollection.xml` looks like this:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<TechnicalBindingTypes xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" schemaVersion="1.1" xsi:noNamespaceSchemaLocation="../../org.testeditor.xmllibrary/resources/TechnicalBindingTypeCollection.xsd">

    <TechnicalBindingType id="startApp" name="App starten">
        <actionPart position="1" type="TEXT" value="Starte App."/>
    </TechnicalBindingType>

    <TechnicalBindingType id="stopApp" name="App stoppen">
        <actionPart position="1" type="TEXT" value="Stoppe App."/>
    </TechnicalBindingType>

    <TechnicalBindingType id="doClick" name="Antippen">
        <actionPart position="1" type="TEXT" value="Tippe Element"/>
        <actionPart position="2" type="ARGUMENT" id="element" />
        <actionPart position="3" type="TEXT" value="an." />
    </TechnicalBindingType>

    <TechnicalBindingType id="elementExists" name="Element existiert">
        <actionPart position="1" type="TEXT" value="Prüfe ob Element"/>
        <actionPart position="2" type="ARGUMENT" id="element" />
        <actionPart position="3" type="TEXT" value="existiert." />
    </TechnicalBindingType>

    <TechnicalBindingType id="doTextinput" name="Text eingeben">
        <actionPart position="1" type="TEXT" value="Tippe Text"/>
        <actionPart position="2" type="ARGUMENT" id="text" />
        <actionPart position="3" type="TEXT" value="in Element"/>
        <actionPart position="4" type="ARGUMENT" id="element" />
        <actionPart position="5" type="TEXT" value="ein."/>
    </TechnicalBindingType>

</TechnicalBindingTypes>
```

Each `TechnicalBindingType` is a rule to create and parse the tests. It has an id, a name and must contain at least one `actionPart`.

The `actionPart`s hava a position and a type. Depending on the type they should have an id or value or nothing if they are of the type `ACTION_NAME`.

#### AllActionGroups.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>

<ActionGroups xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:noNamespaceSchemaLocation="http://testeditor.org/xsd_schema/v_1_1/AllActionGroups.xsd"
    schemaVersion="1.1">

    <ActionGroup name="App">
        <action technicalBindingType="startApp" />
        <action technicalBindingType="stopApp" />
        <action technicalBindingType="doClick" />
        <action technicalBindingType="doTextinput" />
        <action technicalBindingType="elementExists" />
    </ActionGroup>

</ActionGroups>
```

These are the bindings to the `TechnicalBindingTypes` definitions, so they appear in the frontend.
