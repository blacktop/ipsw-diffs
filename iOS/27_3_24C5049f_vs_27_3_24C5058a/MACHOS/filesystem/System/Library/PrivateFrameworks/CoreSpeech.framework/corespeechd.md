## corespeechd

> `/System/Library/PrivateFrameworks/CoreSpeech.framework/corespeechd`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_classname`
- `__DATA_CONST.__const`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-3610.19.5.0.0
-  __TEXT.__text: 0x18441c
-  __TEXT.__auth_stubs: 0x1640
+3610.19.5.11.2
+  __TEXT.__text: 0x184b28
+  __TEXT.__auth_stubs: 0x1650
   __TEXT.__lazy_helpers: 0xa8
-  __TEXT.__objc_stubs: 0x22ee0
-  __TEXT.__objc_methlist: 0x1ca58
+  __TEXT.__objc_stubs: 0x22fa0
+  __TEXT.__objc_methlist: 0x1cae8
   __TEXT.__dlopen_cstrs: 0x2d1
   __TEXT.__const: 0x3f8
-  __TEXT.__gcc_except_tab: 0x3148
-  __TEXT.__objc_methname: 0x4a82b
-  __TEXT.__cstring: 0x31a6b
-  __TEXT.__oslogstring: 0x2963e
+  __TEXT.__gcc_except_tab: 0x3198
+  __TEXT.__objc_methname: 0x4aba0
+  __TEXT.__cstring: 0x31b09
+  __TEXT.__oslogstring: 0x29731
   __TEXT.__objc_classname: 0x3b9d
-  __TEXT.__objc_methtype: 0x9a41
-  __TEXT.__unwind_info: 0x77b8
+  __TEXT.__objc_methtype: 0x9a29
+  __TEXT.__unwind_info: 0x77d0
   __DATA_CONST.__const: 0x5f50
-  __DATA_CONST.__cfstring: 0x9300
+  __DATA_CONST.__cfstring: 0x9320
   __DATA_CONST.__objc_classlist: 0xa38
   __DATA_CONST.__objc_catlist: 0x28
   __DATA_CONST.__objc_protolist: 0x600

   __DATA_CONST.__objc_arrayobj: 0x180
   __DATA_CONST.__objc_dictobj: 0x348
   __DATA_CONST.__objc_floatobj: 0x5b0
-  __DATA_CONST.__auth_got: 0xb38
-  __DATA_CONST.__got: 0x1580
+  __DATA_CONST.__auth_got: 0xb40
+  __DATA_CONST.__got: 0x1588
   __DATA_CONST.__auth_ptr: 0x8
-  __DATA.__objc_const: 0x2d338
-  __DATA.__objc_selrefs: 0xd5b0
-  __DATA.__objc_ivar: 0x233c
+  __DATA.__objc_const: 0x2d428
+  __DATA.__objc_selrefs: 0xd610
+  __DATA.__objc_ivar: 0x2350
   __DATA.__objc_data: 0x6630
   __DATA.__lazy_load_got: 0x10
   __DATA.__data: 0x4804

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 10767
-  Symbols:   1046
-  CStrings:  17751
+  Functions: 10780
+  Symbols:   1048
+  CStrings:  17779
 
Symbols:
+ _AFDeviceIsLinwoodCapableWithAsrOnServer
+ _OBJC_CLASS_$_CESRServerSpeechRecognizer
CStrings:
+ "%s %@ created server speech recognizer %@"
+ "%s Added %{public}lu packets to the server speech recognizer (total: %{public}lu packets, %.3f seconds)"
+ "%s Added %{public}lu samples to opus converter"
+ "%s Created opusConverter: %@"
+ "%s Received empty packets array from audio converter"
+ "%s TSSD: reference voice profile was not ready within %.3f seconds, target skipped"
+ "%s Triggering asset refresh at Siri UI dismissal, for rootRequestId:%@"
+ "%s assistantd sends server ASR audio for %{public}@; not encoding it here"
+ "-[CSAttSiriInRequestSpkrIdNode _addReferenceVoiceProfileAndWait:withReferenceAudio:context:]"
+ "-[CSAttSiriInRequestSpkrIdNode _addReferenceVoiceProfileAndWait:withReferenceAudio:context:]_block_invoke"
+ "-[CSAttSiriSpeechRecognitionNode _opusConverter]"
+ "-[CSAttSiriSpeechRecognitionNode audioConverterDidConvertPackets:packets:durationInSec:timestamp:arrivalTimestampToAudioRecorder:]"
+ "-[CSIntuitiveConvRequestHandler dismissAttendingRequestedForRootRequest:]"
+ "T@\"CSFAudioConverter\",&,N,V_opusConverter"
+ "TB,N,V_isDeviceLinwoodCapableWithAsrOnServer"
+ "TB,N,V_serverAudioSentByClient"
+ "TQ,N,V_serverSpeechRecognizerTotalPacketsDelivered"
+ "Td,N,V_serverSpeechRecognizerTotalProcessedAudioDuration"
+ "_addReferenceVoiceProfileAndWait:withReferenceAudio:context:"
+ "_isDeviceLinwoodCapableWithAsrOnServer"
+ "_opusConverter"
+ "_serverAudioSentByClient"
+ "_serverSpeechRecognizerTotalPacketsDelivered"
+ "_serverSpeechRecognizerTotalProcessedAudioDuration"
+ "_shouldWaitForReferenceProfile"
+ "addAudioPackets:totalPacketsDelivered:totalProcessedAudioDuration:packetRecordedTime:packetReadyUpstreamTime:"
+ "dismissAttendingRequestedForRootRequest:"
+ "isDeviceLinwoodCapableWithAsrOnServer"
+ "serverASR"
+ "serverAudioSentByClient"
+ "serverSpeechRecognizerTotalPacketsDelivered"
+ "serverSpeechRecognizerTotalProcessedAudioDuration"
+ "setIsDeviceLinwoodCapableWithAsrOnServer:"
+ "setOpusConverter:"
+ "setServerAudioSentByClient:"
+ "setServerSpeechRecognizerTotalPacketsDelivered:"
+ "setServerSpeechRecognizerTotalProcessedAudioDuration:"
- "%s Sending Siri UI dismissal updates to listeners for rootRequestId: %@"
- "%s Triggering asset refresh at Siri UI dismissal, for rootRequestId:%@, requestIdOriginatedFromClient: %i"
- "%s UI dismissal for stale session %@ does not match current session %@. Skipping."
- "-[CSAttendingStatesProvidingProxy dismissAttendingForRootRequestId:]_block_invoke"
- "-[CSIntuitiveConvRequestHandler dismissAttendingRequestedForRootRequest:requestIdOriginatedFromClient:]"
- "-[CSIntuitiveConvRequestHandler dismissAttendingRequestedForRootRequest:requestIdOriginatedFromClient:]_block_invoke_2"
- "dismissAttendingForRootRequestId:"
- "dismissAttendingRequestedForRootRequest:requestIdOriginatedFromClient:"
- "v28@0:8@\"NSString\"16B24"
```
