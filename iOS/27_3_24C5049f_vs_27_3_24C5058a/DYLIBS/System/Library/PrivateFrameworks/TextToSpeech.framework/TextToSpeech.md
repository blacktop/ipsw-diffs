## TextToSpeech

> `/System/Library/PrivateFrameworks/TextToSpeech.framework/TextToSpeech`

```diff

-727.3.22.0.0
-  __TEXT.__text: 0x343f44
+727.3.23.0.0
+  __TEXT.__text: 0x342ec4
   __TEXT.__objc_methlist: 0x3d10
-  __TEXT.__const: 0x402e9
+  __TEXT.__const: 0x404a9
   __TEXT.__dlopen_cstrs: 0x150
-  __TEXT.__constg_swiftt: 0x8a40
-  __TEXT.__swift5_typeref: 0x7b5c
-  __TEXT.__swift5_fieldmd: 0x66c4
-  __TEXT.__cstring: 0x8731
-  __TEXT.__swift5_types: 0x7e4
-  __TEXT.__swift5_capture: 0x33f8
-  __TEXT.__swift5_reflstr: 0x5470
-  __TEXT.__swift5_assocty: 0x1750
-  __TEXT.__swift5_proto: 0x1380
-  __TEXT.__swift_as_entry: 0xcbc
-  __TEXT.__swift_as_ret: 0xdec
-  __TEXT.__swift_as_cont: 0x12a4
-  __TEXT.__swift5_builtin: 0x4c4
-  __TEXT.__oslogstring: 0x34b4
+  __TEXT.__constg_swiftt: 0x8ac0
+  __TEXT.__swift5_typeref: 0x7b9e
+  __TEXT.__swift5_fieldmd: 0x6704
+  __TEXT.__cstring: 0x8761
+  __TEXT.__swift5_types: 0x7e8
+  __TEXT.__swift5_capture: 0x33ec
+  __TEXT.__swift5_reflstr: 0x54e0
+  __TEXT.__swift5_assocty: 0x1780
+  __TEXT.__swift5_proto: 0x1398
+  __TEXT.__swift_as_entry: 0xcb8
+  __TEXT.__swift_as_ret: 0xde4
+  __TEXT.__swift_as_cont: 0x1290
+  __TEXT.__swift5_builtin: 0x4d8
+  __TEXT.__oslogstring: 0x3474
   __TEXT.__swift5_protos: 0x5c
   __TEXT.__swift5_mpenum: 0x144
   __TEXT.__gcc_except_tab: 0x1e24
   __TEXT.__ustring: 0x2c6
-  __TEXT.__unwind_info: 0xf4d8
-  __TEXT.__eh_frame: 0x17d10
+  __TEXT.__unwind_info: 0xf4f0
+  __TEXT.__eh_frame: 0x17c08
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x19d0
+  __DATA_CONST.__const: 0x19e0
   __DATA_CONST.__objc_classlist: 0x370
   __DATA_CONST.__objc_catlist: 0x48
   __DATA_CONST.__objc_protolist: 0xb0
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__weak_got: 0x10
-  __DATA_CONST.__objc_selrefs: 0x29c0
+  __DATA_CONST.__objc_selrefs: 0x29d8
   __DATA_CONST.__objc_protorefs: 0x48
   __DATA_CONST.__objc_superrefs: 0xc0
   __DATA_CONST.__objc_arraydata: 0x12d0
-  __DATA_CONST.__got: 0xe68
-  __AUTH_CONST.__const: 0x18438
+  __DATA_CONST.__got: 0xe70
+  __AUTH_CONST.__const: 0x18440
   __AUTH_CONST.__cfstring: 0x5f20
-  __AUTH_CONST.__objc_const: 0xafb0
+  __AUTH_CONST.__objc_const: 0xafd0
   __AUTH_CONST.__weak_auth_got: 0x28
   __AUTH_CONST.__objc_arrayobj: 0xed0
   __AUTH_CONST.__objc_intobj: 0x18
   __AUTH_CONST.__objc_doubleobj: 0x30
   __AUTH_CONST.__objc_dictobj: 0x78
-  __AUTH_CONST.__auth_got: 0x2c48
+  __AUTH_CONST.__auth_got: 0x2c50
   __AUTH.__objc_data: 0x3618
   __AUTH.__data: 0x41a8
   __DATA.__objc_ivar: 0x32c
-  __DATA.__data: 0x3e48
+  __DATA.__data: 0x3e98
   __DATA.__common: 0x580
   __DATA_DIRTY.__objc_data: 0x520
-  __DATA_DIRTY.__data: 0x12d0
+  __DATA_DIRTY.__data: 0x1340
   __DATA_DIRTY.__bss: 0xbc0
   __DATA_DIRTY.__common: 0x18
   - /System/Library/Frameworks/AVFAudio.framework/AVFAudio

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 16387
-  Symbols:   1377
-  CStrings:  1686
+  Functions: 16403
+  Symbols:   1380
+  CStrings:  1687
 
Symbols:
+ _AVAudioSessionPortBluetoothA2DP
+ _AVAudioSessionPortBluetoothHFP
+ _AVAudioSessionPortBluetoothLE
+ _AudioQueueReset
+ _OBJC_CLASS_$_AVAudioSessionPortDescription
- _AVAudioSessionSilenceSecondaryAudioHintNotification
- _AVAudioSessionSilenceSecondaryAudioHintTypeKey
CStrings:
+ "$audioQueueHardwareDepth"
+ "AudioQueue diag [%ld refills, %.*fHz]: dispatchLatency avg=%.*fms max=%.*fms, maxWork=%.*fms, minInFlight=%ld, underflows=%ld, deadlineMisses=%ld, genSkips=%ld, lateEnqueues=%ld maxLate=%.*fms staleRecycles=%ld, poolReuse=%ld alloc=%ld sizeMiss=%ld freeDepth=%ld, ioCycle=%.*fms bufDur=%.*fms buffersPerIOCycle=%.*f"
+ "AudioQueue recycling (stale timeline): late by %.*fms, state=%{public}s, keeping %ld record(s) (%.*fms), cachedIOCycle=%.*fms"
+ "AudioQueue reset: %.*fms status=%d, ioBufferDuration=%.*fms"
+ "AudioQueue stale timeline again within %.*fs of the last recycle (late by %.*fms); not recycling"
+ "AudioQueueReset failed: %d; invalidating"
+ "TTSSettingsAudioQueueHardwareDepth"
- "AudioQueue %{public}s again within %.*fs of the last recycle (late by %.*fms); not recycling"
- "AudioQueue diag [%ld refills, %.*fHz]: dispatchLatency avg=%.*fms max=%.*fms, maxWork=%.*fms, minInFlight=%ld, underflows=%ld, deadlineMisses=%ld, genSkips=%ld, lateEnqueues=%ld maxLate=%.*fms staleRecycles=%ld hintRecycles=%ld, poolReuse=%ld alloc=%ld sizeMiss=%ld freeDepth=%ld, ioCycle=%.*fms bufDur=%.*fms buffersPerIOCycle=%.*f"
- "AudioQueue recycling (%{public}s): late by %.*fms, state=%{public}s, keeping %ld record(s) (%.*fms), cachedIOCycle=%.*fms"
- "AudioQueue: another app began primary audio (secondary audio hint)"
- "Stop wind-down: hardwareDepth=%ld, repaying %ld of %ld deferred enqueue(s) with silence"
- "secondary audio hint"
```
