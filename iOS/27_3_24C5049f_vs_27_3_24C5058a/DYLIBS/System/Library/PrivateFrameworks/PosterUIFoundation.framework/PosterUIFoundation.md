## PosterUIFoundation

> `/System/Library/PrivateFrameworks/PosterUIFoundation.framework/PosterUIFoundation`

```diff

-355.3.12.0.0
-  __TEXT.__text: 0x97a08
-  __TEXT.__objc_methlist: 0xb0a4
+355.3.13.201.0
+  __TEXT.__text: 0x97a34
+  __TEXT.__objc_methlist: 0xb0b4
   __TEXT.__const: 0xe44
   __TEXT.__cstring: 0x6be3
   __TEXT.__oslogstring: 0x4491

   __DATA_CONST.__objc_catlist: 0xe8
   __DATA_CONST.__objc_protolist: 0x1d0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x5c38
+  __DATA_CONST.__objc_selrefs: 0x5c40
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0x430
   __DATA_CONST.__objc_arraydata: 0x1a60

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 4294
-  Symbols:   7719
+  Functions: 4295
+  Symbols:   7720
   CStrings:  1584
 
Symbols:
+ -[_PUIPosterEnqueuedSnapshot extendPathValidityForExecution]
Functions:
~ -[PUIPosterSnapshotter _mainQueue_executeNextSnapshotIfPossible] : 904 -> 912
~ -[_PUIPosterEnqueuedSnapshot initWithRequest:destinationProvider:completion:] : 592 -> 544
~ -[PUIPosterSnapshotter installRequestAsActive:completion:] : 300 -> 308
+ -[_PUIPosterEnqueuedSnapshot extendPathValidityForExecution]
```
