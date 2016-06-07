## Introduction
Currently, there is a single Demo Application:<br>
`com.sri.ai.praise.sgsolver.demo.SGSolverDemoApp`<br>
that can be launched via an executable jar file. 

## Details
To update the demo the following steps need to be performed:<br>
* Ensure the latest versions of [aic-util](https://github.com/aic-sri-international/aic-util/wiki/Creating-A-Release) and [aic-expresso](https://github.com/aic-sri-international/aic-expresso/wiki/Creating-A-Release) have been properly deployed/released before attempting to package up the demo.
* From a clean aic-praise workspace, with no test failures, run the command:<br>
  `mvn package -DskipTests=true -DskipUnitTests=true`
* This will create a file named (in the `<workspace>/target` directory):<br>
  `aic-praise-<Current Version>-jar-with-dependencies.jar`
* Rename this file to:<br>
  `aic-praise-sgsolver-demo-app.jar`
* Signing the jar:
    * Ensure you have access to the `aic-ppaml.keystore` file and associated password before running:
    * `jarsigner -tsa http://timestamp.geotrust.com/tsa -keystore aic-ppaml.keystore aic-praise-sgsolver-demo-app.jar ppaml`
* On the project's [Releases Tab](https://github.com/aic-sri-international/aic-praise/releases), `Draft a new release` and include the signed jar as a binary. Tag the release as `<yyyymmdd>_latest_sgsolver_demo_app`. 
* Remove any old releases. 
* Update the `aic-praise-sgsolver-demo-app.jar` on the `gh-pages` branch.