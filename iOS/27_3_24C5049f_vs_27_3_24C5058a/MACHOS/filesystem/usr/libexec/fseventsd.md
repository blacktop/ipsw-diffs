## fseventsd

> `/usr/libexec/fseventsd`

### Sections with Same Size but Changed Content

- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`

```diff

-1433.60.1.0.0
-  __TEXT.__text: 0x16dd4
-  __TEXT.__auth_stubs: 0xdd0
+1433.60.1.0.1
+  __TEXT.__text: 0x16e44
+  __TEXT.__auth_stubs: 0xde0
   __TEXT.__cstring: 0xf1d
   __TEXT.__const: 0x168
-  __TEXT.__oslogstring: 0x326a
-  __TEXT.__unwind_info: 0x628
+  __TEXT.__oslogstring: 0x32c6
+  __TEXT.__unwind_info: 0x630
   __DATA_CONST.__const: 0x318
   __DATA_CONST.__cfstring: 0x4c0
-  __DATA_CONST.__auth_got: 0x6e8
+  __DATA_CONST.__auth_got: 0x6f0
   __DATA_CONST.__got: 0xb0
   __DATA_CONST.__auth_ptr: 0x10
   __DATA.__data: 0x232

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libbsm.0.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 393
-  Symbols:   247
+  Functions: 394
+  Symbols:   248
   CStrings:  473
 
Symbols:
+ _memchr
CStrings:
+ "%s: invalid exclude_path_offsets or unterminated path in exclude_paths_blob (exclude_paths_blobCnt(%d))"
+ "%s: invalid path_offsets or unterminated path in paths_blob (paths_blobCnt(%d))"
+ "%s: num_paths(%d) > MAX_NUM_PATHS || num_exclude_paths(%d) > FSEVENTS_MAX_EXCLUSION_PATHS"
- "%s: exclude_path_offsets[%d] > exclude_paths_blobCnt(%d)"
- "%s: num_paths(%d) > MAX_NUM_PATHS || num_exclude_paths(%d) > MAX_NUM_PATHS*PATH_MAX"
- "%s: path_offsets[%d] > paths_blobCnt(%d)"
```
