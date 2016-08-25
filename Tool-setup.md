# 1-Team project build instructions

## Pre-Requisites

### JDK
* Download JDK JDK 1.7.0_x latest version from <a href="http://www.oracle.com" target="_blank">here</a>
* Install JDK 1.7.0_x latest version to **JDK_HOME** folder, i.e c:\jdk1.7.0_51 or $HOME/jdk1.7.0_51
* Add new environment variable **JAVA_HOME** pointing to JDK_HOME created above
* Update PATH environment variable to include **JAVA_HOME/bin**
* Please check <a href="https://www.youtube.com/watch?v=Wp6uS7CmivE" target="_blank">here</a> if you have any trouble in setting up java on your machine

### Gradle
* Download gradle 1.10 or latest 1.x from <a href="http://www.gradle.org/" target="_blank">here</a>
* Unzip/install gradle to **GRADLE_HOME** folder, i.e c:\gradle-1.10 or $HOME/gradle-1.10
* Add new environment variable **GRADLE_HOME** pointing to GRADLE_HOME created above
* Update PATH environment variable to include **GRADLE_HOME/bin**
* Create a new folder any where called **gradle-repo**, i.e c:\gradle-repo or $HOME/gradle-repo
* Add new environment variable **GRADLE_USER_HOME** pointing to GRADLE_USER_HOME created above
* Please follow <a href="https://www.youtube.com/watch?v=joc8A2mKb7g" target="_blank">here</a>

### Eclipse
* Download eclipse insatller and install **eclispse for JEE developer** from <a href="https://www.eclipse.org/downloads/" target="_blank">here</a>

### Tomcat
* Download tomcat 7.x latest version from <a href="http://tomcat.apache.org/" target="_blank">here</a>
* Unzip tomcat to a foler.

###Eclipse and tomcat integration
*Please follow this tutorial to set up tomcat in eclipse <a href="https://www.youtube.com/watch?v=h4-mIYDsaVk" target="_blank">here</a>

## Environment
* Make sure environment variables JAVA_HOME, GRADLE_HOME and GRADLE_USER_HOME are set
* Make sure JAVA_HOME/bin and GRADLE_HOME/bin are in the PATH environment variable
*Please make sure you check them by giving respective **java** and **gradle -v** command. The output will let know if your installation is wrong by any chance.

## View
* Follow Git setup [instructions](Git-Setup)
* Clone git project from github, this is a one time activity
* Change directory to some folder, i.e c:\views\github\
* Issue command **https://github.com/YogeshNaikZionTech/Charity.git**
* New view with folder **charity** will be created
##Make sure you create a new local branch before proceeding to next step by issuing the following command
*git checkout [yourbranchnamewithoutbrackets]
* Once we start developing branch name can be a feature,bug,improvement or a functionality.


## Build instructions
* Open a command window or terminal
* Change directory to charity view folder, i.e c:\views\github\charity
* Issue command **gradle clean build cleanEclipse eclipse**
* This should build the projects using gradle and produce the eclipse projects as part of build it runs the JUnit tests
* After build, launch eclipse and file->import->general->existing project to workspace and slect the projects at root, i.e c:\views\github\charity 
* Once the import is done you shoud get charity project on to you eclipse project explorer
* charity



 