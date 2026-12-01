## BacklightServicesHost

> `/System/Library/PrivateFrameworks/BacklightServicesHost.framework/BacklightServicesHost`

```diff

-6.2.3.0.0
-  __TEXT.__text: 0x9a128
+6.2.5.0.0
+  __TEXT.__text: 0x99dcc
   __TEXT.__objc_methlist: 0x9ea4
   __TEXT.__const: 0x488
   __TEXT.__gcc_except_tab: 0xef4
-  __TEXT.__cstring: 0x7f41
-  __TEXT.__oslogstring: 0x1310f
+  __TEXT.__cstring: 0x7e21
+  __TEXT.__oslogstring: 0x13049
   __TEXT.__ustring: 0x570
-  __TEXT.__unwind_info: 0x3648
+  __TEXT.__unwind_info: 0x3618
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_catlist: 0x38
   __DATA_CONST.__objc_protolist: 0x320
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3cb8
+  __DATA_CONST.__objc_selrefs: 0x3ca8
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0x520
   __DATA_CONST.__objc_arraydata: 0x78
-  __DATA_CONST.__got: 0x848
+  __DATA_CONST.__got: 0x840
   __AUTH_CONST.__const: 0xd60
-  __AUTH_CONST.__cfstring: 0x7dc0
-  __AUTH_CONST.__objc_const: 0x196f0
+  __AUTH_CONST.__cfstring: 0x7d40
+  __AUTH_CONST.__objc_const: 0x196d0
   __AUTH_CONST.__objc_intobj: 0xc0
   __AUTH_CONST.__objc_dictobj: 0x28
   __AUTH_CONST.__objc_arrayobj: 0x18
   __AUTH_CONST.__objc_floatobj: 0x10
   __AUTH_CONST.__auth_got: 0x0
   __AUTH.__objc_data: 0xf0
-  __DATA.__objc_ivar: 0x133c
+  __DATA.__objc_ivar: 0x1338
   __DATA.__data: 0x2580
   __DATA_DIRTY.__objc_data: 0x3d90
   __DATA_DIRTY.__bss: 0x120

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libtailspin.dylib
-  Functions: 4266
-  Symbols:   7539
-  CStrings:  2016
+  Functions: 4254
+  Symbols:   7533
+  CStrings:  2004
 
Symbols:
+ ___block_descriptor_40_e8_32s_e74_v24?0"BLSAlwaysOnDateSpecifier"8"<BLSHBacklightSceneHostEnvironment>"16ls32l8
- -[BLSHBacklightTransitionStateMachine acquireTouchLockAssertion]
- -[BLSHBacklightTransitionStateMachine invalidateTouchLockAssertion]
- _OBJC_CLASS_$_BLSTouchLockAttribute
- _OBJC_IVAR_$_BLSHBacklightTransitionStateMachine._touchLockAssertion
- _OUTLINED_FUNCTION_63
- ___73-[BLSHBacklightTransitionStateMachine onMain_performNextStepInTransition]_block_invoke
- ___block_descriptor_48_e8_32s40s_e74_v24?0"BLSAlwaysOnDateSpecifier"8"<BLSHBacklightSceneHostEnvironment>"16ls32l8s40l8
CStrings:
+ "%p charge rendered specifier:%{public}@"
+ "%p updates(%d) (complete) after:%{public}@ coalesceTo:%{public}@ gapDuration:%1.3lg epsilon:%.3lf max:%ld upTo:%{public}@ pres:%p filtered:%{BOOL}u result:%{public}@ startingAtDate:%{public}@"
+ "%p:%{public}@ request presentation dates for interval:%{public}@ previous:%{public}@ reset:%{BOOL}u clientHasDelegate:%{BOOL}u created action:%p"
+ "%p:%{public}@ request to update scene:%p to dateSpecifier:%{public}@ clientHasDelegate:%{BOOL}u action:%p"
+ "%p:%{public}@ sceneDelegate class:%{public}@ for process:%{public}@ does not respond to @selector(addActionHandler:) - cannot invalidate from client"
+ "%p:%{public}@ will not render frames, waiting %.3lfs for operation:%p didCreateNewTimer:%{BOOL}u timer:%p remaining:%.3lfs"
+ "%p:%{public}@:%{public}@ did create render session for flipbook memoryUsage:%{public}@(aprox:%{public}@)/%{public}@ updates:%u first:%{public}@ nextStart:%{public}@"
+ "BSM:%p:%{public}@ suppressionEvent explanation:%{public}@ event:%{public}@"
+ "ESM:%p:%{public}@ finishing (immediate complete - update begin also) setPresentation:%p(%lu)"
+ "ESM:%p:%{public}@ finishing (immediate complete - update end also) setPresentation:%p(%lu)"
+ "ESM:%p:%{public}@ finishing (immediate complete) setPresentation:%p(%lu)"
+ "ESM:%p:%{public}@ flipbookVisualStateUpdateCompleted isFlipbook:%{BOOL}u specifier:%p"
+ "ESM:%p:%{public}@ presentation:%p %{public}@ setPresentation by adding:%{public}@ and removing:%{public}@ targetBacklightState:%{public}@"
+ "ESM:%p:%{public}@ presentation:%p %{public}@ setPresentation by adding:%{public}@ targetBacklightState:%{public}@"
+ "ESM:%p:%{public}@ presentation:%p %{public}@ setPresentation by removing:%{public}@ targetBacklightState:%{public}@"
+ "ESM:%p:%{public}@ updateFlipbookVisualState:%{BOOL}u initialSpecifier:%p environments:%@ now:%{public}@"
+ "TSM:%p:%{public}@ completed pendingEnvironmentUpdate %p"
+ "TSM:%p:%{public}@ completed pendingUpdatePresentation %p target:%{public}@"
+ "TSM:%p:%{public}@ createdSession:%p with presentation:%p %{public}@"
+ "TSM:%p:%{public}@ destroy session:%p with current presentation:%p"
+ "TSM:%p:%{public}@ didUpdateFlipbookVisualState:%{BOOL}u specifier:%p matchesPending:%{BOOL}u pending:%p"
+ "TSM:%p:%{public}@ started environmentUpdate %{public}@ for presentation %p(%lu)"
+ "TSM:%p:%{public}@ started flipbookVisualState %p isFlipbook:%{BOOL}u initialSpecifier:%p"
- "%p charge rendered specifier:%{public}@ environment:%{public}@"
- "%p did decrement power savings after removing reason:%ld remaining: %{public}@"
- "%p did disable power savings: %{public}@"
- "%p did enable power savings after removing reason:%ld – %{public}@"
- "%p did increment power savings: %{public}@"
- "%p updates(%d) (complete) after:%{public}@ coalesceTo:%{public}@ gapDuration:%1.3lg epsilon:%.3lf max:%ld upTo:%{public}@ pres:%p filtered:%{BOOL}u result:%{public}@ startingAtDate:%{public}@ pres:%{public}@"
- "%p:%{public}@ request presentation dates for interval:%{public}@ previous:%{public}@ reset:%{BOOL}u clientHasDelegate:%{BOOL}u created action:%{public}@"
- "%p:%{public}@ request to update scene:%p to dateSpecifier:%{public}@ clientHasDelegate:%{BOOL}u action:%{public}@"
- "%p:%{public}@ sceneDelegate:%{public}@ does not respond to @selector(addActionHandler:) - cannot invalidate from client, scene:%{public}@"
- "%p:%{public}@ will not render frames, waiting %.3lfs for operation:%{public}@ didCreateNewTimer:%{BOOL}u timer:%{public}@"
- "%p:%{public}@:%{public}@ did create render session for flipbook memoryUsage:%{public}@(aprox:%{public}@)/%{public}@ updates:%{public}@"
- "-[BLSHFlipbookPowerSavingProvider decrementDisablePowerSavingUsageCountForReason:]"
- "-[BLSHFlipbookPowerSavingProvider incrementDisablePowerSavingUsageCountForReason:]"
- "<skip>"
- "BSM:%p:%{public}@ suppressionEvent explanation:%{public}@ request:%{public}@ event:%{public}@"
- "BacklightEvent"
- "ESM:%p:%{public}@ finishing (immediate complete - update begin also) setPresentation:%{public}@"
- "ESM:%p:%{public}@ finishing (immediate complete - update end also) setPresentation:%{public}@"
- "ESM:%p:%{public}@ finishing (immediate complete) setPresentation:%{public}@"
- "ESM:%p:%{public}@ flipbookVisualStateUpdateCompleted isFlipbook:%{BOOL}u specifier:%{public}@"
- "ESM:%p:%{public}@ setPresentation by adding:%{public}@ and removing:%{public}@ targetBacklightState:%{public}@"
- "ESM:%p:%{public}@ setPresentation by adding:%{public}@ targetBacklightState:%{public}@"
- "ESM:%p:%{public}@ setPresentation by removing:%{public}@ targetBacklightState:%{public}@"
- "ESM:%p:%{public}@ updateFlipbookVisualState:%{BOOL}u initialSpecifier:%{public}@ environments:%@ now:%{public}@"
- "RequestDates"
- "TSM:%p:%{public}@ completed pendingEnvironmentUpdate %{public}@"
- "TSM:%p:%{public}@ completed pendingUpdatePresentation %{public}@"
- "TSM:%p:%{public}@ createdSession:%p with presentation:%{public}@"
- "TSM:%p:%{public}@ destroy session:%p with current presentation:%{public}@"
- "TSM:%p:%{public}@ didUpdateFlipbookVisualState:%{BOOL}u specifier:%{public}@ matchesPending:%{BOOL}u pending:%{public}@"
- "TSM:%p:%{public}@ started environmentUpdate %{public}@ for presentation %{public}@"
- "TSM:%p:%{public}@ started flipbookVisualState %{public}@"
- "_lock_count > 0"
- "inactiveBacklight"
- "reason < BLSHFlipbookPowerSavingDisabledReasonsCount"
```
