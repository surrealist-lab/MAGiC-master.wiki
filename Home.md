

## INSTALLATION

(The operating system must be Windows 7 or higher!!)
Installation steps are as follows: 
* install .net framework 4.6 (that can be found [here](https://www.microsoft.com/en-us/download/details.aspx?id=48130))
* install the 64-bit Visual C++ redistributable package, (it can be found [here](https://www.microsoft.com/en-us/download/details.aspx?id=48145)).
* install JAVA SE JDK/JRE 5 or newer (that can be found [here](http://www.oracle.com/technetwork/java/javase/downloads/index.html))
* 64 bit version of OpenFace framework requires more than 4GB RAM. Following options are available for the installation:
     1. if you are running 4 GB or less RAM in your system, download and install
       * [32-bit MAGiC](https://github.com/surrealist-lab/MAGiC-master/releases/download/v1.0/MAGiC_0.1_x86_fe_x32.rar) or [64-bit MAGiC](https://github.com/surrealist-lab/MAGiC-master/releases/download/v1.0/MAGiC_0.1_x64_fe_x32.rar)
     2. Else, download and install
       * [32-bit MAGiC](https://github.com/surrealist-lab/MAGiC-master/releases/download/v1.0/MAGiC_0.1_x86_fe_x64.rar) or [64-bit MAGiC](https://github.com/surrealist-lab/MAGiC-master/releases/download/v1.0/MAGiC_0.1_x64_fe_x64.rar)



## Troubleshooting
* It takes a long time to install .Net Framework.  However, if the installation hangs, make sure that there is no pending critical windows updates, and if there exists a firewall in your system, ensure that it does not block installation.
* Check whether the system satisfies the requirements of [OpenFace](https://github.com/TadasBaltrusaitis/OpenFace/wiki/Windows-Installation)
* Check whether the system satisfies the requirements of [Sphinx4](https://drive.google.com/open?id=0B-DfZx3YFEzgVmo2Ty1vWG1CQUU)
 * check whether JAVA_HOME is defined:
     1. Right click on the "My Computer" icon
     2. On the menu, click on "Properties"
     3. Click the "Advanced" tab
     4. Select "Environment Variables"
     5. Click "New" on the "User variables for ...." box
     6. On "Variable Name", type "JAVA_HOME"
     7. On "Variable Value", type "c:\Program Files\Java\jdk1.5.0_04"

**Note:** x64 version run faster, however to run 64 bit application, system should support more than 4G Ram.



