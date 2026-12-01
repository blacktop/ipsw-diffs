## MediaSuggester

> `/System/Library/PrivateFrameworks/MediaSuggester.framework/MediaSuggester`

```diff

-99.0.0.0.0
-  __TEXT.__text: 0x80068
+99.0.1.0.0
+  __TEXT.__text: 0x80830
   __TEXT.__objc_methlist: 0x10ac
   __TEXT.__const: 0x38a0
   __TEXT.__cstring: 0x2194

   __TEXT.__swift5_reflstr: 0x1636
   __TEXT.__swift5_assocty: 0x718
   __TEXT.__swift5_capture: 0x1f28
-  __TEXT.__oslogstring: 0x255c
+  __TEXT.__oslogstring: 0x258c
   __TEXT.__swift5_proto: 0x1cc
   __TEXT.__swift5_types: 0x10c
   __TEXT.__swift5_fieldmd: 0xe84

   __TEXT.__swift_as_ret: 0x154
   __TEXT.__swift_as_cont: 0x278
   __TEXT.__swift5_protos: 0x4
-  __TEXT.__unwind_info: 0x2608
-  __TEXT.__eh_frame: 0x387c
+  __TEXT.__unwind_info: 0x2630
+  __TEXT.__eh_frame: 0x389c
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x80
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xbc8
+  __DATA_CONST.__objc_selrefs: 0xbd8
   __DATA_CONST.__objc_protorefs: 0x40
-  __DATA_CONST.__got: 0x638
+  __DATA_CONST.__got: 0x640
   __AUTH_CONST.__const: 0x6130
   __AUTH_CONST.__objc_const: 0x3900
   __AUTH_CONST.__auth_got: 0xc50

   - /System/Library/Frameworks/Intents.framework/Intents
   - /System/Library/Frameworks/Security.framework/Security
   - /System/Library/PrivateFrameworks/AeroML.framework/AeroML
+  - /System/Library/PrivateFrameworks/AppProtection.framework/AppProtection
   - /System/Library/PrivateFrameworks/BiomeLibrary.framework/BiomeLibrary
   - /System/Library/PrivateFrameworks/BiomeStreams.framework/BiomeStreams
   - /System/Library/PrivateFrameworks/CascadeSets.framework/CascadeSets

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 3929
-  Symbols:   345
-  CStrings:  407
+  Functions: 3936
+  Symbols:   346
+  CStrings:  408
 
Symbols:
+ _OBJC_CLASS_$_APApplication
CStrings:
+ "App Protection excludes %ld app(s) from media suggestions"
+ "No available bundleIDs after the excluded apps filter, returning empty array"
- "No available bundleIDs after the Siri excluded apps filter, returning empty array"
```
