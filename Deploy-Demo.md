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
    * Create the keystore (from the command line):
        * `keytool -genkey -keystore c:/temp/aicpraise.keystore -alias aicpraise`
        * `> Enter keystore password: <Enter an appropriate password>`
        * `> Re-enter new password: <Same password>`
        * `> What is your first and last name?`
            * `[Unknown]: <Your Name>`
        * `> What is the name of your organizational unit?`
            * `[Unknown]: AIC-PRAiSE Open Source Project`
        * `> What is the name of your organization?`
            * `[Unknown]: AIC-PRAiSE Open Source Project`
        * `> What is the name of your City or Locality?`
            * `[Unknown]: Menlo Park`
        * `> What is the name of your State or Province?`
            * `[Unknown]: California`
        * `> What is the two-letter country code for this unit?`
            * `[Unknown]: US`
        * `> ...`
           * `[no]: yes`
    * Sign the Jar: 
        * `jarsigner -keystore c:/temp/aicpraise.keystore aic-praise-sgsolver-demo-app.jar aicpraise`
* On the project's [Releases Tab](https://github.com/aic-sri-international/aic-praise/releases), `Draft a new release` and include the signed jar as a binary. Tag the release as `<yyyymmdd>_latest_sgsolver_demo_app`. 
* Remove any old releases. 
* Update the `aic-praise-sgsolver-demo-app.jar` on the `gh-pages` branch.