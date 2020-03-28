(This is a note to self.)

## Tasks

1. Update Copyright end year in all files
2. Make a list of changes - check the milestone in github
2. Release jar to Maven Central (See Below)
3. Update `readme.md` with new current version number
4. Push new JavaDoc to gh-pages branch

## Maven Release Process

This guide documents how to create a release of `javaparser` on [The Central Repository](https://search.maven.org/search?q=g:com.github.javaparser) ([old coordinates](https://search.maven.org/search?q=g:com.google.code.javaparser)).

### Prerequisites
1. You must be part of [the Javaparser bintray team](https://bintray.com/javaparser/JavaParser) 
   - Click the link, login, then request access
2. You must have done what the "set me up" button says on the team page 
   - "Set Me Up" -> "Uploading" (visible only after logging in) -> "Deploying with Maven"
     - Setup your copy of `~/.m2/settings.xml` with your username and bintray api key
     - The `<distributionManagement>` section should already be in the main `pom.xml`
3. You must be confirmed by [Sonatype](https://issues.sonatype.org/browse/OSSRH) via an application to upload artifacts to the appropriate coordinates. 
   - See the guidelines [here](https://central.sonatype.org/pages/ossrh-guide.html). 
   - You can see an example application for this project under https://issues.sonatype.org/browse/OSSRH-5465. 
   - In our case we use always the following criteria (also found in the `<distributionManagement>` tag of `pom.xml`): 
     * Group Id: `com.github.javaparser`
     * Project URL: `https://github.com/javaparser/javaparser`
     * SCM url: `https://github.com/javaparser/javaparser.git`
4. You must have commit access to the JavaParser repo
   - This is in order to be able to push tags during the release cycle (specifically, during the `release:prepare` phase


_Note: In the future (perhaps v4?) we may switch to using the group id `org.javaparser` per https://issues.sonatype.org/browse/OSSRH-13194_

### Stage a Release
Before staging a release, you should be confident that the release will be in good working order. 
  - This can be achieved by running the test suite using `mvn -e clean test`. 
  - Alternatively, the test suite will run as part of the `release:prepare` phase.

#### First you need to prepare a release before uploading any artifact:
```
$ mvn -e release:clean
$ mvn -e release:prepare
```
You will be asked how the release version should be named and what name should be used to create a new tag.

Optionally, you may use `mvn -e --batch-mode release:prepare` to use the default version numbers.

**Note:** As part of the `release:prepare` phase, a new git tag will be created and pushed to the default remote repository. 

#### Then stage the release:
```
$ mvn release:perform
```
- Maven will checkout the tag you just prepared before. 
- It will build and deploy the project to Bintray.

On Bintray you can find a button to send the release to Maven Central.

### Something unclear?
Read the [Usage Guide](https://central.sonatype.org/pages/ossrh-guide.html) in detail, because everything important is described in detail there.