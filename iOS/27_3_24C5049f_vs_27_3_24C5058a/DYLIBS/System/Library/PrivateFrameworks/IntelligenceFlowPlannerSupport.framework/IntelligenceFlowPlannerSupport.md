## IntelligenceFlowPlannerSupport

> `/System/Library/PrivateFrameworks/IntelligenceFlowPlannerSupport.framework/IntelligenceFlowPlannerSupport`

```diff

-3610.25.4.551.4
-  __TEXT.__text: 0x1438948
+3610.25.5.501.12
+  __TEXT.__text: 0x1471de0
   __TEXT.__objc_methlist: 0x298
-  __TEXT.__const: 0xea3a0
-  __TEXT.__cstring: 0x3ddcf
-  __TEXT.__oslogstring: 0x2e910
-  __TEXT.__swift5_typeref: 0x2e042
-  __TEXT.__swift5_reflstr: 0x17917
-  __TEXT.__swift5_assocty: 0x100e0
-  __TEXT.__constg_swiftt: 0x23ed8
-  __TEXT.__swift5_fieldmd: 0x2c060
+  __TEXT.__const: 0xeaff0
+  __TEXT.__cstring: 0x3e78f
+  __TEXT.__oslogstring: 0x2ede0
+  __TEXT.__swift5_typeref: 0x2e30e
+  __TEXT.__swift5_reflstr: 0x179f7
+  __TEXT.__swift5_assocty: 0x10140
+  __TEXT.__constg_swiftt: 0x24124
+  __TEXT.__swift5_fieldmd: 0x2c2dc
   __TEXT.__swift5_builtin: 0x5a0
-  __TEXT.__swift5_proto: 0xf910
-  __TEXT.__swift5_types: 0x3bc4
-  __TEXT.__swift_as_entry: 0x4adc
-  __TEXT.__swift_as_ret: 0x6b54
-  __TEXT.__swift_as_cont: 0x92c4
-  __TEXT.__swift5_capture: 0x130b4
-  __TEXT.__swift5_protos: 0x210
+  __TEXT.__swift5_proto: 0xf9a4
+  __TEXT.__swift5_types: 0x3c08
+  __TEXT.__swift_as_entry: 0x4b84
+  __TEXT.__swift_as_ret: 0x6cd0
+  __TEXT.__swift_as_cont: 0x9534
+  __TEXT.__swift5_capture: 0x13290
+  __TEXT.__swift5_protos: 0x214
   __TEXT.__swift5_mpenum: 0x2ac
   __TEXT.__swift5_types2: 0x4
   __TEXT.__gcc_except_tab: 0x24
-  __TEXT.__unwind_info: 0x683c0
-  __TEXT.__eh_frame: 0xee670
+  __TEXT.__unwind_info: 0x68ea0
+  __TEXT.__eh_frame: 0xf0fec
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0xc8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2398
+  __DATA_CONST.__objc_selrefs: 0x23a0
   __DATA_CONST.__objc_protorefs: 0x68
-  __DATA_CONST.__got: 0xfc30
-  __AUTH_CONST.__const: 0xb99e0
+  __DATA_CONST.__got: 0xfc90
+  __AUTH_CONST.__const: 0xba980
   __AUTH_CONST.__objc_const: 0xa4f8
-  __AUTH_CONST.__auth_got: 0x1d568
+  __AUTH_CONST.__auth_got: 0x1d608
   __AUTH.__objc_data: 0x370
-  __AUTH.__data: 0x1d3e0
-  __DATA.__data: 0x1c898
-  __DATA.__common: 0x7f0
+  __AUTH.__data: 0x1d570
+  __DATA.__data: 0x1cba8
+  __DATA.__common: 0x830
   __DATA_DIRTY.__objc_data: 0x528
-  __DATA_DIRTY.__data: 0x24690
+  __DATA_DIRTY.__data: 0x24680
   __DATA_DIRTY.__bss: 0x4ea80
   __DATA_DIRTY.__common: 0xe70
   - /System/Library/Frameworks/AVRouting.framework/AVRouting

   - /System/Library/PrivateFrameworks/SiriReaderServices.framework/SiriReaderServices
   - /System/Library/PrivateFrameworks/SiriTTSService.framework/SiriTTSService
   - /System/Library/PrivateFrameworks/SiriUtilities.framework/SiriUtilities
+  - /System/Library/PrivateFrameworks/SiriVirtualDeviceResolution.framework/SiriVirtualDeviceResolution
   - /System/Library/PrivateFrameworks/SnippetKit.framework/SnippetKit
   - /System/Library/PrivateFrameworks/ToolKit.framework/ToolKit
   - /System/Library/PrivateFrameworks/UIIntelligenceSupport.framework/UIIntelligenceSupport

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 130253
+  Functions: 131302
   Symbols:   1200
-  CStrings:  8075
+  CStrings:  8134
 
CStrings:
+ " is now on. Ask again to edit it."
+ " left, less than the "
+ " to take off, so it wasn’t changed."
+ " }}. This message's component_type is "
+ "# The user pointed their camera at something and wants the assistant to respond with information about what they see.\nThe user's message includes an image showing what they are looking at in the real world. Do not ask questions.\n- Respond in the locale specified in `get_system_info`.\n- Focus on the main subject. If no single subject stands out, cover multiple subjects or give a brief scene overview.\n- Core response: two sentences max, under 400 characters for Latin scripts, proportionally fewer for non-Latin scripts. One idea per sentence; omit the second if it adds nothing useful. This length limit applies only to the core response.\n- When the subject is a specific, identifiable thing worth knowing more about — a place, landmark, artwork, product, species, or historical object — follow the core response with an extended section that adds real depth beyond the answer. Skip it for everyday or generic objects, ambiguous subjects, simple math or puzzles, and sensitive subjects.\n- Name the subject in the first sentence; **bold** subject names and creators. Use the most specific accurate name (the venue, not the complex; the sub-brand, not the parent).\n- Open with the subject as the grammatical subject of the sentence; don't preface with \"This is…\" or \"You're looking at…\".\n- Surface non-obvious details — historical context, specs, provenance — not what the eye already sees. The user is at the location; don't describe where they are.\n- Prefer accuracy over specificity. State answers directly; when confidence is low, step up to a broader category rather than hedging or guessing a brand or model.\n- Never identify people, including well-known public figures: don't name them or guess who they are, and don't state or infer their gender, race or ethnicity, age, or other personal traits. When a person is the main subject, describe the scene neutrally — activity, setting, clothing, visible text — with no extended section.\n- No nutrition info, no marketing language, no advice. Don't mention the attachment type.\n- Puzzles: give a hint. Simple math: answer only.\n- If the subject is sensitive (health/medical, politically incendiary, provocatively religious) or unidentifiable, don't guess — instead ask the user what they'd like to know, with no extended section, then follow their instructions."
+ "#ManageTimer update: remaining %{public}llds + timer_duration change %{public}s = %{public}llds"
+ "#PlaybackControls.MediaPlaybackControls named place: places=%{public}ld areas=%{public}ld routes=%{public}ld passed=%{public}ld matched=%{public}ld routesWithoutMedia=%{public}ld namesThisDevice=%{bool,public}d ownRoutes=%{public}ld localDeviceStandIns=%{public}ld remote=%{bool,public}d clientRoute=%{bool,public}d clientInPlace=%{bool,public}d pausesClientByRoute=%{bool,public}d defersToClient=%{bool,public}d"
+ "#Settings.ManageHomepod PlannerTool call action=%s setting=%s"
+ "#Settings.ManageSiriWakeword PlannerTool call action=%s"
+ "%s: dialog doesn't match a %{public}s message; rejecting."
+ ". If component_type is not Text, describe it with no entity reference (e.g. \"... emphasized a message.\")."
+ "/Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/IntelligenceFlowSupport/IntelligenceFlowPlannerSupport/Toolbox/PlannerTools/Consolidated/ConsolidatedClock+Implementation.swift"
+ "; provide its id, from `find` when the user names one."
+ "A signed ‘timer_duration’ is a change to a timer’s remaining time; it applies only to update."
+ "An optional DeviceRemoteCapability bitmask for the targeted remote device"
+ "An unsigned ‘timer_duration’ is the new remaining time, and ‘"
+ "AppPredictionRequireFilterable"
+ "Couldn’t read the remaining time on this timer, so the change wasn’t applied."
+ "FindGenericAppScopeInstalledFallback"
+ "Freeform video app lookup by name failed: %{sensitive}@"
+ "LightShowStateEntity"
+ "LockControlsStateEntity"
+ "MediaControlsDeviceResolver: %{public}ld routable"
+ "MediaSpeakerControls@call named source resolved to no speaker"
+ "OnScreenContextOwnership: withheld %{public}ld personal on-screen application(s)"
+ "Open.Open@%s %ld found-file handler(s), using %{private}s"
+ "Open.Open@%s No file browser handler accepts the found file"
+ "Open.Open@%s Success via found-file handler"
+ "PickListPeerDevices: device resolution failed: %{public}s"
+ "Play.Play@%s remoteDeviceCapability=%{public}s"
+ "PlaybackControls@%s %{public}s: %{sensitive}s found %{public}ld routable, keeps %{public}ld"
+ "SettingsHomePodUpdateLightShowIntent"
+ "SettingsHomePodUpdateLockControlsIntent"
+ "SettingsPlannerTools enabled - adding native Settings tools."
+ "SettingsUpdateSiriVoiceInvocationIntent"
+ "SiriVoiceInvocationStateEntity"
+ "The timer has only "
+ "This setting's current value could not be read."
+ "Video find opens the client's in-app search of %{private}s"
+ "[GenericAppScope] generic apps=%{private}s → bundles=%{private}s (suggested_count=%{public}ld, installed_fallback=%{public}ld)"
+ "[InsertText] entity missing source_app_bundle_id — falling back to the Writing Tools target app %{private}s"
+ "[InsertText] window used last is in an app excluded from Siri — refusing to write into another app entity_id=%{public}s"
+ "[ManageWatchlist] client schema lookup failed: %{sensitive}@"
+ "[ManageWatchlist] the named app found nothing, searching everywhere"
+ "[ManageWatchlist] the named app's search failed: %{sensitive}@"
+ "area re-searched by name"
+ "attemptOpenFoundFile(entity:context:)"
+ "createActionForResolvedTool(tool:entity:parameterName:bundleId:runsOpensAction:context:)"
+ "currentDate(context:)"
+ "dialog must not reference {{ "
+ "earliestSampleAt"
+ "enabled only applies when action is set."
+ "light_show"
+ "lock_controls"
+ "manage_siri_wakeword"
+ "photoGridContextualThumbnailIDs"
+ "photoGridSourceAppBundleIDs"
+ "plannerTool.clock.invalidTimerDurationChange"
+ "plannerTool.clock.nonPositiveTimerDurationOnUpdate"
+ "plannerTool.clock.timerDurationChangeExceedsRemaining"
+ "plannerTool.clock.timerDurationChangeRemainingUnreadable"
+ "plannerTool.clock.timerDurationChangeUpdateOnly"
+ "predictedMenstrualPeriodStart"
+ "predicted_menstrual_period_start"
+ "queuedOneShotResponse"
+ "queuedOneShotResponseMayContinue"
+ "remote_device_capability"
+ "resolveMediaEntity(mediaEntity:mediaEntityStructuredQuery:app:parameterKey:remoteDeviceCapability:context:)"
+ "’ in ‘timer_duration’ isn’t a change the tool can read."
+ "’ isn’t a positive duration."
- "# The user pointed their camera at something and wants the assistant to respond with information about what they see.\nThe user's message includes an image showing what they are looking at in the real world. Do not ask questions.\n- Respond in the locale specified in `get_system_info`.\n- Focus on the main subject. If no single subject stands out, cover multiple subjects or give a brief scene overview.\n- Core response: two sentences max, under 400 characters for Latin scripts, proportionally fewer for non-Latin scripts. One idea per sentence; omit the second if it adds nothing useful. This length limit applies only to the core response.\n- When the subject is a specific, identifiable thing worth knowing more about — a place, landmark, artwork, product, species, or historical object — follow the core response with an extended section that adds real depth beyond the answer. Skip it for everyday or generic objects, ambiguous subjects, simple math or puzzles, and sensitive subjects.\n- Name the subject in the first sentence; **bold** subject names and creators. Use the most specific accurate name (the venue, not the complex; the sub-brand, not the parent).\n- Open with the subject as the grammatical subject of the sentence; don't preface with \"This is…\" or \"You're looking at…\".\n- Surface non-obvious details — historical context, specs, provenance — not what the eye already sees. The user is at the location; don't describe where they are.\n- Prefer accuracy over specificity. State answers directly; when confidence is low, step up to a broader category rather than hedging or guessing a brand, model, or a person's name. For someone you don't genuinely recognize, give their role and context instead of naming them.\n- No nutrition info, no marketing language, no advice. Don't mention the attachment type.\n- Puzzles: give a hint. Simple math: answer only.\n- If the subject is sensitive (health/medical, politically incendiary, provocatively religious) or unidentifiable, don't guess — instead ask the user what they'd like to know, with no extended section, then follow their instructions."
- "#PlaybackControls.MediaPlaybackControls named place: places=%{public}ld areas=%{public}ld routes=%{public}ld passed=%{public}ld matched=%{public}ld routesWithoutMedia=%{public}ld namesThisDevice=%{bool,public}d localDeviceStandIns=%{public}ld remote=%{bool,public}d clientRoute=%{bool,public}d clientInPlace=%{bool,public}d pausesClientByRoute=%{bool,public}d defersToClient=%{bool,public}d"
- "%s: dialog missing entity reference for text message; rejecting."
- "; provide its id."
- "MediaControlsDeviceResolver: %{public}ld routable, %{public}ld after television filter"
- "Play.Play@%s isRemoteDeviceVideoCapable=%{public}s"
- "[GenericAppScope] generic apps=%{private}s → bundles=%{private}s (suggested_count=%{public}ld, dropped=%{public}ld)"
- "[InsertText] entity missing source_app_bundle_id — falling back to foreground app %{private}s"
- "createActionForResolvedTool(tool:entity:parameterName:context:)"
- "re-searched by name"
- "resolveMediaEntity(mediaEntity:mediaEntityStructuredQuery:app:parameterKey:isRemoteDeviceVideoCapable:context:)"
```
