## uarpd

> `/usr/libexec/uarpd`

### Sections with Same Size but Changed Content

- `__TEXT.__gcc_except_tab`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__got`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-1587.60.14.0.0
-  __TEXT.__text: 0xa4b74
+1587.62.2.0.0
+  __TEXT.__text: 0xa534c
   __TEXT.__auth_stubs: 0xab0
-  __TEXT.__objc_stubs: 0xad80
-  __TEXT.__objc_methlist: 0x8a48
-  __TEXT.__objc_methname: 0xfb54
+  __TEXT.__objc_stubs: 0xae80
+  __TEXT.__objc_methlist: 0x8a88
+  __TEXT.__objc_methname: 0xfc53
   __TEXT.__objc_classname: 0x1d25
-  __TEXT.__cstring: 0xb6fe
+  __TEXT.__cstring: 0xb7b1
   __TEXT.__objc_methtype: 0x2b3a
   __TEXT.__const: 0x138
   __TEXT.__gcc_except_tab: 0x208
-  __TEXT.__oslogstring: 0x98e8
-  __TEXT.__unwind_info: 0x32f0
-  __DATA_CONST.__const: 0x1130
-  __DATA_CONST.__cfstring: 0x5720
+  __TEXT.__oslogstring: 0x9988
+  __TEXT.__unwind_info: 0x3308
+  __DATA_CONST.__const: 0x1138
+  __DATA_CONST.__cfstring: 0x5760
   __DATA_CONST.__objc_classlist: 0x610
   __DATA_CONST.__objc_catlist: 0x18
   __DATA_CONST.__objc_protolist: 0x70

   __DATA_CONST.__objc_dictobj: 0x28
   __DATA_CONST.__auth_got: 0x568
   __DATA_CONST.__got: 0x668
-  __DATA.__objc_const: 0x10ab0
-  __DATA.__objc_selrefs: 0x3398
-  __DATA.__objc_ivar: 0xb90
+  __DATA.__objc_const: 0x10ae0
+  __DATA.__objc_selrefs: 0x33d8
+  __DATA.__objc_ivar: 0xb94
   __DATA.__objc_data: 0x3ca0
   __DATA.__data: 0x548
   - /System/Library/Frameworks/CoreFoundation.framework/CoreFoundation

   - /usr/lib/libcompression.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libpcap.A.dylib
-  Functions: 4037
+  Functions: 4046
   Symbols:   243
-  CStrings:  5123
+  CStrings:  5142
 
CStrings:
+ "%s: %@ is not under %@, skipping cleanup"
+ "%s: Failed to remove TMAP ingestion folder at %@, error is %@"
+ "%s: cannot remove %@, error %@"
+ "%s: tempFolderPath is nil"
+ "-[UARPHostManager clearTMAPIngestionFolder]"
+ "-[UARPHostManager createTempFolderTMAPIngestion:error:]"
+ "-[UARPSuperBinaryLayer3 cleanupFilesAndFolder]"
+ "T@\"NSString\",C,V_tmapIngestionFolder"
+ "TmapIngestionFolder"
+ "_tmapIngestionFolder"
+ "cleanupFilesAndFolder"
+ "clearTMAPIngestionFolder"
+ "contentsOfDirectoryAtPath:error:"
+ "createTempFolderTMAPIngestion:error:"
+ "hasPrefix:"
+ "setTmapIngestionFolder:"
+ "stringByAppendingString:"
+ "tmapIngestionFolder"
+ "tmapingestion"
```
