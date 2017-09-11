
Remember if you have got a correct installer for your application, then the application can update automatically via Omaha client, without any additional settings.  
However, if your application needs to interact with Omaha client try these simple examples.  

Your application must realize some features for check and update:  

1) Execute new process inside the application.  
* For check and update you can call:  
   `GoogleUpdate.exe /machine /ua /installsource ondemand`

2) Read registry keys values:
* current installed version  
`HKEY_LOCAL_MACHINE\SOFTWARE\Wow6432Node\<Company>\Update\Clients\{<App GUID>}`  
  ```
  name
  pv
  ```
* application current state  
`HKEY_LOCAL_MACHINE\SOFTWARE\Wow6432Node\<Company>\Update\ClientState\{<App GUID>}\CurrentState`
  ```
  DownloadProgressPercent
  DownloadTimeRemainingMs
  ...
  StateValue
  ```
3) Write registry keys values:
* for check and update process start  
`HKEY_LOCAL_MACHINE\SOFTWARE\Wow6432Node\<Company>\Update`
  ```
  LastChecked = 0
  ```

[Some applications examples](https://github.com/Crystalnix/appdater-examples)
