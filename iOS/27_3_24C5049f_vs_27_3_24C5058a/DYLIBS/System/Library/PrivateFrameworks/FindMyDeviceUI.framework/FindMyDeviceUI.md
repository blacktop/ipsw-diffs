## FindMyDeviceUI

> `/System/Library/PrivateFrameworks/FindMyDeviceUI.framework/FindMyDeviceUI`

```diff

-146.32.9.13.1
-  __TEXT.__text: 0x3d60
-  __TEXT.__objc_methlist: 0x3c8
-  __TEXT.__const: 0x20
-  __TEXT.__gcc_except_tab: 0x98
-  __TEXT.__cstring: 0x770
-  __TEXT.__oslogstring: 0x13a
-  __TEXT.__unwind_info: 0x1f0
+146.32.9.13.3
+  __TEXT.__text: 0x40f0
+  __TEXT.__objc_methlist: 0x3e8
+  __TEXT.__const: 0x28
+  __TEXT.__gcc_except_tab: 0xb4
+  __TEXT.__cstring: 0x7d1
+  __TEXT.__oslogstring: 0x1b0
+  __TEXT.__unwind_info: 0x210
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x2f0
+  __DATA_CONST.__const: 0x318
   __DATA_CONST.__objc_classlist: 0x10
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x510
+  __DATA_CONST.__objc_selrefs: 0x538
   __DATA_CONST.__objc_superrefs: 0x10
-  __DATA_CONST.__got: 0x1a8
+  __DATA_CONST.__got: 0x1b0
   __AUTH_CONST.__const: 0x60
-  __AUTH_CONST.__cfstring: 0x680
-  __AUTH_CONST.__objc_const: 0x400
+  __AUTH_CONST.__cfstring: 0x6e0
+  __AUTH_CONST.__objc_const: 0x430
   __AUTH_CONST.__auth_got: 0x0
-  __DATA.__objc_ivar: 0x38
+  __DATA.__objc_ivar: 0x3c
   __DATA_DIRTY.__objc_data: 0xa0
   - /System/Library/Frameworks/Accounts.framework/Accounts
   - /System/Library/Frameworks/CoreFoundation.framework/CoreFoundation

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 109
-  Symbols:   279
-  CStrings:  71
+  Functions: 115
+  Symbols:   288
+  CStrings:  77
 
Symbols:
+ -[FMDUIFMIPSettingsCache _loadPartnerFinanceState]
+ -[FMDUIFMIPSettingsCache partnerFinanceLocked]
+ -[FMDUIFMIPSettingsCache setPartnerFinanceLocked:]
+ GCC_except_table10
+ GCC_except_table12
+ GCC_except_table8
+ _OBJC_IVAR_$_FMDUIFMIPSettingsCache._partnerFinanceLocked
+ ___50-[FMDUIFMIPSettingsCache _loadPartnerFinanceState]_block_invoke
+ ___block_descriptor_40_e8_32w_e43_v24?0"FMDActivationLockInfo"8"NSError"16lw32l8
+ __localActivationLockInfoChangeNotificationReceived
+ _kFMDLocalActivationLockInfoChangedNotification
- GCC_except_table7
- GCC_except_table9
CStrings:
+ "FMD_ICLOUD_SETTINGS_FMIP_GROUP_FOOTER_PF"
+ "Failed to load activation lock info for PF footer: %@ (info=%@)"
+ "PF footer state: lockType=%ld partnerFinanceLocked=%d"
+ "nil"
+ "present"
+ "v24@?0@\"FMDActivationLockInfo\"8@\"NSError\"16"
```
