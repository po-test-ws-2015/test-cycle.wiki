## Running Test Editor headless

```
$ java -jar PATH_TO_TESTEDITOR/plugins/org.eclipse.equinox.launcher_1.3.0.v20140415-2008.jar -application org.testeditor.core.headlesstestrunner -consoleLog ExecuteTest=PROJECT_NAME.TEST_SUITE_NAME -data HOME/.testeditor
```

Variable | Description | Sample
-------- | ----------- | ------
PATH_TO_TESTEDITOR | Path to your Test Editor installation | `C:/TestEditor`
PROJECT_NAME | Name of the Project to be tested | `DemoWebTests`
TEST_SUITE_NAME | Name of the Test Suite to be tested | `GoogleSucheSuite`
HOME | Your home path | `C:/Users/foo`
