## Eclipse And GIT

We aim you to use eclipse with git plugin.. [[EGit|http://www.eclipse.org/egit/]] is installed in [[Eclipse Juno|http://www.eclipse.org/downloads/]] version by default, so it's very easy to use.
Can i work with another ide or git software? Sure! this is only a recomendation, or the way we use to do it.

These are the necessary steps to work with eclipse and egit:

1. **JDK**: You will need a JDK to compile project.. Installation of the JDK is out of this scope.  We are working with 1.6 minimum specification.  No tested yet with 1.7 (can you please?)

1. **Eclipse**:  Download the latest version from the [[eclipse web page|http://www.eclipse.org/downloads/]]. At the moment i'm writing this wiki the last version is [[Eclipse Juno|http://www.eclipse.org/downloads/]].
We encourage you to download the "Eclipse IDE for Java Developers" version.. but you can do whatever you want.
Decompress the binary and install it whatever you have all software.

1. **Workspace**: Launch eclipse and select workspace.  Our recommendation is to create a new workspace called messic.
Something like this:
> /home/myuser/develop/workspaces/messic
1. **Git repository**: Eclipse will open the workspace, and you need to clone the git repository.
Click on Window->Open Perspective->Other ... option.  You will open a list of available perspectives.
Select Git Repository Exploring
After that you have a new tree exploring where you can clone a Git repository.  Click on button "Clone a Git Repository and add the clone to this view"
The next window will ask you the name and location for the cloned repository.  Remember that you need to clone, make a full copy of the remote repository into your local disk.