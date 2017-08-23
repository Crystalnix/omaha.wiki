Integration with auto update Omaha is independent of programming language.  
Any project can auto update even text files. All that you need is make a correct installer.

# 3 requirement for update application:  
1) You need to create the registry key:

  * perMachine installation:  
  **path:**  `HKLM\Software\{OmahaCompanyName}\Update\Clients\{GUID}`  
  **key:** `pv`  
  **value:** `<Version (ex 0.0.0.0)>`

  * perUser installation:  
  **path:**  `HKCU\Software\{OmahaCompanyName}\Update\Clients\{GUID}`  
  **key:** `pv`  
  **value:** `<Version (ex 0.0.0.0)>`

also see [Application registration](https://github.com/Crystalnix/omaha/wiki/Application-registration)  

2) You need to use `silent` installers.  
InnoSetup example shows you how to use installers with GUI.

3) You need to stop application before you can update it because installers can't replace files which are executed.  
>Msi installer can replace executing application.

## Some examples:

You can see screenshots for application example you will have if you check out git repository and compile install project.

Also in this git repository, you can check out sources for this application.

![img1](https://github.com/Crystalnix/appdater-examples/blob/master/TestAppWPF/Screenshots/Update_1.PNG) 
![img3](https://github.com/Crystalnix/appdater-examples/blob/master/TestAppWPF/Screenshots/Update_3.PNG) 
![img4](https://github.com/Crystalnix/appdater-examples/blob/master/TestAppWPF/Screenshots/Update_4.PNG)

* [NSIS HomePage](http://nsis.sourceforge.net/Main_Page)    
[NSIS Simple Example](https://github.com/Crystalnix/appdater-examples/blob/master/InstallersExamples/TestAppWPF/TestApp.nsi)
* [Wix HomePage](http://wixtoolset.org/)  
[Wix Simple Example](https://github.com/Crystalnix/appdater-examples/blob/master/InstallersExamples/TestAppWPF/TestAppWPF_WiX/Product.wxs)
* [InnoSetup HomePage](http://www.jrsoftware.org/isinfo.php)  
[InnoSetup Simple Example](https://github.com/Crystalnix/appdater-examples/blob/master/InstallersExamples/TestAppWPF/TestApp_inno.iss)

>Remember for Omaha update you need to run this setup with '/verysilent /SP-' argument
You can set argument for setup in admin panel Omaha server.  
see   
https://github.com/Crystalnix/omaha-server/wiki/How-to-Use-the-Admin-Panel#actions  
http://www.jrsoftware.org/ishelp/index.php?topic=setupcmdline