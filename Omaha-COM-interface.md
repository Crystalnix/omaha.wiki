
The Omaha's COM interface is described in the `omaha\goopdate\omaha3_idl.idl` file.  

## .Net & Omaha Client COM interface

.Net applications can interact with Omaha Client through COM. 

1) You need to convert type library `omaha3_idl.tlb` to assembly.  
    * Launch "Developer Command Prompt for VS2015".
    * Locate `omaha\scoons-out\opt-win\staging\idls\omaha3_idl.idl`  
    or  
    `omaha\scoons-out\dbg-win\staging\idls\omaha3_idl.idl`.
    * Call `tlbimp omaha3_idl.tlb`. This makes `GoogleUpdate3Lib.dll`.    
2) You need to add a reference to GoogleUpdate3Lib.dll to the .Net application.
    * Call "Add reference..." in VS2015, browse and select `GoogleUpdate3Lib.dll`.
3) You need to add a using directive in your source code.
    * Before you can use the COM interfaces and classes you need to add uses directive in your source code.

For help, you can see [TestAppWPF](https://github.com/Crystalnix/appdater-examples/tree/master/TestAppWPF) in examples.

> PLease, draw attention to fact that you mustn't use GoogleUpdate3Lib.dll which you can find in the TestAppWPF example because it contains its own GUIDs.
In TestAppWPF example you can find omaha_idls\GoogleUpdate3Lib.dll, but you mustn't use this one because if you use this one you need to use same GUIDs also. This GoogleUpdate3Lib.dll use only for an errorless build. 
TestAppWPF also contains `public enum currentState`. If you need it in your application, you should add `enum CurrentState;` in `omaha\goopdate\omaha3_idl.idl`, rebuild Omaha Client in order to get a new `omaha3_idl.tlb` and make a new `GoogleUpdate3Lib.dll`.
