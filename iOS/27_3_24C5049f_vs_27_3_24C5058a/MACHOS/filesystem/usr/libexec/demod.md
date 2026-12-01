## demod

> `/usr/libexec/demod`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__TEXT.__gcc_except_tab`
- `__TEXT.__swift5_typeref`
- `__TEXT.__swift5_capture`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_fieldmd`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__TEXT.__swift5_assocty`
- `__TEXT.__swift5_builtin`
- `__TEXT.__swift5_proto`
- `__TEXT.__unwind_info`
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
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

   __TEXT.__text: 0x1048a8
   __TEXT.__auth_stubs: 0x2670
   __TEXT.__objc_stubs: 0x1c220
-  __TEXT.__objc_methlist: 0xdedc
+  __TEXT.__objc_methlist: 0xdee4
   __TEXT.__const: 0x6c0
   __TEXT.__cstring: 0x11abc
   __TEXT.__objc_classname: 0x191a
   __TEXT.__objc_methtype: 0x4151
   __TEXT.__gcc_except_tab: 0x4b54
   __TEXT.__oslogstring: 0x1e20c
-  __TEXT.__objc_methname: 0x22070
+  __TEXT.__objc_methname: 0x220a5
   __TEXT.__swift5_typeref: 0x278
   __TEXT.__swift5_capture: 0x19c
   __TEXT.__constg_swiftt: 0x80

   __DATA_CONST.__auth_got: 0x1348
   __DATA_CONST.__got: 0x1258
   __DATA_CONST.__auth_ptr: 0x230
-  __DATA.__objc_const: 0x19cd0
-  __DATA.__objc_selrefs: 0x84f0
+  __DATA.__objc_const: 0x19cd8
+  __DATA.__objc_selrefs: 0x84f8
   __DATA.__objc_ivar: 0xb68
   __DATA.__objc_data: 0x4940
   __DATA.__data: 0x2b08

   - /usr/lib/swift/libswiftsimd.dylib
   Functions: 6324
   Symbols:   1251
-  CStrings:  11235
+  CStrings:  11236
 
CStrings:
+ "homeDidSetHasOwnerAcknowledgedHomePodSiriOnboarding:"
```
