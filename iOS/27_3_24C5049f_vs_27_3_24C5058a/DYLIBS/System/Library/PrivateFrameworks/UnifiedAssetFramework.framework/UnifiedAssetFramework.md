## UnifiedAssetFramework

> `/System/Library/PrivateFrameworks/UnifiedAssetFramework.framework/UnifiedAssetFramework`

```diff

-3610.12.1.0.0
-  __TEXT.__text: 0x760e4
-  __TEXT.__objc_methlist: 0x36f0
+3610.12.3.0.0
+  __TEXT.__text: 0x763e4
+  __TEXT.__objc_methlist: 0x3708
   __TEXT.__const: 0x198
   __TEXT.__constg_swiftt: 0x48
   __TEXT.__swift5_typeref: 0x67
   __TEXT.__swift5_reflstr: 0x9
   __TEXT.__swift5_fieldmd: 0x1c
-  __TEXT.__cstring: 0xb8c5
-  __TEXT.__oslogstring: 0xf1bb
+  __TEXT.__cstring: 0xb924
+  __TEXT.__oslogstring: 0xf225
   __TEXT.__swift5_types: 0x4
   __TEXT.__gcc_except_tab: 0xe0c
-  __TEXT.__unwind_info: 0x15e0
+  __TEXT.__unwind_info: 0x15e8
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_classlist: 0x1b0
   __DATA_CONST.__objc_protolist: 0x28
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2670
+  __DATA_CONST.__objc_selrefs: 0x2680
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0xf0
   __DATA_CONST.__objc_arraydata: 0x128

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  Functions: 1467
-  Symbols:   2761
-  CStrings:  2164
+  Functions: 1469
+  Symbols:   2763
+  CStrings:  2168
 
Symbols:
+ +[UAFCommonUtilities acquireRunningBoardAssertion:]
+ +[UAFCommonUtilities releaseRunningBoardAssertion:]
CStrings:
+ "%s Error invalidating RB assertion: %{public}@"
+ "%s Unable to acquire RB assertion '%{public}@': %{public}@"
+ "+[UAFCommonUtilities acquireRunningBoardAssertion:]"
+ "+[UAFCommonUtilities releaseRunningBoardAssertion:]"
+ "UAF asset set lock"
+ "UAFAssetAccess"
- "FinishTaskUninterruptable"
- "com.apple.common"
```
