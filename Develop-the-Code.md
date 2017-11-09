## Get Dirty! Test the Code! (For Developers)
### Set up the environment
You will learn how how the set up and Eclipse environment to get your hands into the code and test it. (The code has been developed under the Eclipse Mars and Eclipse Neon, as the base IDEs)
* Get the lastest Eclipse distribution, from https://www.eclipse.org/
_Note: Make sure you have the latest version of JAVA (Java 7 for Eclipse Mars o Java 8 for Eclipse Neon)_
* The main plugin you need to install is the PyDev plugin for Eclipse. You have to install it via the Install Software wizard from Eclipse (check the [PyDev site for details](http://www.pydev.org/manual_101_install.html))

### Import project into workspace
The first thing to do when starting Eclipse is to indicate the workspace, where your projects are located. 
* If is the first time you us Eclipse, it indicates one by default that you can change it the folder you prefer.
* If is not the first time, just select which workspace you will work.
* Within the project navigator (_Window> Show View> Navigator_, or _Window> Show View> Other> General> Navigator_), right click and select the option **Import...> Existing Project** into the workspace.
* Select the root directory where the your Github folder is located
_Note: This creates in internal index into Eclipse, which points the location of your project_

### Create configuration and Running the code
* The main scripts of the project are located in the package **scripts** within the **src** folder.
You need to set up an application configuration to launch any script or code you want to test
* Select **Run> Run Configurations...**
* On the list on the left, you have to select the type of application you want to create
* Right click on **Python Run> New**
* Select the _Main _tab and add the required information:
  * **Project Name**
  * **Main Module** (It corresponds to the script which contains the main clause in it)
* Select the _Arguments_ tab and add the _Program Arguments_ (inputs to your script). 
  * Each line with the Program arguments correspond to an input