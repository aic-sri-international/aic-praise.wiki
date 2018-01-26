## Introduction
Currently, there are two executables for PRAiSE: a command-line utility, and a GUI demo:<br>
`com.sri.ai.praise.application.praise.commandline.PRAiSE` (command-line)<br>
`com.sri.ai.praise.application.praise.app.PRAiSE` (GUI)<br>
that can be launched via an executable jar file.

## Details
To update the demo the following steps need to be performed:<br>
* Ensure the latest versions of [aic-util](https://github.com/aic-sri-international/aic-util/wiki/Creating-A-Release) and [aic-expresso](https://github.com/aic-sri-international/aic-expresso/wiki/Creating-A-Release) have been properly deployed/released before attempting to package up the demo.
* From a clean aic-praise workspace, with no test failures, run the command:<br>
  `mvn package -DskipTests=true -DskipUnitTests=true`
* This will create two files named (in the `<workspace>/target` directory):<br>
    * `PRAiSE-<Current Version>-jar-with-dependencies.jar`
    * `PRAiSE-GUI-<Current Version>-jar-with-dependencies.jar`
* Rename thess files to:<br>
    * `praise.jar`
    * `praise-gui.jar`
* Signing the jar:
    * Ensure you have access to the `aic-ppaml.keystore` file and associated password before running:
    * `jarsigner -tsa http://timestamp.geotrust.com/tsa -keystore aic-ppaml.keystore praise.jar ppaml`
    * `jarsigner -tsa http://timestamp.geotrust.com/tsa -keystore aic-ppaml.keystore praise-gui.jar ppaml`
* Create a new release on the project's [Releases Tab](https://github.com/aic-sri-international/aic-praise/releases) including the binaries `praise.jar` and `praise-gui.jar`.
* Update the `praise.jar` and `praise-gui.jar` files on the `gh-pages` branch.