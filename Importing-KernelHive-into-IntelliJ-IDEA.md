If there is a need to use IntelliJ IDEA with KH project, follow this guide on how to import it.
Open IntelliJ IDEA and go to `File -> New -> Project from Existing Sources`. A new window will pop up - select KH's `src` directory and click `OK`.

![IntelliJ directory selection](http://i.imgur.com/b9KxcnQ.jpg)

In the next window, tick `Import project from external model`, select Maven and proceed with `Next`.

![IntelliJ project model selection](http://i.imgur.com/89HwUbN.jpg)

Next, set the settings as in the screenshot below (basically, leave default settings - just tick `Import Maven projects automatically`, to load all KH subprojects automatically).

![IntelliJ project settings](http://i.imgur.com/JQQQBdX.jpg)

Then, select `pl.gda.pg.eti.kernelhive:KernelHive:1.0-SNAPSHOT` and proceed with `Next`.

![IntelliJ Maven project selection](http://i.imgur.com/hdf1uMZ.jpg)

Afterwards, select __JDK 1.8__ location (usually under `/usr/lib/jvm`) - OpenJDK or Oracle JDK.

![IntelliJ JDK location](http://i.imgur.com/UAPUmin.jpg)

Then, in the next window leave default values and proceed.

![IntelliJ project name and location](http://i.imgur.com/IIsExg0.jpg)

IntelliJ main window should appear at this step. It may take some time to completely load the project - index files, load them, download and install Maven plugins, etc.

![IntelliJ project loading](http://i.imgur.com/7rvTX7S.jpg)

After completion of loading, you should see loaded Maven Projects with goals and complete file structure in Project window. KH is ready to be used along with IntelliJ now.

![IntelliJ loaded KernelHive](http://i.imgur.com/AWolNxA.jpg)

