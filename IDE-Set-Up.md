# Eclipse

1. Install the (latest) J2EE version of Eclipse 
    * https://www.eclipse.org/downloads/packages/release/2019-03/r/eclipse-ide-enterprise-java-developers
1. Import the cloned repo into Eclipse
1. Import projects from the repo.
1. Apply maven user setings Preferences->Maven->User Settings and set Global Settings to eng-aisp/aisp-core/aisp-core-client/maven_settings.xml
1. If working with any of the server projects, then install Tomcat 8 in your local file system and make sure Eclipse knows about it
    * Download from https://tomcat.apache.org/download-90.cgi
    * Window->Preferences->Servers->Runtime Environments...Add and point to the directory where you unzipped the download.
1. If using Eclipse on Windows, you **must** configure Eclipse and git for Unix-style newlines.  No need to perform the Window Credentials piece if using ssh keys.
    * See https://github.ibm.com/DevOpsResearch/lab-git-magic-made-simple/wiki/BestPractices
1. If using ssh keys on github, you need to tell Eclipse where your private key is.  In eclipse, use Windows->Preferences->General->Network->SSH to set the location. See [this](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/) if you need help setting up ssh keys.
1.  When you first checkout these projects, you may get errors on the projects inside Eclipse.  This can usually be fixed by right clicking on the project and selecting WebContent->Validate.
1. Finally if you're new to Git and Eclipse, these videos might be useful
    * [Git Overview](https://www.youtube.com/watch?v=C0bFLGJqnI8): Introduction to basic parts of working with Git in Eclipse.  
    * [Create Git Repository](https://www.youtube.com/watch?v=r5C6yXNaSGo): Check-in an existing project into a new Git repository on GitHub. 
    * [Checkout from Git](https://www.youtube.com/watch?v=V42r5REJx-M): Check-out an existing project from a Git repository onto your local computer.   
    * [Changes in Branches](https://www.youtube.com/watch?v=rblGZRWqFVI): The standard workflow of making changes in topic branches, merging, and pushing.  
    * [Pushing changes](https://www.youtube.com/watch?v=qhd3HB6-1K8&feature=youtu.be) between repositories with EGit. 
    * [Merging](https://www.youtube.com/watch?v=KfeqnernMmE) using eGit. 

# IntelliJ
1. Install gradle using command `brew install gradle`
2. In IntelliJ set the gradle location to `$GRADLE_HOME/1.6/libexec`