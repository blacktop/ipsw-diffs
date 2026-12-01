## dasd

> `/usr/libexec/dasd`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__TEXT.__dlopen_cstrs`
- `__TEXT.__swift5_typeref`
- `__TEXT.__swift5_fieldmd`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_builtin`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift5_types`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__TEXT.__swift5_mpenum`
- `__TEXT.__swift5_protos`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-2467.60.20.0.0
-  __TEXT.__text: 0x181b30
+2467.62.1.0.0
+  __TEXT.__text: 0x181cc0
   __TEXT.__auth_stubs: 0x22a0
   __TEXT.__objc_stubs: 0x1c9e0
-  __TEXT.__objc_methlist: 0x1427c
+  __TEXT.__objc_methlist: 0x14294
   __TEXT.__const: 0x15c8
-  __TEXT.__objc_methname: 0x3101d
+  __TEXT.__objc_methname: 0x3106d
   __TEXT.__cstring: 0x11376
-  __TEXT.__oslogstring: 0x17f69
+  __TEXT.__oslogstring: 0x180f9
   __TEXT.__objc_classname: 0x1e28
   __TEXT.__objc_methtype: 0x4691
-  __TEXT.__gcc_except_tab: 0x5330
+  __TEXT.__gcc_except_tab: 0x532c
   __TEXT.__dlopen_cstrs: 0x602
   __TEXT.__swift5_typeref: 0x966
   __TEXT.__swift5_capture: 0x220

   __TEXT.__swift_as_cont: 0x80
   __TEXT.__swift5_mpenum: 0x8
   __TEXT.__swift5_protos: 0x8
-  __TEXT.__unwind_info: 0x6970
+  __TEXT.__unwind_info: 0x6968
   __TEXT.__eh_frame: 0xbd0
   __DATA_CONST.__const: 0x5230
   __DATA_CONST.__cfstring: 0x12820

   __DATA_CONST.__auth_got: 0x1160
   __DATA_CONST.__got: 0xe60
   __DATA_CONST.__auth_ptr: 0x190
-  __DATA.__objc_const: 0x36658
-  __DATA.__objc_selrefs: 0xa560
-  __DATA.__objc_ivar: 0x17c8
+  __DATA.__objc_const: 0x36688
+  __DATA.__objc_selrefs: 0xa570
+  __DATA.__objc_ivar: 0x17cc
   __DATA.__objc_data: 0x4bd8
   __DATA.__data: 0x2410
   __DATA.__common: 0x18

   - /usr/lib/swift/libswiftsimd.dylib
   Functions: 8779
   Symbols:   1027
-  CStrings:  13130
+  CStrings:  13138
 
CStrings:
+ "Freezer defaults (pre-Trial): isiPad=%d physicalMemoryBytes=%llu isLowRAMiPad=%d minimumFreezeScore=%.3f residentMemoryCapMB=%.1f"
+ "Freezer effective values (post-Trial): isiPad=%d isLowRAMiPad=%d minimumFreezeScore=%.3f residentMemoryCapMB=%.1f"
+ "Low-RAM iPad: ignoring Trial for minimum freeze score, using fixed default: %.3f"
+ "Low-RAM iPad: ignoring Trial for resident memory cap, using fixed default: %.1f"
+ "TB,N,V_isLowRAMiPad"
+ "_isLowRAMiPad"
+ "isLowRAMiPad"
+ "setIsLowRAMiPad:"
+ "softlink:o:path:/System/Library/PrivateFrameworks/BatteryIntelligence.framework/BatteryIntelligence"
+ "softlink:o:path:/System/Library/PrivateFrameworks/PowerUI.framework/PowerUI"
- "softlink:r:path:/System/Library/PrivateFrameworks/BatteryIntelligence.framework/BatteryIntelligence"
- "softlink:r:path:/System/Library/PrivateFrameworks/PowerUI.framework/PowerUI"
```
