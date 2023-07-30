# Some observations when reading the source files

I'm browsing the files of the project for the first time.

## `.not_here` files

There were some problems when I downloaded the project from GitHub, using GitHub Desktop. The problems relate to a couple of files: 

* accessories/plugins/MacChanges.java
* accessories/plugins/MacChanges.java.not_here
* accessories/plugins/MacChanges.xml
* accessories/plugins/MacChanges.xml.not_here

In my local repository, I have a change: accessories/plugins/MacChanges.java is removed. I'm not sure how it happened. The change is not committed, and it looks as if the file was identical to MacChanges.java.not_here.

## `version.properties` file

Local change that was not intentional: version.properties is removed (the change is not committed). This file is present in the remote branch on GitHub, but it's also ignored in the .gitignore file. Should it be removed from Git? 

## `build.properties` file

The file contains local file paths that are not relevant except for a couple of individuals.

I think the file should be ignored by .gitignore, and that we instead should have a template file with similar contents, that can be used to create a local file.

* It contains a path to a Kotlin plugin in IntelliJ. Does the project use Kotlin? I think the project should (as a goal) use Maven to build the code, and not have any dependencies to IntelliJ. It should be as easy to build the project using Eclipse or VS Code. (I'm using IntelliJ myself).

* It contains a path to an individual developer's maven repository. But I can't see that the project is using Maven (yet). This kind of explicit path should not be needed inside the repository.

* It has a link to a Java JDK installation. The Java version is 1.8. 

* It has a link to IntelliJ installation on Mac.

The file should probably be removed.

## file `build.xml`

I assume this is the configuration file for Ant. This file should eventually be replaced by the corresponding file for maven (pom.xml).

There are also numerous other xml files that likely are used for Ant. Look, for example, in accessories/plugins. 

I haven't found any schema declaration in the files, so it's hard to say what they represent before I understand the project better.

## Git log

In the Freemind 2.0 repository, the Git history from the parent project is lost. (Maybe because that project wasn't a Git project?) The majority of files are from the first commit, by Derek Provance, on 2016-04-10. I would therefore prefer to start from the FreeMind 1.1.0 sources, and incorporate changes from this repository, as needed.

# Original project and Freemind 2.0 project

None of them have active development. The Freemind 2.0 project is more dead than the original project.

## Development tools

The original authors seems to be using Eclipse. There is evidence in the .gitignore file.
Dered Provance used IntelliJ, also as evidenced by the .gitignore file.

Both used Ant.

## Java version

Original project, the version 1.1.0 branch, uses Java 11. Freemind 2.0 uses Java 1.8.

There is evidence that Freemind 2.0 maintainer may be aware of Freemind 1.1.0, as seen in a comment in build.xml. Or maybe that comment was from the original authors, anticipating version 1.1. Or maybe Freemind 2.0 is really cloned from Freemind 1.1?

