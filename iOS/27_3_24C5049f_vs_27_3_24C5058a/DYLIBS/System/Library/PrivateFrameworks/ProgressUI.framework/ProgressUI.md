## ProgressUI

> `/System/Library/PrivateFrameworks/ProgressUI.framework/ProgressUI`

```diff

-2858.1.6.0.0
-  __TEXT.__text: 0x3b40
-  __TEXT.__objc_methlist: 0x49c
+2858.1.6.100.0
+  __TEXT.__text: 0x3de4
+  __TEXT.__objc_methlist: 0x494
   __TEXT.__const: 0x208
   __TEXT.__gcc_except_tab: 0xbc
-  __TEXT.__cstring: 0xb83
+  __TEXT.__cstring: 0xbf1
   __TEXT.__unwind_info: 0x178
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0

   __DATA_CONST.__objc_superrefs: 0x8
   __DATA_CONST.__got: 0x110
   __AUTH_CONST.__const: 0x60
-  __AUTH_CONST.__cfstring: 0x7c0
+  __AUTH_CONST.__cfstring: 0x800
   __AUTH_CONST.__objc_const: 0xb50
   __AUTH_CONST.__auth_got: 0x0
   __DATA.__objc_ivar: 0x8c

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 68
+  Functions: 69
   Symbols:   297
-  CStrings:  101
+  CStrings:  103
 
Symbols:
+ -[PUIEnvironment deviceTreeRotationForDisplay:]
+ GCC_except_table26
+ __PUICopyDeviceTreeSInt32
- +[PUIProgressWindow _rotationDegreesForDisplay:]
- GCC_except_table27
- _fmodf
CStrings:
+ "PUIProgressWindow target display %@ id %u rotation %@ (device tree %@, nativeOrientation %@)"
+ "display-rotation"
```
