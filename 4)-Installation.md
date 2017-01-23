## For end-users

Windows binaries can be found here:

32-bit https://github.com/TadasBaltrusaitis/OpenFace/releases/download/OpenFace_v0.2.3/OpenFace_0.2.3_win_x86.zip
64-bit https://github.com/TadasBaltrusaitis/OpenFace/releases/download/OpenFace_v0.2.3/OpenFace_0.2.3_win_x64.zip

to work with the binaries, you need to: 
* install .net framework 4.6 (It will be automatically installed, if not already installed)
* install the 64-bit Visual C++ redistributable package, (it can be found under zip files).
* install JAVA SE JDK 5 or better (that can be found [here](http://www.oracle.com/technetwork/java/javase/downloads/index.html))
  * define JAVA_HOME:<br\>
     1. Right click on the "My Computer" icon
     2. On the menu, click on "Properties"
     3. Click the "Advanced" tab
     4. Select "Environment Variables"
     5. Click "New" on the "User variables for ...." box
     6. On "Variable Name", type "JAVA_HOME"
     7. On "Variable Value", type "c:\Program Files\Java\jdk1.5.0_04"

**If you encounter any problems:**
* It takes a long time to install .Net Framework.  However, if the installation hangs, make sure that there is no pending critical windows updates, and if there exists a firewall in your system, ensure that it does not block installation.
* Check whether the system satisfies the requirements of [OpenFace](https://github.com/TadasBaltrusaitis/OpenFace/wiki/Windows-Installation)
* Check whether the system satisfies the requirements of [Sphinx4](https://drive.google.com/open?id=0B-DfZx3YFEzgVmo2Ty1vWG1CQUU)

**Note:** x64 version run faster, however to run 64 bit application, system should support more than 4G Ram.

## For developers
(Code was tested on Windows 7/8/10)

* install VS2015 or better
* install the 64-bit Visual C++ redistributable package, (it can be found [here](https://www.microsoft.com/en-us/download/details.aspx?id=48145)).
* install JAVA SE JDK 5 or better (that can be found [here](http://www.oracle.com/technetwork/java/javase/downloads/index.html))
  * define JAVA_HOME:<br\>
     1. Right click on the "My Computer" icon
     2. On the menu, click on "Properties"
     3. Click the "Advanced" tab
     4. Select "Environment Variables"
     5. Click "New" on the "User variables for ...." box
     6. On "Variable Name", type "JAVA_HOME"
     7. On "Variable Value", type "c:\Program Files\Java\jdk1.5.0_04"
* download source code from [here](https://github.com/ulkursln/MAGiC)
* download dependent files (lib) form [here](https://drive.google.com/open?id=0B-DfZx3YFEzgNDZGRW1SS3dUamM),copy them under aoi_analysis/OpenFaceFiles folder and change their _Copy to Output Directory_ property to "Copy always"
* download dependent file (jar) form [here](https://drive.google.com/open?id=0B-DfZx3YFEzgNVdyOWhjZHVtQU0),copy it under speech_analysis/Sphinx4Files folder and change its _Copy to Output Directory_ property to "Copy always"
* compile the code

