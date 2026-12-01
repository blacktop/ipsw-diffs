## com.apple.iokit.IOMobileGraphicsFamily-DCP

> `com.apple.iokit.IOMobileGraphicsFamily-DCP`

```diff

-700.51.12.0.0
-  __TEXT.__cstring: 0x595a
+700.51.12.3.0
+  __TEXT.__cstring: 0x5a27
   __TEXT.__const: 0x3588
-  __TEXT_EXEC.__text: 0x2b7f0
-  __TEXT_EXEC.__auth_stubs: 0xf20
+  __TEXT_EXEC.__text: 0x2b9e8
+  __TEXT_EXEC.__auth_stubs: 0xf40
   __DATA.__data: 0xe8
   __DATA.__common: 0x2720
   __DATA_CONST.__mod_init_func: 0x30

   __DATA_CONST.__const: 0x1e90
   __DATA_CONST.__kalloc_type: 0x8c0
   __DATA_CONST.__kalloc_var: 0x2d0
-  __DATA_CONST.__auth_got: 0x790
+  __DATA_CONST.__auth_got: 0x7a0
   __DATA_CONST.__got: 0x138
   __DATA_CONST.__auth_ptr: 0x8
-  Functions: 803
+  Functions: 804
   Symbols:   0
-  CStrings:  521
+  CStrings:  524
 
Functions:
~ __ZN21IOMobileFramebufferAP21swap_submit_with_tagsEP12IOMFBSwapRecP12IOUserClientjPj : 5652 -> 5868
+ sub_fffffe000a2cb770
CStrings:
+ "\"IOMFB: swap %u blit[%u] rect out of surface bounds\" @%s:%d"
+ "swap %u blit[%u] rect out of bounds, rejecting: src surf %u [%d %d %d %d] dst [%d %d %d %d]"
+ "swap %u blit[%u] src surface %u not found, rejecting"
```
