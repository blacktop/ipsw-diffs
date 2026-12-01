## uarpassetmanagerd

> `/usr/libexec/uarpassetmanagerd`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__gcc_except_tab`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_intobj`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__data`

```diff

-1587.60.14.0.0
-  __TEXT.__text: 0x2f5fc
+1587.62.2.0.0
+  __TEXT.__text: 0x2f5d4
   __TEXT.__auth_stubs: 0x4e0
   __TEXT.__objc_stubs: 0x29a0
   __TEXT.__objc_methlist: 0x14fc

   __TEXT.__objc_classname: 0x341
   __TEXT.__objc_methtype: 0x897
   __TEXT.__gcc_except_tab: 0x11c
-  __TEXT.__unwind_info: 0x7c0
+  __TEXT.__unwind_info: 0x7c8
   __DATA_CONST.__const: 0x2ce0
   __DATA_CONST.__cfstring: 0x30a0
   __DATA_CONST.__objc_classlist: 0x98

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 512
-  Symbols:   1736
+  Functions: 513
+  Symbols:   1737
   CStrings:  1269
 
Symbols:
+ /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/UARPAssetManagerServiceInstance-7df50ce4c6a0888820c8086abab7f9de.o
+ _clearSeedEnablementForCustomerBuilds
- /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/UARPAssetManagerServiceInstance-c2da1640bc134184a5e6bc5b3f864e93.o
Functions:
~ -[AUDeveloperSettingsDatabase isSeedParticipationEnabled:] : 352 -> 304
+ _clearSeedEnablementForCustomerBuilds
~ -[UARPAssetManagerController initWithIdleTimeout:] : 1168 -> 1172
```
