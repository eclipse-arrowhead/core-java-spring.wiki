### Prerequisites

Make sure you have 
* existing Eclipse Foundation Account,
* the Eclipse Contributor Agreement signed,
* your local Git client properly configured.

[Learn more](https://github.com/eclipse-arrowhead/core-java-spring/wiki/Eclipse-Contributor-Agreement)

### Way of contributing

1) **Fork (and not clone) the project repository.**
   - [Working with forks](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks)
2) **Create a new branch in your fork and from the `development` branch for your contribution.**  
   _(Creating and pushing new branches within a cloned repository is allowed only for official [Committers](https://projects.eclipse.org/projects/iot.arrowhead/who))_
3) **Take care of coding clean!**
   - [Clean coding in Java](https://www.baeldung.com/java-clean-code)
   - [A short summary of Java coding best practices](https://rhamedy.medium.com/a-short-summary-of-java-coding-best-practices-31283d0167d3)
4) **Make sure you have a working contribution**
   - Write unit tests
   - Run several test scenario
5) **Make sure you are not using restricted third party library**
   - Build the project with `mvn clean install -P license-check -DskipTests`. After the project build has been finished, you will find a summary about the used libraries in the `\target\dash\summary` file. Look for your newly added libraries and make sure they are not restricted. 
6) **Synchronize the `development` branch in your fork and merge it into your contribution branch** 
7) **Rise a Pull Request from your fork to the `development` branch of the original project repository.**
   - [Creating a pull request from a fork](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork)
8) **Wait for the review.**
   - Pull requests with ECA issue, merge conflict, unit test issues or running issues will be closed without review
9) **Deal with the requested fixes if any.**
10) **When your Pull Request is approved, then it will be merged by a committer and will be contained by the coming release**