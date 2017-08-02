# Introduction #

These instructions are intended to assist the would-be Omaha developer with setting up an environment in which to successfully build the Omaha source code. The open source build of Omaha is not hermetic. That means that several dependencies are needed to be resolved by hand in order to have a tree which can be built.

We are striving to make the code build with the latest Windows toolchain from Microsoft. Since there is no continuous integration for this project, the code may not build using previous versions of the toolchain.

#### Currently, the supported toolchain is Visual Studio 2015 Update 3 and Windows SDK 10.0.10586.0.####

VS 2015 require Windows 7 Service Pack 1 or later.

# Required Downloads/Tools #

The following packages are required to build Omaha:

## With installers
<table>

<tr>
<th>Product</th>
<th>Description</th>
<th>Download link</th>
<th>Additional instruction</th>
</tr>

<tr>
<td>Microsoft Visual Studio 2015 Upd 3.</td>
<td>Community edition is sufficient to build.</td>
<td><a href="http://download.microsoft.com/download/b/e/d/bedddfc4-55f4-4748-90a8-ffe38a40e89f/vs2015.3.com_enu.iso">Download</a></td>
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

## Without installers

<table>

<tr>
<th>Product</th>
<th>Description</th>
<th>Download link</th>
<th>Additional instruction</th>
</tr>

<tr>
<td>Omaha. Source code</td>
<td></td>
<td><a href="https://github.com/Crystalnix/omaha.git">Git</a></td>
<td><a href="https://github.com/Crystalnix/omaha/wiki/Under-Construction">Instruction</a></td>
</tr>

<tr>
<td>breakpad. Source code</td>
<td></td>
<td><a href="https://chromium.googlesource.com/breakpad/breakpad">Git</a></td>
<td><a href="https://github.com/Crystalnix/omaha/wiki/Under-Construction">Instruction</a></td>
</tr>

<tr>
<td>googletest. Source code</td>
<td></td>
<td><a href="https://github.com/google/googletest">Git</a></td>
<td><a href="https://github.com/Crystalnix/omaha/wiki/Under-Construction">Instruction</a></td>
</tr>

<tr>
<td>ATL Server headers</td>
<td>For RegEx support</td>
<td><a href="http://atlserver.codeplex.com">Download</a></td>
<td><a href="https://github.com/Crystalnix/omaha/wiki/Under-Construction">Instruction</a></td>
</tr>

<tr>
<td>The Windows Template Library (WTL)</td>
<td></td>
<td><a href="http://sourceforge.net/projects/wtl/">Download</a></td>
<td><a href="https://github.com/Crystalnix/omaha/wiki/Under-Construction">Instruction</a></td>
</tr>

<tr>
<td>Google Software Construction Toolkit</td>
<td></td>
<td><a href="http://code.google.com/p/swtoolkit/">Download</a></td>
<td><a href="https://github.com/Crystalnix/omaha/wiki/Under-Construction">Instruction</a></td>
</tr>

<tr>
<td>PSTools</td>
<td></td>
<td><a href="https://technet.microsoft.com/en-us/sysinternals/bb897553">Download</a></td>
<td><a href="https://github.com/Crystalnix/omaha/wiki/Under-Construction">Instruction</a></td>
</tr>

</table>

# Details #

## Installation ##

 * Install each of the above software packages that comes with an installer.
 * Make sure you add the installed Python directory to your path environment variable.
 * Get the source code for the packages that don't have an installer.
 * Clone the Omaha repository to a location of your choice. The structure should look similar to:
```
      D:\src\omahaopensource\omaha>ls -l
      total 16
      ----rwx---+ 1 sorin Domain Users 752 Jul 14 12:27 README.md
      d---rwx---+ 1 sorin Domain Users   0 Jun 30 17:58 common
      d---rwx---+ 1 sorin Domain Users   0 Jul 15 11:34 omaha
      d---rwx---+ 1 sorin Domain Users   0 Jun 30 17:58 third_party
      
      d:\src\omahaopensource\omaha>ls -l third_party
      total 16
      d---rwx---+ 1 sorin          Domain Users 0 Jul 14 12:52 breakpad
      drwxrwx---+ 1 Administrators Domain Users 0 Sep  1 11:52 googletest
      d---rwx---+ 1 sorin          Domain Users 0 Aug  7 18:58 lzma
```

## Environment Variables ##

Once the tree is in place, a number of environment variables need to be set up in the file `omaha\\hammer.bat` to match the local build environment. The sample of `omaha\\hammer.bat` is provided as an example and assumes an x64 architecture for the OS.

Directory where Python and Go programming language toolchain is installed  
`set OMAHA_PYTHON_DIR=C:\Python24`  
`set GOROOT=C:\go`  

Directory where ATL, WTL, SCT is placed  
`set OMAHA_ATL_SERVER_DIR=c:\atl_server`  
`set OMAHA_WTL_DIR=c:\wtl`  
`set SCT_DIR=c:\swtoolkit`  
`set SCT_DIR=c:\pstools`  

Check these variables  
`set PATH=%PATH%;%OMAHA_PYTHON_DIR%`  
`set OMAHA_NET_DIR=%WINDIR%\Microsoft.NET\Framework\v2.0.50727`  
`set OMAHA_NETFX_TOOLS_DIR=%WindowsSDK_ExecutablePath_x86%`  
`set OMAHA_WIX_DIR=%ProgramFiles(x86)%\WiX Toolset v3.11`  
`set OMAHA_PLATFORM_SDK_DIR=%WindowsSdkDir%\`  
`set OMAHA_WINDOWS_SDK_10_0_VERSION=%WindowsSDKVersion:~0,-1%`  
`set OMAHA_SIGNTOOL_SDK_DIR=%WindowsSdkDir%\bin\x86`  
`set PYTHONPATH=%OMAHA_PYTHON_DIR%`  
`set SCONS_DIR=%OMAHA_PYTHON_DIR%\Lib\site-packages\scons-1.3.1`  

## Build ##

Once the above setup is complete:
 * Open a fresh cmd.exe window as Administrator.
 * Navigate to the 'omaha' directory in your source checkout, for example: `D:\src\omahaopensource\omaha\omaha>`
 * Run the vsvars.bat file corresponding to the Visual C++ instance you want to use to build. For example: `%ProgramFiles(x86)%\Microsoft Visual Studio 14.0\VC\vcvarsall.bat`. This step sets up the environment variables that the build scripts use.
 * From the above directory, just type `hammer` to build Omaha! (Note: More advanced build options can be found in [HammerOptions](HammerOptions.md).  In particular, if you are building on a multi-core or multi-processor, consider passing the -j# flag to Hammer to enable parallel compilation.)
 * To build all targets in all modes, type `hammer --all --mode=all`. This builds both debug and opt versions of the binaries, including all unit tests, and standalone installers.

Hammer should build Omaha, and then run a very limited set of unit tests, which must pass in order to complete the build.
A larger suite of unit tests is also included in the Omaha source.


## Running Unit Tests ##

The Omaha build proces includes building an automated unit test suite, based on the [GTest](https://github.com/google/googletest) framework.  In order to run it, there are two pieces of preparation you must do:

* Create the following registry key: `HKEY_LOCAL_MACHINE\SOFTWARE\OmahaCompanyName\UpdateDev`. Then, add a string value named `TestSource` with the value `ossdev`. (Note: If you are on 64 bit Windows and are using `regedit` to create the value then you need to place it in `HKEY_LOCAL_MACHINE\Wow6432Node\SOFTWARE\OmahaCompanyName\UpdateDev`. [This allows 32 bit processes to read it.](https://support.microsoft.com/en-us/kb/305097)).
* Download the Windows Sysinternals PSTools suite (available [here](http://technet.microsoft.com/en-us/sysinternals/bb897553)) and save `psexec.exe` somewhere. Then, set an environment variable named `OMAHA_PSEXEC_DIR` to the directory containing `psexec.exe`.

When running unit tests:
* You must be connected to the Internet for some tests to pass.
* We recommend running them with administrator privileges, as some tests do not run otherwise.
* Some tests do not run by default, because they take a long time or are otherwise inconvenient to run all the time. To run these tests, define the `OMAHA_RUN_ALL_TESTS` environment variable. For example, `set OMAHA_RUN_ALL_TESTS=1`.

To run the unit test suite, run the following executable after a successful build:

`>scons-out\dbg-win\staging\omaha_unittest.exe`


## Testing Omaha Against Google Servers ##

By default, the public version of Omaha continues to point to google.com for downloads and update checks.  You can test the operation of an unmodified client by attempting to download and install a Google product, using your build of Omaha against the official Google Update servers.  For example:

* Google Chrome (run as admin):
> > `scons-out\dbg-win\staging\GoogleUpdate.exe /install "bundlename=Google%20Chrome%20Bundle&appguid={8A69D345-D564-463C-AFF1-A69D9E530F96}&appname=Google%20Chrome&needsadmin=True&lang=en"`
* Google Talk Bundle (run as normal user):
> > `scons-out\dbg-win\staging\GoogleUpdate.exe /install "bundlename=Google%20Talk%20Bundle&appguid={D0AB2EBC-931B-4013-9FEB-C9C4C2225C8C}&appname=Google%20Talk%20Plugin&needsadmin=False&lang=en"`

The client should contact google.com for a version query, then download and install the product.  (However, you can expect it to fail shortly after install with the error code `0x80040905`.  This is due to these products writing their registration information to the Google Update area of the registry, instead of your Omaha's location.)
