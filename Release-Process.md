### Release Process

* Hand edit version in pom.xml
* Hand edit version in README.md
* Hand edit version in demo/pom.xml (2 places)
* Commit/push to GitHub
* `mvn clean deploy -Prelease`
* Go to https://oss.sonatype.org/#stagingRepositories
  * Select the staging artifact and "close" it
  * Select the staging artifact and "release" it
* Verify it appears in Maven central
* Use GitHub web site to create a release tag with release notes
* Set versions to next snapshot and commit/push again

### References

http://central.sonatype.org/pages/ossrh-guide.html#deployment

http://central.sonatype.org/pages/apache-maven.html
