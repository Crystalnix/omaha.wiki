## Enable crash reporting

Omaha client has built-in ability to send crash reports to the server.
The requirements are the following:

- Make [[release build|Creating release build of Omaha]] of Omaha
- Allow client to gather usage stats (`usagestats=1` in metainstaller tag)
- Make sure there is no `TestSource` key under `HKEY_LOCAL_MACHINE\Software\{OmahaCompanyName}\UpdateDev` registry path

Crash reporting will be enabled if _all_ the requirements above are satisfied.
However, developers can override this behavior for test purposes by setting `AlwaysAllowCrashUploads` to `1` under `HKEY_LOCAL_MACHINE\Software\{OmahaCompanyName}\UpdateDev` registry path. In this case crashes will always be uploaded regardless of any unsatisfied requirements above.

## Crash report types
Omaha client uses [[Google Breakpad|https://code.google.com/p/google-breakpad/w/list]] for crash reporting. It has two types of crash handling: in-process and out-of-process.  
The client uses in-process strategy for reporting self crashes and out-of-process strategy for reporting crashes of other applications. The name of the named pipe used for OOP crash reports can be found in `Crash::StartServer()` function inside `goopdate\crash.cc`  
For more information refer to Breakpad documentation.
