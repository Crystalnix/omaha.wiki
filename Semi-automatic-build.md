
* [Download]() OmahaEnvironmentSetup.exe.

* Run it.  
It assists to you to prepare the environment.   
It installs all tools, get the Omaha,  breakpad, and googletest source code and set all variables.  
[Read Microsoft Visual Studio 2015 instruction](https://github.com/Crystalnix/omaha/wiki/Visual-Studio-Instruction)  
**It reboots your system after install**

* In file `build_omaha.bat` **check**  
  ```
  :: Directory where Python (python.exe) is installed.  
  set OMAHA_PYTHON_DIR=C:\Python24
  ```
* Run as administrator   
`build_omaha.bat`