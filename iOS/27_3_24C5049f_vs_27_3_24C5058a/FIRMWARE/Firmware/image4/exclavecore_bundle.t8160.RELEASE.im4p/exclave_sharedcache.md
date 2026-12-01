## exclave_sharedcache

> `Firmware/image4/exclavecore_bundle.t8160.RELEASE.im4p/exclave_sharedcache`

### Sections with Same Size but Changed Content

- `__TEXT.__swift5_typeref`
- `__TEXT.__swift5_assocty`
- `__TEXT.__swift5_protos`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift5_types`
- `__TEXT.__swift5_types2`
- `__TEXT.__swift5_capture`
- `__TEXT.__swift5_mpenum`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__TEXT.__swift5_entry`
- `__TEXT.__chain_fixups`
- `__DATA.__TIGHTBEAM_VT`
- `__DATA.__TIGHTBEAM`
- `__DATA.__mod_init_func`
- `__DATA.__auth_ptr`
- `__DATA.__shared_cache`
- `__DATA.__got`
- `__PDATA.__auth_ptr`
- `__PDATA.__data`
- `__PDATA.__shared_cache`

```diff

 1777.60.18.0.1
-  __TEXT.__text: 0xfa8224
+  __TEXT.__text: 0xfaeff8
   __TEXT.__lcxx_override: 0xd0
-  __TEXT.__cstring: 0xba171
-  __TEXT.__const: 0x2271a4
+  __TEXT.__cstring: 0xba261
+  __TEXT.__const: 0x2271d4
   __TEXT.__swift5_typeref: 0x33426
-  __TEXT.__swift5_reflstr: 0x56898
+  __TEXT.__swift5_reflstr: 0x56888
   __TEXT.__swift5_assocty: 0x10498
-  __TEXT.__swift5_fieldmd: 0x906ec
-  __TEXT.__constg_swiftt: 0x89e64
+  __TEXT.__swift5_fieldmd: 0x906e0
+  __TEXT.__constg_swiftt: 0x89e48
   __TEXT.__swift5_protos: 0x14f0
   __TEXT.__swift5_proto: 0xcea4
   __TEXT.__swift5_types: 0x85dc
   __TEXT.__swift5_types2: 0xc4
-  __TEXT.__swift5_builtin: 0x2c74
+  __TEXT.__swift5_builtin: 0x2c60
   __TEXT.__swift5_capture: 0x33f4
   __TEXT.__objc_methtype: 0x576
   __TEXT.__swift5_mpenum: 0x103c

   __TEXT.__term_offsets: 0x0
   __TEXT.__thread_starts: 0x0
   __TEXT.__chain_fixups: 0x178
-  __TEXT.__eh_frame: 0x86cb0
+  __TEXT.__eh_frame: 0x86d20
   __DATA.__TIGHTBEAM_VT: 0x1560
   __DATA.__TIGHTBEAM: 0x598
-  __DATA.__const: 0x121400
-  __DATA.__data: 0xa8248
+  __DATA.__const: 0x1213e8
+  __DATA.__data: 0xa8240
   __DATA.__mod_init_func: 0x40
   __DATA.__ENDPOINTS: 0x1cb39
   __DATA.__auth_ptr: 0xb9e8

   __DATA.__thread_bss: 0x30
   __DATA.__common: 0x5de2
   __PDATA.__auth_ptr: 0x280
-  __PDATA.__const: 0x6910
+  __PDATA.__const: 0x69a0
   __PDATA.__objc_imageinfo: 0x8
   __PDATA.__mod_init_func: 0x18
   __PDATA.__data: 0x2af0
Functions:
~ sub_808de84 : 174524 -> 176156
~ sub_80b89b8 -> sub_80b9018 : 200 -> 232
~ sub_8118498 -> sub_8118b18 : 180704 -> 181148
~ sub_81bf0bc -> sub_81bf8f8 : 31816 -> 30872
~ sub_81c6db4 -> sub_81c7240 : 4320 -> 4332
~ sub_81c7e94 -> sub_81c832c : 113060 -> 113132
~ sub_81eaca4 -> sub_81eb184 : 34872 -> 34928
~ sub_81f34dc -> sub_81f39f4 : 78848 -> 78976
~ sub_8206bc8 -> sub_8207160 : 30576 -> 30624
~ sub_820e338 -> sub_820e900 : 1588 -> 1612
~ sub_820e96c -> sub_820ef4c : 324 -> 180
~ sub_820eab0 -> sub_820f000 : 7620 -> 7764
~ sub_821e840 -> sub_821ee20 : 62872 -> 62952
~ sub_822ddd8 -> sub_822e408 : 405340 -> 408924
~ sub_8290d34 -> sub_8292164 : 82420 -> 82812
~ sub_82a4f28 -> sub_82a64e0 : 69076 -> 69468
~ sub_82b7bf4 -> sub_82b9334 : 901524 -> 902944
~ sub_8393d88 -> sub_8395a54 : 475792 -> 479208
~ sub_8408134 -> sub_840ab58 : 675664 -> 680300
~ sub_84ad084 -> sub_84b0cc4 : 845988 -> 849664
~ sub_857d0e8 -> sub_8581b84 : 15252 -> 16200
~ sub_8580dcc -> sub_8585c1c : 465292 -> 466856
~ sub_85f4e8c -> sub_85fa2f8 : 1432680 -> 1433264
~ sub_8753034 -> sub_87586e8 : 931528 -> 932884
~ sub_88366fc -> sub_883c2fc : 9816 -> 9836
~ sub_8859a88 -> sub_885f69c : 10976 -> 10964
~ sub_887d110 -> sub_8882d18 : 95872 -> 96180
~ sub_8894790 -> sub_889a4cc : 1356 -> 1324
~ sub_8897524 -> sub_889d240 : 6336 -> 6592
~ sub_8898de4 -> sub_889ec00 : 332 -> 24
~ sub_8898f30 -> sub_889ec18 : 24 -> 344
~ sub_8898f48 -> sub_889ed70 : 1300 -> 1320
~ sub_889945c -> sub_889f298 : 373956 -> 374592
~ sub_8aa4548 -> sub_8aaa600 : 96 -> 84
~ sub_8aae934 -> sub_8ab49e0 : 725012 -> 725640
~ sub_8b7a708 -> sub_8b80a28 : 101852 -> 101872
~ sub_8c2e13c -> sub_8c34470 : 5524 -> 5360
~ sub_8dbdea4 -> sub_8dc4134 : 1985028 -> 1988008
~ sub_8fa28a8 -> sub_8fa96dc : 12224 -> 12124
CStrings:
+ "@(#)VERSION:ExclaveOS Image4 Framework Version 7.0.0: Tue Nov 17 20:05:48 PST 2026; root:AppleImage4_exclavecore-374~20459/ExclaveImage4/RELEASE_ARM64E"
+ "Build Date: Tue Nov 17 19:45:22 PST 2026"
+ "ExclaveCameraSISP-20.207"
+ "ExclaveOS Image4 Framework Version 7.0.0: Tue Nov 17 20:05:48 PST 2026; root:AppleImage4_exclavecore-374~20459/ExclaveImage4/RELEASE_ARM64E"
+ "No init endpoint for asid "
+ "Tightbeam array count overflows the array allocation size"
+ "getOrAllocateComponentResourceCapFromEdge(edge:permissions:)"
+ "init(indirectTag:cap:compBadge:clientNotificationType:)"
- "@(#)VERSION:ExclaveOS Image4 Framework Version 7.0.0: Tue Nov 10 02:06:38 PST 2026; root:AppleImage4_exclavecore-374~20321/ExclaveImage4/RELEASE_ARM64E"
- "Build Date: Tue Nov 10 01:46:21 PST 2026"
- "ExclaveCameraSISP-20.206"
- "ExclaveOS Image4 Framework Version 7.0.0: Tue Nov 10 02:06:38 PST 2026; root:AppleImage4_exclavecore-374~20321/ExclaveImage4/RELEASE_ARM64E"
- "getOrAllocateComponentResourceCapFromEdge(edge:)"
- "init(indirectTag:cap:identifier:compBadge:clientNotificationType:)"
- "mtx_lock() failed"
- "mtx_unlock() failed"
```
