## VoiceOverServices

> `/System/Library/PrivateFrameworks/VoiceOverServices.framework/VoiceOverServices`

```diff

-3245.8.23.0.0
-  __TEXT.__text: 0x33c5c
+3245.8.25.0.0
+  __TEXT.__text: 0x341cc
   __TEXT.__objc_methlist: 0x3084
   __TEXT.__dlopen_cstrs: 0xf0
   __TEXT.__const: 0x90
   __TEXT.__gcc_except_tab: 0x1b0
   __TEXT.__cstring: 0x77c5
-  __TEXT.__oslogstring: 0x5a8
+  __TEXT.__oslogstring: 0x642
   __TEXT.__unwind_info: 0x1750
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0

   - /usr/lib/libobjc.A.dylib
   Functions: 1523
   Symbols:   3417
-  CStrings:  1258
+  CStrings:  1260
 
Functions:
~ -[VOSCommandManager _validateUserProfileDiscrepancies:] : 1396 -> 1436
~ -[VOSCommandProfile _rawCommandForTouchGesture:withResolver:] : 672 -> 776
~ -[VOSCommandProfile _rawCommandForKeyChord:withResolver:] : 588 -> 692
~ -[VOSCommandProfile availabilityForCommand:withResolver:] : 596 -> 616
~ -[VOSCommandProfile addGesture:toCommand:withResolver:] : 348 -> 872
~ -[VOSCommandProfile addKeyChord:toCommand:withResolver:] : 332 -> 932
CStrings:
+ "Removing gesture %@ from internal-only command %@ before assigning it to %@"
+ "Removing key chord %@ from internal-only command %@ before assigning it to %@"
```
