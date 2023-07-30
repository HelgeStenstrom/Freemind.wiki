# Some observations when reading the source files

I'm browsing the files of the project for the first time.

## .not_here files

There were some problems when I downloaded the project from GitHub, using GitHub Desktop. The problems relate to a couple of files: 

* accessories/plugins/MacChanges.java
* accessories/plugins/MacChanges.java.not_here
* accessories/plugins/MacChanges.xml
* accessories/plugins/MacChanges.xml.not_here

In my local repository, I have a change: accessories/plugins/MacChanges.java is removed. I'm not sure how it happened. The change is not committed, and it looks as if the file was identical to MacChanges.java.not_here.

## version.properties file

Local change that was not intentional: version.properties is removed (the change is not committed). This file is present in the remote branch on GitHub, but it's also ignored in the .gitignore file. Should it be removed from Git? 

## build.properties file

The file contains local file paths that are not relevant except for a couple of individuals.

I think the file should be ignored by .gitignore, and that we instead should have a template file with similar contents, that can be used to create a local file.

* It contains a path to a Kotlin plugin in IntelliJ. Does the project use Kotlin? I think the project should (as a goal) use Maven to build the code, and not have any dependencies to IntelliJ. It should be as easy to build the project using Eclipse or VS Code. (I'm using IntelliJ myself).


