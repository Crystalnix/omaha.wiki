## Mandatory Changes
The following items **MUST** be changed before releasing a fork of Omaha. Preferably, make these changes as soon as you start development:

- `omaha\main.scons`  
  
  Ensure that `is_google_update_build` is set to `False`, and adjust the vendor-specific constant strings. ("Google", "Update", etc.) In particular, once you have your update server functional, be sure to change the domain from `google.com` to your company's server.  
  
  Most of those constant strings will be used to generate preprocessor defines, which are then used to create other internal strings -- for example, Registry locations, COM ProgIDs and cross-process mutex names -- so it is _**crucial**_ that you make these strings unique.

- `omaha\base\const_object_names.h`  
  
  Modify `kGlobalPrefix` at the top of the file to contain your company name.  

- `omaha\base\const_goopdate.h`  
  
  Modify the names of the service names (examples: `omaha_task_name_c`, `omaham_service_name`, etc.) to contain your product's name.  

- `omaha\base\const_addresses.h`  
  
  If necessary, modify the URLs that will be used for performing update checks and returning results to match your update server's implementation.

- `omaha\goopdate\omaha3_idl.idl`  
  
  Generate new GUIDs for every interface and coclass. Changing the descriptive names for them isn't a bad idea either. (Do not, however, change code-level names such as `IAppBundle` or `GoogleUpdate3UserClass`.)

- `omaha\plugins\update\activex\update_control_idl.idl`  
  
  Generate new GUIDs for every interface and coclass.

- `omaha\goopdate\resources\goopdate_dll\*.rc`
- `omaha\goopdate\resources\goopdateres\*.rc`
- `omaha\mi_exe_stub\*.rc`  
  
  Update each translation to reflect your company and product. Omaha stores all its localized data in a set of resource-only DLLs, one per language. (The MetaInstaller stub, on the other hand, stores a far more minimal set of translations for all languages inside its EXE.)