Omaha client can update any applications and even text files; it just requires a right installer.

## Requirements for the application installer to be used with Omaha client:  
1) It must to set up one of the following registry keys:

  * if you install an application for a machine:  
  **path:**  `HKLM\Software\{OmahaCompanyName}\Update\Clients\{GUID}`  
  **key:** `pv`  
  **value:** `<Version (ex 0.0.0.0)>`

  * if you install an application for a particular user:  
  **path:**  `HKCU\Software\{OmahaCompanyName}\Update\Clients\{GUID}`  
  **key:** `pv`  
  **value:** `<Version (ex 0.0.0.0)>`

More information you can find on the [Application registration](https://github.com/Crystalnix/omaha/wiki/Application-registration) page.

2) It must support the `silent` mode.  

3) It should stop the application before a direct update because in common case it's impossible to replace locked resources like libraries and opened files.

## Examples:

* [NSIS HomePage](http://nsis.sourceforge.net/Main_Page)    
[NSIS Simple Example](https://github.com/Crystalnix/appdater-examples/blob/master/InstallersExamples/TestAppWPF/TestApp.nsi)
* [InnoSetup HomePage](http://www.jrsoftware.org/isinfo.php)  
[InnoSetup Simple Example](https://github.com/Crystalnix/appdater-examples/blob/master/InstallersExamples/TestAppWPF/TestApp_inno.iss)  
InnoSetup should be run with with '/verysilent /SP-' arguments, you can set this arguments on [Omaha Server](https://github.com/Crystalnix/omaha-server/wiki/How-to-Use-the-Admin-Panel#actions ).

