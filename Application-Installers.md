Integration with auto update Omaha is independent of programming language. Any project can auto update even text files. All that you need is make a right installer.

mandatory requirement for update application: 
you need to create the registry key:

(admin) perMachine: path : HKLM\Software\<Company>\Update\Clients\<App GUID>
key : pv
value: <Version (ex 0.0.0.0)>

(user) perUser: path : HKCU\Software\<Company>\Update\Clients\<App GUID>
key : pv
value: <Version (ex 0.0.0.0)>

Some examples:

* [InnoSetup](https://github.com/Crystalnix/omaha/wiki/InnoSetup-Example)
* [NSIS](https://github.com/Crystalnix/omaha/wiki/NSIS-Example)
* [WiX Toolset](https://github.com/Crystalnix/omaha/wiki/WiX-Example)