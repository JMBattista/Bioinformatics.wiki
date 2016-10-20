# General
This project can be setup and configured on any OS. You will need to have gradle, git and java 8 installed for it to work.

## Getting the Code
With git installed you can download the code using

```shell
git clone --depth=5 https://github.com/JMBattista/Bioinformatics.git
```

## Building the Code 
With gradle installed you can build the source code using
```shell
gradle build
```

## Testing the Code
With gradle installed you can build the code using
```shell
gradle test
```

# IDE
An IDE is not required and all build actions can be performed using Gradle. 

## IntelliJ
Version: 2016.2

Quirks with IntelliJ
* Will sometimes unregister lombok jar, alt+enter followed by add lombok jar to classpath will fix

### Setup
1. Create New Java Project in the BioInformatics directory
2. Install the Scala and Lombok plugins.
3. Configure Gradle Home in Settings
4. Open the Project Structure dialog
5. Modify Project Settings
    1. Ensure the Project is set to an Java 1.8 SDK or higher
    2. Ensure the Project is set to Language level 8 or higher
6. Remove the Default Bioinformatics Module
7. Add the Modules you want to use
    1. Click the plus sign
    2. Import Module
    3. Select one of the build.gradle files
    4. Enable Auto-import
    5. Disable separate module per source tree
    6. Next
    7. Select the modules you want included
8. Make sure the directories are correctly labeled
    1. src\main\java should be source
    2. src\test\java and src\test\scala should be tests
    3. resources directories should be resources
    4. build and target should be excluded
9. Configure Unit Tests
    1. Use JUnit
    2. Use Pattern type 
    3. ^(?!.*IntegrationTest).*$ 
    4. In Whole Project
10. Configure Integration Tests
    1. Use JUnit
    2. Use Pattern type
    3. .*IntegrationTest.*$
    4. In Whole Project
    5. Set Working directory to <ROOT>\sequence (the root of the sequence module on your disk).
11. Configure All Tests
    1. Use JUnit
    2. Use Pattern type
    3. .*Test.*$
    4. In Whole Project
    5. Set Working directory to <ROOT>\sequence (the root of hte sequence module on your disk).

