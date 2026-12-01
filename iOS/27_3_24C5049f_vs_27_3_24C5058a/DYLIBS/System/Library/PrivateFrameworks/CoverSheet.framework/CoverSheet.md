## CoverSheet

> `/System/Library/PrivateFrameworks/CoverSheet.framework/CoverSheet`

```diff

-159.3.14.0.0
-  __TEXT.__text: 0x19e378
+159.3.14.203.0
+  __TEXT.__text: 0x19e37c
   __TEXT.__objc_methlist: 0x1772c
   __TEXT.__const: 0x4614
   __TEXT.__cstring: 0xd2eb
-  __TEXT.__oslogstring: 0x9015
+  __TEXT.__oslogstring: 0x9029
   __TEXT.__gcc_except_tab: 0x1140
   __TEXT.__ustring: 0x98
   __TEXT.__dlopen_cstrs: 0x108

   __DATA_CONST.__objc_catlist: 0x40
   __DATA_CONST.__objc_protolist: 0x698
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xd240
+  __DATA_CONST.__objc_selrefs: 0xd238
   __DATA_CONST.__objc_protorefs: 0x30
   __DATA_CONST.__objc_superrefs: 0x618
   __DATA_CONST.__objc_arraydata: 0x1098
   __DATA_CONST.__got: 0x15c8
   __AUTH_CONST.__const: 0xd50
   __AUTH_CONST.__cfstring: 0xd1a0
-  __AUTH_CONST.__objc_const: 0x3e7e8
+  __AUTH_CONST.__objc_const: 0x3e808
   __AUTH_CONST.__objc_arrayobj: 0x1278
   __AUTH_CONST.__objc_intobj: 0x450
   __AUTH_CONST.__objc_doubleobj: 0x6a0
   __AUTH_CONST.__auth_got: 0xd78
   __AUTH.__objc_data: 0x10e0
-  __DATA.__objc_ivar: 0x1d68
+  __DATA.__objc_ivar: 0x1d6c
   __DATA.__data: 0x58e0
   __DATA.__common: 0x20
   __DATA_DIRTY.__objc_data: 0x3d40

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   Functions: 8330
-  Symbols:   14674
+  Symbols:   14675
   CStrings:  2740
 
Symbols:
+ _OBJC_IVAR_$_CSUserPresenceMonitor._screenOff
Functions:
~ -[CSUserPresenceMonitor handleEvent:] : 224 -> 236
~ -[CSUserPresenceMonitor _updateFaceDetectionStateForMonitorType:] : 468 -> 488
~ -[CSUserPresenceMonitor isUserPresenceDetectionSupported] : 36 -> 8
CStrings:
+ "[User Presence Monitor] Evaluate face detection enablement [ available: %{BOOL}d allowed: %{BOOL}d detected: %{BOOL}d resignedActive: %{BOOL}d screenOff: %{BOOL}d reasons: %@ ] result: %{BOOL}d"
- "[User Presence Monitor] Evaluate face detection enablement [ available: %{BOOL}d allowed: %{BOOL}d detected: %{BOOL}d resignedActive: %{BOOL}d reasons: %@ ] result: %{BOOL}d"
```
