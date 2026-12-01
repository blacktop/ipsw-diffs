## modelmanagerd

> `/usr/libexec/modelmanagerd`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__swift5_entry`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_builtin`
- `__TEXT.__swift5_fieldmd`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift5_assocty`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`

```diff

-714.60.17.0.0
-  __TEXT.__text: 0x1af430
-  __TEXT.__auth_stubs: 0x40a0
+714.60.18.0.0
+  __TEXT.__text: 0x1b0618
+  __TEXT.__auth_stubs: 0x4100
   __TEXT.__objc_stubs: 0x700
   __TEXT.__objc_methlist: 0x1c0
-  __TEXT.__const: 0x6996
-  __TEXT.__swift5_typeref: 0x2949
+  __TEXT.__const: 0x69d6
+  __TEXT.__swift5_typeref: 0x2977
   __TEXT.__cstring: 0x2010
-  __TEXT.__swift5_capture: 0x2800
-  __TEXT.__oslogstring: 0xa639
+  __TEXT.__swift5_capture: 0x2814
+  __TEXT.__oslogstring: 0xa6a9
   __TEXT.__swift5_entry: 0x8
   __TEXT.__constg_swiftt: 0x2ec4
   __TEXT.__swift5_builtin: 0x3c

   __TEXT.__swift5_proto: 0x318
   __TEXT.__swift5_protos: 0x94
   __TEXT.__swift5_assocty: 0x1b8
-  __TEXT.__unwind_info: 0x78d8
-  __TEXT.__eh_frame: 0x172ec
-  __DATA_CONST.__const: 0x8af0
+  __TEXT.__unwind_info: 0x78f0
+  __TEXT.__eh_frame: 0x172f4
+  __DATA_CONST.__const: 0x8b40
   __DATA_CONST.__objc_classlist: 0x1c0
   __DATA_CONST.__objc_protolist: 0x70
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_protorefs: 0x38
-  __DATA_CONST.__auth_got: 0x2058
-  __DATA_CONST.__got: 0xf88
-  __DATA_CONST.__auth_ptr: 0xd98
+  __DATA_CONST.__auth_got: 0x2088
+  __DATA_CONST.__got: 0xfc0
+  __DATA_CONST.__auth_ptr: 0xdb8
   __DATA.__objc_const: 0x4540
   __DATA.__objc_selrefs: 0x2a0
   __DATA.__objc_data: 0x7a0
-  __DATA.__data: 0x6620
+  __DATA.__data: 0x6660
   __DATA.__common: 0x6b8
   - /System/Library/Frameworks/CoreFoundation.framework/CoreFoundation
   - /System/Library/Frameworks/CoreServices.framework/CoreServices

   - /usr/lib/swift/libswift_DarwinFoundation3.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 9442
-  Symbols:   1748
-  CStrings:  1253
+  Functions: 9451
+  Symbols:   1764
+  CStrings:  1255
 
Symbols:
+ _$s20ModelManagerServices10IPCSessionMp
+ _$s20ModelManagerServices22TaskCancellableMessageO04wrapF0yACyxGxFZ
+ _$s20ModelManagerServices22TaskCancellableMessageOMn
+ _$s20ModelManagerServices22TaskCancellableMessageOyxGSEAAMc
+ _$s20ModelManagerServices27InferenceProviderXPCRequestO18IsVersionSupportedV16codableEnumValueACvg
+ _$s20ModelManagerServices27InferenceProviderXPCRequestO18IsVersionSupportedV7versionAeA0H0V_tcfC
+ _$s20ModelManagerServices27InferenceProviderXPCRequestO18IsVersionSupportedV8ResponseVMa
+ _$s20ModelManagerServices27InferenceProviderXPCRequestO18IsVersionSupportedV8ResponseVMn
+ _$s20ModelManagerServices27InferenceProviderXPCRequestO18IsVersionSupportedV8ResponseVSEAAMc
+ _$s20ModelManagerServices27InferenceProviderXPCRequestO18IsVersionSupportedV8ResponseVSeAAMc
+ _$s20ModelManagerServices27InferenceProviderXPCRequestO18IsVersionSupportedVMa
+ _$s20ModelManagerServices27InferenceProviderXPCRequestOMa
+ _$s20ModelManagerServices27InferenceProviderXPCRequestOMn
+ _$s20ModelManagerServices27InferenceProviderXPCRequestOSEAAMc
+ _$s20ModelManagerServices27InferenceProviderXPCRequestOSeAAMc
+ _$s3XPC10XPCSessionC8sendSyncyq_xKSERzSeR_r0_lFTj
CStrings:
+ "Pushing InferenceProvider launch at %s"
+ "Pushing InferenceProvider launch at %s failed: %@"
```
