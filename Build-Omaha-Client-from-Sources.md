**At the moment, we're using Visual Studio 2015 Update 3 and Windows SDK 10.0.10586.0.**

VS 2015, in turn, requires Windows 7 Service Pack 1 or later.

# Required tools and libraries #

You need to download and install the following tools and libraries:

## Tools
<table>

<tr>
<th>Product</th>
<th>Description</th>
<th>Download link</th>
<th>Additional instructions</th>
</tr>

<tr>
<td>Microsoft Visual Studio 2015 Upd 3.</td>
<td>Community edition is sufficient to build.</td>
<td><a href="https://my.visualstudio.com/Downloads?q=visual%20studio%202015&wt.mc_id=o~msft~vscom~older-downloads">Download</a>
</td>
<td><a href="https://github.com/Crystalnix/omaha/wiki/Visual-Studio-Instruction">Instruction</a></td>
</tr>

<tr>
<td>WiX Toolkit</td>
<td>version 3.0 or later</td>
<td><a href="http://wix.sourceforge.net/">Download</a></td>
<td></td>
</tr>

<tr>
<td>Python 2.4.x</td>
<td>Exactly Python 2.4.x</td>
<td><a href="http://www.python.org/download/releases/2.4.4/">Download</a></td>
<td></td>
</tr>

<tr>
<td>pywin32</td>
<td></td>
<td><a href="http://sourceforge.net/projects/pywin32/files/pywin32/Build216/pywin32-216.win32-py2.4.exe/download">Download</a></td>
<td></td>
</tr>

<tr>
<td>SCons 1.3.x</td>
<td>Exactly SCons 1.3.x</td>
<td><a href="http://sourceforge.net/projects/scons/files/scons/1.3.1/">Download</a></td>
<td></td>
</tr>

<tr>
<td>The GO programming language</td>
<td></td>
<td><a href="https://golang.org/dl/">Download</a></td>
<td></td>
</tr>

</table>

## Libraries

<table>

<tr>
<th>Product</th>
<th>Description</th>
<th>Download link</th>
</tr>

<tr>
<td>Omaha.</td>
<td>Source code</td>
<td><a href="https://github.com/Crystalnix/omaha.git">Git</a></td>
</tr>

<tr>
<td>Breakpad.</td>
<td>Source code</td>
<td><a href="https://chromium.googlesource.com/breakpad/breakpad">Git</a></td>
</tr>

<tr>
<td>Google Test.</td>
<td>Source code</td>
<td><a href="https://github.com/google/googletest">Git</a></td>
</tr>

<tr>
<td>ATL Server headers</td>
<td>For RegEx support</td>
<td><a href="http://atlserver.codeplex.com">Download</a></td>
</tr>

<tr>
<td>The Windows Template Library (WTL)</td>
<td></td>
<td><a href="http://sourceforge.net/projects/wtl/">Download</a></td>
</tr>

<tr>
<td>Google Software Construction Toolkit</td>
<td></td>
<td><a href="http://code.google.com/p/swtoolkit/">Download</a></td>
</tr>

<tr>
<td>PSTools</td>
<td></td>
<td><a href="https://technet.microsoft.com/en-us/sysinternals/bb897553">Download</a></td>
</tr>

</table>

# Setup a new development environment

## Installation ##

 * You should install all tools listed above.
 * Please, make sure that the Python directory is added to the `PATH` environment variable.
 * Clone the [Crystalnix Omaha](https://github.com/Crystalnix/omaha) repository and other libraries.
 
Finally, you should get the following folder structure:
```
      D:\src\omahaopensource\omaha>ls -l
      total 16
      ----rwx---+ 1 root Domain Users 752 Jul 14 12:27 README.md
      d---rwx---+ 1 root Domain Users   0 Jun 30 17:58 common
      d---rwx---+ 1 root Domain Users   0 Jul 15 11:34 omaha
      d---rwx---+ 1 root Domain Users   0 Jun 30 17:58 third_party
      ...
      
      d:\src\omahaopensource\omaha>ls -l third_party
      total 3
      d---rwx---+ 1 root Domain Users 0 Jul 14 12:52 breakpad
      drwxrwx---+ 1 root Domain Users 0 Sep  1 11:52 googletest
      d---rwx---+ 1 root Domain Users 0 Aug  7 18:58 lzma
```

## Environment Variables ##

All environment variables are placed in the `omaha\\hammer.bat` file. Initially, it's set up for the x64 architecture and, in common case, you shouldn't change anything. Anyway, we would recommend making sure that all paths and variables are set properly:

Python and Go programming language toolchains 
`set OMAHA_PYTHON_DIR=C:\Python24`  
`set GOROOT=C:\go`  

Directories of ATL, WTL, SCT libraries  
`set OMAHA_ATL_SERVER_DIR=c:\atl_server`  
`set OMAHA_WTL_DIR=c:\wtl`  
`set SCT_DIR=c:\swtoolkit`  
`set OMAHA_PSEXEC_DIR=%ProgramFiles(x86)%\pstools`  

and the others
`set OMAHA_TEST_BUILD_SYSTEM=1`  
`set PATH=%PATH%;%OMAHA_PYTHON_DIR%`  
`set OMAHA_NET_DIR=%WINDIR%\Microsoft.NET\Framework\v2.0.50727`  
`set OMAHA_NETFX_TOOLS_DIR=%WindowsSDK_ExecutablePath_x86%`  
`set OMAHA_WIX_DIR=%ProgramFiles(x86)%\WiX Toolset v3.11`  
`set OMAHA_PLATFORM_SDK_DIR=%WindowsSdkDir%\`  
`set OMAHA_WINDOWS_SDK_10_0_VERSION=%WindowsSDKVersion:~0,-1%`  
`set OMAHA_SIGNTOOL_SDK_DIR=%WindowsSdkDir%\bin\x86`  
`set PYTHONPATH=%OMAHA_PYTHON_DIR%`  
`set SCONS_DIR=%OMAHA_PYTHON_DIR%\Lib\site-packages\scons-1.3.1`  

## Customization ##
Due to the fact that Omaha builds "Google Update" which communicates with Google's update servers, you should customize Omaha Client. Please, see more information about this process in the [Customization](https://github.com/Crystalnix/omaha/wiki/Customization-of-Omaha-Client) section.

## Build ##

When everything is ready for a build, you can compile own version of Omaha Client by performing the following actions:

 * Open a Command Prompt as an administrator.
 * Move to the 'omaha' directory, e.g. `C:\src\omahaopensource\omaha\omaha>`
 * Run the vsvars.bat file corresponding to the Visual C++ instance that you want to use. In our case, it's `%ProgramFiles(x86)%\Microsoft Visual Studio 14.0\VC\vcvarsall.bat`. This step sets up the environment variables which the build scripts use.
 * Launch the `hammer` script to build Omaha! (Note: More advanced build options can be found in [HammerOptions](https://github.com/Crystalnix/omaha/wiki/Hammer-Options).  In particular, if you are building on a multi-core or multi-processor, consider passing the -j# flag to Hammer to enable parallel compilation.)
 * To build all targets in all modes, type `hammer --all --mode=all`. This builds both [`debug and opt versions`](https://github.com/Crystalnix/omaha/wiki/Hammer-Options) of the binaries, including all unit tests, and standalone installers.

Hammer should build Omaha, and then you can run a very limited set of unit tests, which must pass in order to complete the build.

## Running Unit Tests ##

The Omaha build process includes building an automated unit test suite, based on the [GTest](https://github.com/google/googletest) framework.  In order to run it, there are two pieces of preparation you must do:

* Create the following registry key: `HKEY_LOCAL_MACHINE\SOFTWARE\OmahaCompanyName\UpdateDev`. Then, add a string value named `TestSource` with the value `ossdev`. (Note: If you are on 64 bit Windows and are using `regedit` to create the value then you need to place it in `HKEY_LOCAL_MACHINE\Wow6432Node\SOFTWARE\OmahaCompanyName\UpdateDev`. [This allows 32-bit processes to read it.](https://support.microsoft.com/en-us/kb/305097)).
* Download the Windows Sysinternals PSTools suite (it's available [here](http://technet.microsoft.com/en-us/sysinternals/bb897553)) and save `psexec.exe` somewhere. Then, set the `OMAHA_PSEXEC_DIR` environment variable to the directory containing `psexec.exe`.

When running unit tests:
* You must be connected to the Internet for some tests to pass.
* We recommend running them with administrator privileges, as some tests do not run otherwise.
* Some tests do not run by default because they take a long time or are otherwise inconvenient to run all the time. To run these tests, define the `OMAHA_RUN_ALL_TESTS` environment variable. For example, `set OMAHA_RUN_ALL_TESTS=1`.

To run the unit test suite, run the following executable after a successful build:

`>scons-out\dbg-win\staging\omaha_unittest.exe`