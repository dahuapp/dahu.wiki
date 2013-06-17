##  DahuApp User Manual ##

### Installing DahuApp ###

Some setups are necessary, prior to utilisation. 
In this part, you will be explained how to install the application on your personnal computer, until its execution.

First of all, you will have to download the following git repository : [Dahu.git](https://github.com/dahuapp/Dahu.git). 

Our project is based on java-7-oracle virtual machine. That means that you will have to remove your previous java VM, and download and install this last one.

Using an Unix environment, you need to set the `JAVA_HOME` and `CLASSPATH` in your bashrc :

```bash
export CLASSPATH="$CLASSPATH:/usr/lib/jvm/java-7-oracle/jre/lib/jfxrt.jar"

export JAVA_HOME="/usr/lib/jvm/java-7-oracle" 
export JAVAFX_HOME="/usr/lib/jvm/java-7-oracle"
export JFXRT_HOME="/usr/lib/jvm/java-7-oracle"
```
 
Then, we use the Gradle automation to build our project. So as you could have understood it, you will have to install it if you wish to launch the application.

Finally, a simple `gradle run` in the repository will start the DahuApp application.


### Creating a new project / Loading a project ###

Once the appication has been launched, a project directory has to be chosen (one project per directory).
The whole application will be frozen until that directory has been specified. To do that, select the **_File_** dropdown menu. There, you will be able to create a **_New project_** or to **_Open project_** already existing and finally, to **_Exit_** the application.
Choosing to create a project or to open an existing one, you will have to write in a prompt, the absolute path of your project repository.

Unix users will have to write something like that : 
```bash
/home/my-computer/Documents/my-project
```
whereas Windows users, something like this :
```bash
C:/usr/my-computer/Documents/my-project
```
The application will create the appropriate repositories if they don't initially exist. 
Example, for Unix :
```bash
/home/my-computer/new-repository_1/new-repository_2/new-repository_3/my-project
```

### Taking screenshots ###

As soon as you have loaded a project repertory, you are able to **_Save_** the project in the **_File_** dropdown menu. Saving a project will register a _presentation.dahu_ file (that matches to the json file) even if you haven't taken any screenshot yet.
It is now possible to take screenshots through the capture mode. This will be done by a click on the **_Capture_** button that becomes red when capture mode is on. A simple press on `F7` keyboard will take a screenshot, as long as it will be activated. Simultaneously as you will be taking captures, you may watch the screens appear in the left part of the application. However, being in capture mode freezes the application, so that no buttons might be clicked.
Once you are finished with your captures, turn off the capture mode pressing the `Escape` keyboard or clicking again on **_Capture_** button.

Notice that saving your presentation at this point will create an "img" repository in your project repository. There, are stored the different screenshots taken before saving. The written format is _.png_.
Moreover, it will also modify the _presentation.dahu_ file : it now contains the information about the whole presentation.

### Organizing a presentation ###

Having a project with some screenshots, you may want to organize them.

First of all, notice that you can select a screenshot with your mouse cursor.
You can now replace a misplaced screenshot with the **_Up_** and **_Down_** arrows, knowing that it will only switch the upper or downer screenshot with the selected one. 
In the same way, you may set capture mode on and insert some new screenshots after the selected one. 
Click on the **_red bin_** button to delete the selected screenshot.

Then you can edit the mouse cursor on a current screenshot, on the right part of the application (currently being modified).

You may adapt the size of the screenshots that will appear in the viewer, using our **_Settings_** dropdown menu. The **_Output image size_** button affords the user to set either the width or the height or even both of the output images. A non completed field will have the concerned size automatically resized.

### Building the project ###

To make your presentation viewable, you will have to build your project : this part concerns the **_Generation_** dropdown menu.

The **_Clean and generate_** button aims to create a new repository _build_ in the one of the project. It contains all the necessary files and information to view the presentation : the images are copied in a new _img_ repository including the mouse cursor, and an HTML file named presentation.html contains an instance of a viewer.

The **_Clean build directory_** button removes that whole directory, once it has been created.

The **_Preview_** button launches the preview in the default browser, if the project has been successfully generated.

### Remarks ###

The **state bar** is the downest part of the application. It is used to show the state and informs the user when project are successfully built or changed. Don't forget to look at it !
