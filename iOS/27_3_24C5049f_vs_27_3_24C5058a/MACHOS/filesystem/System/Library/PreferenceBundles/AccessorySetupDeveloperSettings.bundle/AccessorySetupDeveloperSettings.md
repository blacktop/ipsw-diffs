## AccessorySetupDeveloperSettings

> `/System/Library/PreferenceBundles/AccessorySetupDeveloperSettings.bundle/AccessorySetupDeveloperSettings`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_typeref`
- `__TEXT.__swift5_assocty`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift5_types`
- `__TEXT.__swift5_capture`
- `__TEXT.__swift5_protos`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__TEXT.__swift5_mpenum`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`

```diff

-2702.8.0.0.0
-  __TEXT.__text: 0x9a9bc
-  __TEXT.__auth_stubs: 0x20a0
+2702.8.1.1.0
+  __TEXT.__text: 0x9ab5c
+  __TEXT.__auth_stubs: 0x20b0
   __TEXT.__objc_stubs: 0x860
   __TEXT.__objc_methlist: 0x36c
-  __TEXT.__cstring: 0x2a92
+  __TEXT.__cstring: 0x2bf2
   __TEXT.__const: 0x5414
   __TEXT.__constg_swiftt: 0x20c8
   __TEXT.__swift5_typeref: 0x82b0
   __TEXT.__swift5_builtin: 0x50
-  __TEXT.__swift5_reflstr: 0x2521
-  __TEXT.__swift5_fieldmd: 0x2140
+  __TEXT.__swift5_reflstr: 0x25a1
+  __TEXT.__swift5_fieldmd: 0x2170
   __TEXT.__swift5_assocty: 0x2b8
   __TEXT.__swift5_proto: 0x2b0
   __TEXT.__swift5_types: 0x15c

   __TEXT.__swift_as_ret: 0x3c
   __TEXT.__swift_as_cont: 0xd0
   __TEXT.__swift5_mpenum: 0x30
-  __TEXT.__unwind_info: 0x2008
+  __TEXT.__unwind_info: 0x2010
   __TEXT.__eh_frame: 0x25d0
-  __DATA_CONST.__const: 0x4d78
+  __DATA_CONST.__const: 0x4dd8
   __DATA_CONST.__objc_classlist: 0x60
   __DATA_CONST.__objc_protolist: 0x60
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_protorefs: 0x30
-  __DATA_CONST.__auth_got: 0x1058
+  __DATA_CONST.__auth_got: 0x1060
   __DATA_CONST.__got: 0x630
   __DATA_CONST.__auth_ptr: 0x6e0
   __DATA.__objc_const: 0x18f0
   __DATA.__objc_selrefs: 0x3a8
   __DATA.__objc_data: 0xd18
-  __DATA.__data: 0x38f8
-  __DATA.__common: 0xa0
+  __DATA.__data: 0x3908
+  __DATA.__common: 0xa8
   - /System/Library/Frameworks/Combine.framework/Combine
   - /System/Library/Frameworks/CoreBluetooth.framework/CoreBluetooth
   - /System/Library/Frameworks/CoreFoundation.framework/CoreFoundation

   - /System/Library/PrivateFrameworks/PreferencesExtended.framework/PreferencesExtended
   - /System/Library/PrivateFrameworks/Settings.framework/Settings
   - /System/Library/PrivateFrameworks/ShareSheet.framework/ShareSheet
+  - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/swift/libswiftAccelerate.dylib

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 2302
-  Symbols:   223
-  CStrings:  729
+  Functions: 2303
+  Symbols:   224
+  CStrings:  735
 
Symbols:
+ _MGGetBoolAnswer
CStrings:
+ "Error shown when data collection is started with the WLAN radio on"
+ "WLAN is on, so data collection was not started. Turn WLAN off in Settings and start again: it can interfere with the Bluetooth measurement."
+ "error.wlanRadioOn"
+ "settings.requireWlanOff"
+ "settings.wlanFooter"
+ "settings.wlanHeader"
```
