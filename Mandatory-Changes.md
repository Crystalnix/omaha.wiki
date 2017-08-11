
The following items **MUST** be changed before releasing a fork of Omaha. Preferably, make these changes as soon as you start development:

Example Company name: **"TestCo"**  
Example full url Omaha server web page: **"https://TestCo.omaha-server.com"**  

* omaha\main.scons  

`_is_google_update_build = False`  
`_FULL_COMPANY_NAME = 'TestCo inc.'`  
`_SHORT_COMPANY_NAME = 'TestCo'`  
`_COMPANY_DOMAIN_BASE = 'TestCo.omaha-server'` see [Omaha-server doc](https://github.com/Crystalnix/omaha-server/wiki)

---

* omaha\base\const_object_names.h  

`kGlobalPrefix = _T("Global\\TestCo")`  
  Set new **uppercase** GUIDs for:  
`kSetupMutex`  
`kShutdownEvent`  
`kCoreSingleInstance`  
`kCrashHandlerSingleInstance`  
`kUpdateAppsSingleInstance`  
`kInstallAppSingleInstance`  
`kGoogleUpdate3SingleInstance`  
`kSetupPhase1NonSelfUpdateJobObject`  
`kAppInstallJobObject`  
`kSilentJobObject`  
`kSilentDoNotKillJobObject`  
`kInstallManagerSerializer`  
`kMetricsSerializer`  
`kRegistryAccessMutex`  
`kOptUserIdLock`  

---
* omaha\base\const_addresses.h  

`const TCHAR* const kUrlPing =
    _T("https://") COMPANY_DOMAIN _T("/service/update2");`  
`const TCHAR* const kUrlUpdateCheck =
    _T("https://") COMPANY_DOMAIN _T("/service/update2");`  
`const TCHAR* const kUrlCrashReport =
    _T("https://") COMPANY_DOMAIN _T("/cr/report");`  
`const TCHAR* const kUrlMoreInfo =
    _T("https://") COMPANY_DOMAIN _T("/support/installer/?");`  
`const TCHAR* const kUrlCodeRedCheck =
    _T("https://") COMPANY_DOMAIN _T("/service/check2");`  
`const TCHAR* const kUrlUsageStatsReport =
    _T("https://") COMPANY_DOMAIN _T("/tbproxy/usagestats");`  


---
* omaha\common\const_goopdate.h  

For every "omaha..." replace to "TestCo..."  
`kRegValueServiceName`  
`kRegValueMediumServiceName`  
`kRegValueTaskNameC`  
`kRegValueTaskNameUA`  
`kServicePrefix`  
`kMediumServicePrefix`  

---
* omaha\goopdate\omaha3_idl.idl  

Generate new **lowercase** GUIDs for every interface and coclass.  
For every `uuid(...)` **except** `uuid(___AUTO_GENERATED_GUID___)` 

---
* omaha\plugins\update\activex\update_control_idl.idl` 

Generate new **lowercase** GUIDs for every interface and coclass.

---
* omaha\goopdate\resources\goopdate_dll\\*.rc
* omaha\goopdate\resources\goopdateres\\*.rc  
* omaha\mi_exe_stub\\*.rc  

Update each translation to reflect your company and product. Omaha stores all its localized data in a set of resource-only DLLs, one per language. (The MetaInstaller stub, on the other hand, stores a far more minimal set of translations for all languages inside its EXE.)