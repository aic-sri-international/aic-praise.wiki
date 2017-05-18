## Setup Required for doing a Release
1. If you have not done so already, ensure you can deploy to the Maven Central repository from your workspace. See  [Deploying via Nexus Guide](http://central.sonatype.org/pages/ossrh-guide.html) for details.

## Preparing the Release
1. Checkout the latest version of aic-praise into a clean workspace.
2. Ensure all tests pass and there are no compiler warnings.
3. Ensure the version number in the pom.xml file is updated appropriately.
4. Commit and Push any changes to GitHub.

## Publish the Release
1. Run the following command from your aic-praise workspace directory:<br>
   `mvn -P sonatype-oss-release deploy -DskipTests=true`<br>
   _Note_: the `-DskipTests` is used to bypass running the integration/stress tests.<br>
   _Note_: if you would also like to skip the unit tests (not recommended) add the flag `-DskipUnitTests=true`, e.g.:<br>
   `mvn -P sonatype-oss-release deploy -DskipTests=true -DskipUnitTests=true`
2. Close the Staged artifacts and then Release them to the Maven Central Repository, by following Releasing to Central section from [the guide for deploying via Nexus](http://central.sonatype.org/pages/ossrh-guide.html) from the [Nexus Server](https://oss.sonatype.org/).
3. Tag the release under Git.
4. Ensure the Wiki Pages relating to usage are updated to take into account any changes to the APIs.
5. [[Deploy an updated demo application|Deploy Demo]] if necessary.

## Useful Resources
* [Sonatype/Nexus Open Source Repository](https://oss.sonatype.org/)
* [The Maven Central Repository](http://search.maven.org/)
* [The Complete Maven Reference](http://www.sonatype.com/books/mvnref-book/reference/public-book.html)