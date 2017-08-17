How can your application interact with Omaha client?  
It's easy.  
Your application must realize some features for check and update:  

1) Execute new process inside the application.  
* For check and update you can call:  
   `GoogleUpdate.exe /machine /ua /installsource ondemand`

2) Read registry keys values.

* `HKEY_LOCAL_MACHINE\SOFTWARE\Wow6432Node\<Your company name>\Update\Clients\{<Application GUID>`  
  ```
  name
  pv
  ```
* `HKEY_LOCAL_MACHINE\SOFTWARE\Wow6432Node\TestCo\Update\ClientState\{1D99C42C-F620-4853-B2DE-ED5EB7D18C10}\CurrentState`
  ```
  DownloadProgressPercent
  DownloadTimeRemainingMs
  ...
  StateValue
  ```

[Some applications examples](https://github.com/Crystalnix/appdater-examples)
