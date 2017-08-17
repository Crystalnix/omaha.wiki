Integration with auto update Omaha is independent of programming language.  
Any project can auto update even text files. All that you need is make a correct installer.

# 3 mandatory requirement for update application:  
1) You need to create the registry key:

  * perMachine installation:  
  **path:**  `HKLM\Software\<Company>\Update\Clients\<App GUID>`  
  **key:** `pv`  
  **value:** `<Version (ex 0.0.0.0)>`

  * perUser installation:  
  **path:**  `HKCU\Software\<Company>\Update\Clients\<App GUID>`  
  **key:** `pv`  
  **value:** `<Version (ex 0.0.0.0)>`

2) You need to use `silent` installers.  
InnoSetup example shows you what will happen if you will use installers with GUI.

3) You need to stop application before you can update it because installers can't replace files which are executed.

## Some examples:

* [InnoSetup](https://github.com/Crystalnix/omaha/wiki/InnoSetup-Example)
* [NSIS](https://github.com/Crystalnix/omaha/wiki/NSIS-Example)
* [WiX Toolset](https://github.com/Crystalnix/omaha/wiki/WiX-Example)