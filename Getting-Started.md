### Assumptions

        Getting started with the MD iMap basic viewer template is easy.  Here will be described steps to access the code and start working with it using a commercially available Javascript IDE called Webstorm.  A 30 day trial version is available for free.  The are two baseline assumptions in making these suggestions: 
*      	Using Microsoft Windows 7 operating system. <br>
*      	Fully installed Google Chrome web browser. <br>

### GitHub Setup

       <p> To be able to fork and download the codebase, you will be required to [Create a GitHub Account](https://github.com/users).  At this time the code is open source and freely accessible to anyone for download. Simply downloading the code files will give you access to the full directory for standing up your own project locally.  Additional steps need to be taken to use the full features and worklfows availabe in GitHub. To keep your personal code repository "linked" with the master codebase you must be made a collaborator by contacting the git hub code steward at mdgio@maryland.gov.  As a collaborator you will be given access to forking the code and receiving code updates, bug fixes, and breaking changes from the master branch, as well as allowing your extensions and custom modules to be pushed back to the main code. </p>
  
<p>GitHub offers flexibility and tools for managing a versioned code base.  Please find more details of these features in the [Resources for Git Hub](https://github.com/mdgio/iMap/wiki/Resources) section.  Because most of GitHub's functionality relies on command line script, it is recommended that you download the [GitHub Windows Client](http://windows.github.com/) for a simple user interface for managing and syncing your code.</p>

<b>Forking</b> <br>
<p>     Once you have been granted access as a collaborator, you will be able to fork the code from Master Branch. In the upper left of the mdgio/Master page, you will see the "Fork" button.  Press this and a personal repository of the code will be created in your user account on the Git Server.  You can then use the "Clone in Windows" button or the GitHub Windows Client to clone the repository on your local machine.  This local repository is where you will actively develop your customized application.  Use the Windows Client to sync and push changes back to the Server repository when the code is stable. </p>

### IIS

<p>        To run the application from the local code repository, Internet Information Services (IIS) will need to be configured on your machine.  By default, IIS is not installed on Windows 7.  Please follow the steps to install IIS in Windows:</p>

<b>Install</b> <br>
1. Click Start and then click Control Panel. <br>
2. In Control Panel, click Programs and then click Turn Windows features on or off. <br>
3. In the Windows Features dialog box, click Internet Information Services and then click OK. <br>

<b>Create Application</b> <br>

1. Open IIS by serching in the Start Menu and clicking on "Internet Information Services"
2. Open the "Default Website" node in the left tree view. 
3. Right Click on Default Website and select "Create Application"
4. Configure the Application.  Give it the name "iMap" and navigate to the directory of the basicviewer code.
5. Click OK.
![IIS Application Setup](http://staging.geodata.doit.maryland.gov/Documents/Images/1-IIS%20Setup.png)
The application has now been set up in IIS and you should be able to view it in a web browser at http://localhost/iMap

### JetBrains WebStorm IDE

WebStorm is a robust and economical Javascript IDE.  A 30 day free trial is available.  It offers a number of different functionalities that aid in working with the iMap codebase, including IntelliSense and full debugging features for Google Chrome and Mozilla Firefox.

*       [Install](http://www.jetbrains.com/webstorm/)
* 	[Project Setup](https://github.com/mdgio/iMap/wiki/Project-Setup-in-WebStorm) <br>
* 	[Debug](https://github.com/mdgio/iMap/wiki/WebStorm-IDE-Debugging)<br>



***
