## exclave_roottask

> `Firmware/image4/exclavecore_bundle.t8160.RELEASE.restore.im4p/exclave_roottask`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__TEXT.__swift5_capture`
- `__TEXT.__swift5_entry`
- `__TEXT.__swift5_assocty`
- `__TEXT.__swift5_builtin`
- `__TEXT.__swift5_mpenum`
- `__TEXT.__swift5_protos`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift5_types2`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__TEXT.__chain_fixups`
- `__DATA.__data`
- `__DATA.__shared_cache`
- `__DATA.__mod_init_func`
- `__DATA.__auth_ptr`
- `__DATA.__got`
- `__DATA.__thread_vars`

```diff

-1490.60.7.0.0
-  __TEXT.__text: 0x4ee040
+1490.62.3.0.0
+  __TEXT.__text: 0x4ee9dc
   __TEXT.__lcxx_override: 0xd0
   __TEXT.__const: 0xf2930
-  __TEXT.__cstring: 0x3dc0c
-  __TEXT.__swift5_typeref: 0xd148
+  __TEXT.__cstring: 0x3dd4c
+  __TEXT.__swift5_typeref: 0xd158
   __TEXT.__swift5_capture: 0x15c4
   __TEXT.__swift5_entry: 0x8
   __TEXT.__swift5_reflstr: 0xb3ec
   __TEXT.__swift5_assocty: 0x7448
-  __TEXT.__swift5_fieldmd: 0x12724
-  __TEXT.__constg_swiftt: 0x16580
+  __TEXT.__swift5_fieldmd: 0x12734
+  __TEXT.__constg_swiftt: 0x1659c
   __TEXT.__swift5_builtin: 0xeec
   __TEXT.__swift5_mpenum: 0x534
   __TEXT.__swift5_protos: 0x49c
   __TEXT.__swift5_proto: 0x2ecc
-  __TEXT.__swift5_types: 0x15ac
+  __TEXT.__swift5_types: 0x15b0
   __TEXT.__swift5_types2: 0x58
   __TEXT.__objc_methtype: 0x246
   __TEXT.__swift_as_entry: 0x230

   __TEXT.__term_offsets: 0x0
   __TEXT.__thread_starts: 0x0
   __TEXT.__chain_fixups: 0x80
-  __TEXT.__eh_frame: 0x22434
+  __TEXT.__eh_frame: 0x2241c
   __DATA.__data: 0xd020
   __DATA.__shared_cache: 0x70
   __DATA.__mod_init_func: 0x58
   __DATA.__auth_ptr: 0x1188
-  __DATA.__const: 0x35a30
+  __DATA.__const: 0x35a80
   __DATA.__ENDPOINTS: 0xa46
   __DATA.__DEVICETREE: 0x30
   __DATA.__got: 0x190

   __PDATA.__shared_cache: 0x0
   Functions: 841
   Symbols:   29
-  CStrings:  6125
+  CStrings:  6127
 
Functions:
~ sub_c0067cdc : 238884 -> 239092
~ sub_c00cdcdc -> sub_c00cddac : 32316 -> 31372
~ sub_c00d5bc8 -> sub_c00d58e8 : 4304 -> 4316
~ sub_c00d6c98 -> sub_c00d69c4 : 113456 -> 113516
~ sub_c00f9e6c -> sub_c00f9bd4 : 30412 -> 30468
~ sub_c0101538 -> sub_c01012d8 : 78964 -> 79092
~ sub_c0114c98 -> sub_c0114ab8 : 30492 -> 30540
~ sub_c011c3b4 -> sub_c011c204 : 1588 -> 1612
~ sub_c011c9e8 -> sub_c011c850 : 324 -> 180
~ sub_c011cb2c -> sub_c011c904 : 7676 -> 7820
~ sub_c012ca28 -> sub_c012c890 : 63060 -> 63140
~ sub_c013c07c -> sub_c013bf34 : 97228 -> 98324
~ sub_c015b448 -> sub_c015b748 : 481440 -> 483084
~ sub_c038227c -> sub_c0382be8 : 60 -> 72
~ sub_c0382314 -> sub_c0382c8c : 132 -> 120
~ sub_c03826cc -> sub_c0383038 : 240 -> 228
~ sub_c04df68c -> sub_c04dffec : 59452 -> 59512
~ sub_c04edec8 -> sub_c04ee864 : 4984 -> 4988
CStrings:
+ "No init endpoint for asid "
+ "Tightbeam array count overflows the array allocation size"
+ "getOrAllocateComponentResourceCapFromEdge(edge:permissions:)"
+ "init(indirectTag:cap:compBadge:clientNotificationType:)"
- "getOrAllocateComponentResourceCapFromEdge(edge:)"
- "init(indirectTag:cap:identifier:compBadge:clientNotificationType:)"
```
