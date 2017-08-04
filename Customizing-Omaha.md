## Introduction
When initially checked out, the open-source Omaha builds "Google Update". Google Update communicates with Google's update servers, **which only support Google applications**.

The main difference between code compiled from this site and Google Update is the Authenticode signature and version number, and the CLSIDs of the COM objects. (To restore the original CLSIDs and build a complete Google Update clone, see the files in the `official/` folder of the source.)

In order to use Omaha for your application or organization, you must customize the source code for your organization, and prevent it from conflicting with Google Update (or other forks of Omaha) on users' computers. You must also create your own update server.

## Versioning
The version number stored in all outputs is set in the file `omaha\VERSION`. Omaha has some functionality in it from Google Update related to bug workarounds when upgrading from prior versions, so don't set the `VERSION` to any lower than `1.3.23.0`.

When releasing your fork of Omaha, we recommend starting the version at `1.3.25.0`. Remember to bump the version up whenever releasing an updated version.

## Customizing

* [Mandatory changes](https://github.com/Crystalnix/omaha/wiki/Mandatory-Changes)
* [Recommended changes](https://github.com/Crystalnix/omaha/wiki/Recommended-Changes)