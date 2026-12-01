## nanoregistryd

> `/usr/libexec/nanoregistryd`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__gcc_except_tab`
- `__TEXT.__cstring`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_typeref`
- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_intobj`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-1075.17.4.0.0
-  __TEXT.__text: 0x102814
+1075.17.4.1.0
+  __TEXT.__text: 0x102a5c
   __TEXT.__auth_stubs: 0x1480
   __TEXT.__objc_stubs: 0x113e0
   __TEXT.__objc_methlist: 0xddac

   __TEXT.__gcc_except_tab: 0x1db0
   __TEXT.__objc_methname: 0x1cdb9
   __TEXT.__cstring: 0xe557
-  __TEXT.__oslogstring: 0x16c48
+  __TEXT.__oslogstring: 0x16c98
   __TEXT.__objc_classname: 0x22c5
   __TEXT.__objc_methtype: 0x4c68
   __TEXT.__dlopen_cstrs: 0xef

   - /usr/lib/swift/libswiftos.dylib
   Functions: 5929
   Symbols:   781
-  CStrings:  8781
+  CStrings:  8782
 
Symbols:
+ _swift_release_x19
- _swift_release_x28
Functions:
~ sub_1000fb1e8 : 2376 -> 2960
CStrings:
+ "25"
+ "EPSagaTransactionRemoveSecurePairing: not secure paired, nothing to do"
+ "NanoRegistry-1075.17.4.1"
- "35"
- "NanoRegistry-1075.17.4"
```
