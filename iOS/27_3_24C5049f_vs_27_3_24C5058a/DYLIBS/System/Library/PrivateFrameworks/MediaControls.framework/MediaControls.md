## MediaControls

> `/System/Library/PrivateFrameworks/MediaControls.framework/MediaControls`

### Sections with Same Size but Changed Content

- `__TEXT.__cstring`
- `__TEXT.__oslogstring`

```diff

-4026.310.18.1.0
-  __TEXT.__text: 0x21df30
-  __TEXT.__objc_methlist: 0x1604c
+4026.310.4.0.0
+  __TEXT.__text: 0x21e0d8
+  __TEXT.__objc_methlist: 0x16074
   __TEXT.__cstring: 0x6ff4
   __TEXT.__ustring: 0x28
   __TEXT.__const: 0xbdc4

   __TEXT.__swift_as_ret: 0x3c
   __TEXT.__swift_as_cont: 0x7c
   __TEXT.__swift5_assocty: 0x390
-  __TEXT.__unwind_info: 0xab50
+  __TEXT.__unwind_info: 0xab58
   __TEXT.__eh_frame: 0x1a08
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0

   __DATA_CONST.__objc_catlist: 0xa8
   __DATA_CONST.__objc_protolist: 0x488
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xa968
+  __DATA_CONST.__objc_selrefs: 0xa988
   __DATA_CONST.__objc_protorefs: 0xa8
   __DATA_CONST.__objc_superrefs: 0x618
   __DATA_CONST.__objc_arraydata: 0x1e8
-  __DATA_CONST.__got: 0x18e8
+  __DATA_CONST.__got: 0x18f8
   __AUTH_CONST.__const: 0xad08
   __AUTH_CONST.__cfstring: 0x52a0
-  __AUTH_CONST.__objc_const: 0x44df0
+  __AUTH_CONST.__objc_const: 0x44e20
   __AUTH_CONST.__objc_intobj: 0x2b8
   __AUTH_CONST.__objc_arrayobj: 0x138
   __AUTH_CONST.__objc_doubleobj: 0xf0

   __AUTH_CONST.__auth_got: 0x2108
   __AUTH.__objc_data: 0x83a0
   __AUTH.__data: 0x34d8
-  __DATA.__objc_ivar: 0x1900
+  __DATA.__objc_ivar: 0x1904
   __DATA.__data: 0x4e68
   __DATA.__common: 0x1280
   __DATA_DIRTY.__objc_data: 0x2908

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 14565
-  Symbols:   13989
+  Functions: 14569
+  Symbols:   13995
   CStrings:  1634
 
Symbols:
+ -[MRUSpatialAudioController bluetoothAvailabilityChangedNotification]
+ -[MRUSpatialAudioPreferencesController bluetoothDeviceForUID:]
+ -[MRUSpatialAudioPreferencesController bluetoothDevices]
+ -[MRUSpatialAudioPreferencesController setBluetoothDevices:]
+ _BluetoothAvailabilityChangedNotification
+ _OBJC_IVAR_$_MRUSpatialAudioPreferencesController._bluetoothDevices
+ ___block_descriptor_88_e8_32s40s48s56s64s72w_e5_v8?0ls32l8s40l8s48l8w72l8s56l8s64l8
- ___block_descriptor_72_e8_32s40s48s56w_e5_v8?0ls32l8s40l8w56l8s48l8
CStrings:
+ "%{public}@ retrieved accessoryStereoHFPStatus: %{public}i | isHeadTrackingAvailable: %{BOOL}u for uid: %{public}@ | device found: %{BOOL}u"
- "%{public}@ retrieved accessoryStereoHFPStatus: %{public}i | isHeadTrackingAvailable: %{BOOL}u for uid: %{public}@ | device: %{public}@"
```
