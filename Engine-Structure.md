## Internal Structure of the Project (For Developers)
* **ROOT> config/**  
Contains a set of .properties file which have compiler configuration and the location of resources (location of Modelica files and user-defined Modelica libraries)  
* **ROOT> db/simulation**  
The engine has the option to export the simulation results into HDF file formats. Those files are stored within this folder  
* **ROOT> lib/**  
Store all the third external packages on libraries are used in the project _(this folder is mainly to store the external resources, because any installation of en external python package is locate under the Python installation folder, and detected by the Python interpreter when debugging or running an application)_  
* **ROOT> model/**  
Store the Modelica models used by the Engine  
* **ROOT> dist/**  
Contains the installation files and required packages for the installation of the project  
* **ROOT> res/**  
Stores simulation result files produced by any of the Modelica compilers. And any other file_ (such as external script from an external tool)_  
* **ROOT> src/**  
Packages with the code of the engine  
* **ROOT> src/ config/**  
Classes to handle the different configuration properties available  
* **ROOT> src/ engines/**  
Python classes with attributes and functions to handle the Modleica compilers supported. At this stage the engine supports  
1. _Dymola Compiler (Tested)_  
2. _Open Modelica Compiler (Tested)_  
3. _JModelica compilers (To be tested)_  
* **ROOT> src/ inout/**  
Package containing the interfaces for reading or writing data to external formats  
* **ROOT> src/ scripts/**  
Main python scripts, with command line methods to execute the different Modelica compilers supported by the project  
* **ROOT> src/ utilsmee/**  
Additional classes with additional functions and methods utilities  