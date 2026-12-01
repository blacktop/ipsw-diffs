## assistantd

> `/System/Library/PrivateFrameworks/AssistantServices.framework/assistantd`

### Sections with Same Size but Changed Content

- `__TEXT.__gcc_except_tab`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-3610.19.4.0.0
-  __TEXT.__text: 0x3a4e70
-  __TEXT.__auth_stubs: 0x3b00
-  __TEXT.__objc_stubs: 0x4c180
-  __TEXT.__objc_methlist: 0x25470
+3610.19.4.11.1
+  __TEXT.__text: 0x3a5b14
+  __TEXT.__auth_stubs: 0x3b10
+  __TEXT.__objc_stubs: 0x4c2e0
+  __TEXT.__objc_methlist: 0x25488
   __TEXT.__const: 0xedf8
   __TEXT.__dlopen_cstrs: 0x86a
   __TEXT.__gcc_except_tab: 0x5278
-  __TEXT.__cstring: 0x593a9
-  __TEXT.__oslogstring: 0x51eb0
+  __TEXT.__cstring: 0x59916
+  __TEXT.__oslogstring: 0x5211f
   __TEXT.__objc_classname: 0x52de
-  __TEXT.__objc_methname: 0x695f1
+  __TEXT.__objc_methname: 0x69737
   __TEXT.__objc_methtype: 0x10712
-  __TEXT.__ustring: 0xb6
-  __TEXT.__unwind_info: 0xdeb8
+  __TEXT.__ustring: 0x1de
+  __TEXT.__unwind_info: 0xdec8
   __TEXT.__eh_frame: 0x48
-  __DATA_CONST.__const: 0x15740
-  __DATA_CONST.__cfstring: 0x137c0
+  __DATA_CONST.__const: 0x15788
+  __DATA_CONST.__cfstring: 0x13ac0
   __DATA_CONST.__objc_classlist: 0xd78
   __DATA_CONST.__objc_catlist: 0x638
   __DATA_CONST.__objc_protolist: 0x738
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_protorefs: 0xa8
   __DATA_CONST.__objc_superrefs: 0xb30
-  __DATA_CONST.__objc_arraydata: 0x520
+  __DATA_CONST.__objc_arraydata: 0x5f0
   __DATA_CONST.__objc_arrayobj: 0x1c8
   __DATA_CONST.__objc_intobj: 0x8b8
-  __DATA_CONST.__objc_dictobj: 0x2f8
+  __DATA_CONST.__objc_dictobj: 0x320
   __DATA_CONST.__objc_doubleobj: 0x30
   __DATA_CONST.__objc_floatobj: 0x30
-  __DATA_CONST.__auth_got: 0x1d90
-  __DATA_CONST.__got: 0x4008
+  __DATA_CONST.__auth_got: 0x1d98
+  __DATA_CONST.__got: 0x4010
   __DATA_CONST.__auth_ptr: 0x28
-  __DATA.__objc_const: 0x36bc8
-  __DATA.__objc_selrefs: 0x16a88
+  __DATA.__objc_const: 0x36bd0
+  __DATA.__objc_selrefs: 0x16ad8
   __DATA.__objc_ivar: 0x2988
   __DATA.__objc_data: 0x86b0
   __DATA.__data: 0x5e40

   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libresolv.9.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 15588
-  Symbols:   3099
-  CStrings:  29933
+  Functions: 15593
+  Symbols:   3101
+  CStrings:  29980
 
Symbols:
+ _AFDeviceIsLinwoodCapableWithAsrOnServer
+ _OBJC_CLASS_$_AFSpeechConnectionRequestContext
CStrings:
+ "%s #AsrOnServer Routing %@ to %@ instead of the request dispatcher"
+ "%s #siriAIUpsell dialogIdentifier=%@ show=%d"
+ "%s #siriAIUpsell dialogIdentifier=%@ skipped: the view carries a dialog"
+ "%s #siriAIUpsell shouldShow=%d neverHadSiriAI=%d capable=%d siriLocale=%@ targetedLanguage=%d"
+ "%s #siriAIUpsell shouldShow=0: CarPlay"
+ "%s #siriAIUpsell shouldShow=0: Siri AI is already the desired mode"
+ "%s #siriAIUpsell shouldShow=0: availability could not be read"
+ "%s #siriAIUpsell shouldShow=0: feature flag is off"
+ "%s SpeechManager will not notify delegate that the last audio buffer was received when HomePod is running with ASR on server."
+ "-[ADCommandCenter _serviceForServerAsrCommand:resolvedService:]"
+ "35"
+ "ADApplySiriAIUpsellToCommand"
+ "ADSiriAIUpsellShouldShow"
+ "ADSiriAIUpsellShouldShowForAvailability"
+ "COMMON#foundNoNamedAddressForContact"
+ "COMMON#gibberish"
+ "COMMON#unableToRespond"
+ "I couldn't find an answer for that. Siri AI can find and explain more. You can turn it on in Settings."
+ "I didn't catch that. Siri AI is better at understanding how you actually talk. You can turn it on in Settings."
+ "I don't have a previous result to work from. Siri AI remembers what we've worked out and can build on it. You can turn it on in Settings."
+ "I don't have those contact details. Siri AI can use more of what it knows about you and your contacts. You can turn it on in Settings."
+ "I'm not sure how to help with that directly. Siri AI can answer many questions itself, without sending you to the web. You can turn it on in Settings."
+ "I'm not sure what you want me to do. Siri AI can understand and act on far more kinds of requests. You can turn it on in Settings."
+ "I’m not sure I understand. You can upgrade to Siri AI in Siri Settings."
+ "MATH#noPreviousValue"
+ "MobileAssistantDaemons-3610.19.4.11.1"
+ "Sorry, I can't help with that one. Siri AI can help with a lot more. You can turn it on in Settings."
+ "Sorry, I can’t help with that. You can upgrade to Siri AI in Siri Settings."
+ "US"
+ "WEBINDEX#noResultsResponse"
+ "_serviceForServerAsrCommand:resolvedService:"
+ "canned#mlCannedCommand"
+ "canned#mlCannedNotSure"
+ "canned#mlCannedSorry"
+ "canned#mlCannedWhoMe"
+ "common#unknownIntent"
+ "common#unknownIntentWithWebSearch"
+ "dialog"
+ "didFinishRecognitionWithStatistics:error:forRequestContext:"
+ "en"
+ "gibberish#firstUnintelligibleInput"
+ "homeDidSetHasOwnerAcknowledgedHomePodSiriOnboarding:"
+ "initWithRequestId:inputOrigin:"
+ "isLinwoodCapableAndAccessRestricted"
+ "linwoodEverAvailable"
+ "setCanUseServerTTS:"
+ "setSpeakableText:"
+ "siriAIPromptFromSiriClassicEnabled"
+ "unsupportedFeatureIdiomDucs#unsupportedGeneric"
- "34"
- "MobileAssistantDaemons-3610.19.4"
```
