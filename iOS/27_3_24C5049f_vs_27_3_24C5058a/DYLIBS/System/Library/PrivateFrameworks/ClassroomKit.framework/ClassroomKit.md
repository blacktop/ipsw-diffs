## ClassroomKit

> `/System/Library/PrivateFrameworks/ClassroomKit.framework/ClassroomKit`

```diff

-148.60.6.0.0
-  __TEXT.__text: 0xb0224
-  __TEXT.__objc_methlist: 0x1331c
+148.62.1.0.0
+  __TEXT.__text: 0xb0594
+  __TEXT.__objc_methlist: 0x13394
   __TEXT.__const: 0x1c0
-  __TEXT.__cstring: 0x8d5a
+  __TEXT.__cstring: 0x8da3
   __TEXT.__oslogstring: 0x4d2e
   __TEXT.__gcc_except_tab: 0x768
   __TEXT.__ustring: 0x37e

   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x2a38
+  __DATA_CONST.__const: 0x2a40
   __DATA_CONST.__objc_classlist: 0xf48
   __DATA_CONST.__objc_catlist: 0xd0
   __DATA_CONST.__objc_protolist: 0x458
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x7100
+  __DATA_CONST.__objc_selrefs: 0x7120
   __DATA_CONST.__objc_protorefs: 0x80
   __DATA_CONST.__objc_superrefs: 0xc28
   __DATA_CONST.__objc_arraydata: 0x288
   __DATA_CONST.__got: 0x1308
   __AUTH_CONST.__const: 0x1960
-  __AUTH_CONST.__cfstring: 0x9160
-  __AUTH_CONST.__objc_const: 0x27540
+  __AUTH_CONST.__cfstring: 0x91a0
+  __AUTH_CONST.__objc_const: 0x27640
   __AUTH_CONST.__objc_dictobj: 0x370
   __AUTH_CONST.__objc_intobj: 0x318
   __AUTH_CONST.__objc_arrayobj: 0x30
   __AUTH_CONST.__auth_got: 0x0
   __AUTH.__objc_data: 0x72b0
-  __DATA.__objc_ivar: 0x12a4
+  __DATA.__objc_ivar: 0x12b8
   __DATA.__data: 0x3428
   __DATA_DIRTY.__objc_data: 0x2620
   __DATA_DIRTY.__bss: 0x650

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libarchive.2.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 6527
-  Symbols:   12530
-  CStrings:  1687
+  Functions: 6537
+  Symbols:   12546
+  CStrings:  1689
 
Symbols:
+ -[CRKDevice appLockedApplications]
+ -[CRKDevice setAppLockedApplications:]
+ -[CRKGuidedBrowsingRequest addsToExistingAppLock]
+ -[CRKGuidedBrowsingRequest setAddsToExistingAppLock:]
+ -[CRKOpenAppRequest addsToExistingAppLock]
+ -[CRKOpenAppRequest setAddsToExistingAppLock:]
+ -[CRKOpenURLRequest addsToExistingAppLock]
+ -[CRKOpenURLRequest setAddsToExistingAppLock:]
+ -[CRKStartAppLockRequest addsToExistingAppLock]
+ -[CRKStartAppLockRequest setAddsToExistingAppLock:]
+ _CRKDeviceAppLockedApplicationsKey
+ _OBJC_IVAR_$_CRKDevice._appLockedApplications
+ _OBJC_IVAR_$_CRKGuidedBrowsingRequest._addsToExistingAppLock
+ _OBJC_IVAR_$_CRKOpenAppRequest._addsToExistingAppLock
+ _OBJC_IVAR_$_CRKOpenURLRequest._addsToExistingAppLock
+ _OBJC_IVAR_$_CRKStartAppLockRequest._addsToExistingAppLock
CStrings:
+ "<%@: %p { configuration = %@, lockInApp = %@, addsToExistingAppLock = %@ }>"
+ "addsToExistingAppLock"
+ "appLockedApplications"
- "<%@: %p { configuration = %@, lockInApp = %@ }>"
```
