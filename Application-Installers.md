Integration with auto update Omaha is independent of programming language.  
Any project can auto update even text files. All that you need is make a correct installer.

# Mandatory requirement for update application:  
* you need to create the registry key:

  ## perMachine installation:  
  **path:**  `HKLM\Software\<Company>\Update\Clients\<App GUID>`  
  **key:** `pv`  
  **value:** `<Version (ex 0.0.0.0)>`

  ---

  ## perUser installation:  
  **path:**  `HKCU\Software\<Company>\Update\Clients\<App GUID>`  
  **key:** `pv`  
  **value:** `<Version (ex 0.0.0.0)>`

  ---

  ## Some examples:
  Let's see how to create installation for simple text file.  
  **Text file:**`"Test_text.txt"`  
  **Text content:**`"Version 1.0.0.0"`

  * [InnoSetup](https://github.com/Crystalnix/omaha/wiki/InnoSetup-Example)
  * [NSIS](https://github.com/Crystalnix/omaha/wiki/NSIS-Example)
  * [WiX Toolset](https://github.com/Crystalnix/omaha/wiki/WiX-Example)