## HomeDeviceSetup

> `/System/Library/PrivateFrameworks/HomeDeviceSetup.framework/HomeDeviceSetup`

```diff

-405.20.17.0.0
-  __TEXT.__text: 0x7dc74
-  __TEXT.__objc_methlist: 0x37ac
+405.21.1.0.0
+  __TEXT.__text: 0x813d8
+  __TEXT.__objc_methlist: 0x38e4
   __TEXT.__const: 0x728
-  __TEXT.__cstring: 0x1c1f4
-  __TEXT.__oslogstring: 0x84d
+  __TEXT.__cstring: 0x1cfd4
+  __TEXT.__oslogstring: 0x88d
   __TEXT.__gcc_except_tab: 0x2b8
   __TEXT.__swift5_typeref: 0x1e3
   __TEXT.__swift5_reflstr: 0xbb

   __TEXT.__swift_as_entry: 0x44
   __TEXT.__swift_as_ret: 0x64
   __TEXT.__swift_as_cont: 0x90
-  __TEXT.__unwind_info: 0x29c8
+  __TEXT.__unwind_info: 0x2aa8
   __TEXT.__eh_frame: 0xac0
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x1b20
+  __DATA_CONST.__const: 0x1b38
   __DATA_CONST.__objc_classlist: 0xb8
   __DATA_CONST.__objc_catlist: 0x18
   __DATA_CONST.__objc_protolist: 0x70
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3080
+  __DATA_CONST.__objc_selrefs: 0x3180
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0x70
   __DATA_CONST.__objc_arraydata: 0x230
-  __DATA_CONST.__got: 0x4d8
-  __AUTH_CONST.__const: 0xef8
-  __AUTH_CONST.__cfstring: 0x5a40
-  __AUTH_CONST.__objc_const: 0x7ed8
+  __DATA_CONST.__got: 0x4e0
+  __AUTH_CONST.__const: 0xf18
+  __AUTH_CONST.__cfstring: 0x5c60
+  __AUTH_CONST.__objc_const: 0x80c8
   __AUTH_CONST.__objc_arrayobj: 0x30
   __AUTH_CONST.__objc_dictobj: 0x3c0
   __AUTH_CONST.__objc_intobj: 0x1e0
   __AUTH_CONST.__auth_got: 0xa38
   __AUTH.__objc_data: 0x9f8
-  __AUTH.__data: 0x3c0
-  __DATA.__objc_ivar: 0xaac
+  __AUTH.__data: 0x3d0
+  __DATA.__objc_ivar: 0xae4
   __DATA.__data: 0xc38
   __DATA.__common: 0x40
   - /System/Library/Frameworks/Accounts.framework/Accounts

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 3363
-  Symbols:   3521
-  CStrings:  3284
+  Functions: 3432
+  Symbols:   3579
+  CStrings:  3370
 
Symbols:
+ +[HDSDefaults forceSiriV2]
+ +[HDSDefaults testSiriClassicLanguages]
+ +[HDSDefaults testSiriV2Languages]
+ +[HDSHPCommon productSupportsSiriV2]
+ -[HDSSetupService _canAnswerSiriLanguageListsRequest]
+ -[HDSSetupService _handleSiriLanguageListsRequest:responseHandler:]
+ -[HDSSetupService _siriLanguageCodesWithTestOverrideForSiriKind:]
+ -[HDSSetupSession _companionAllowsSiriV2]
+ -[HDSSetupSession _personalSiriEnabledInheritanceSourceAccessory]
+ -[HDSSetupSession _personalSiriEnabledInheritedOptedInValue]
+ -[HDSSetupSession _readCompanionSiriV2Enabled]
+ -[HDSSetupSession _runSiriEnable]
+ -[HDSSetupSession _runSiriKindLanguage]
+ -[HDSSetupSession _runSiriLanguageListsFetch]
+ -[HDSSetupSession _runSiriV2UserInput]
+ -[HDSSetupSession _shouldRunSiriV2UserInput]
+ -[HDSSetupSession _shouldShowPersonalRequestsForSiriV2]
+ -[HDSSetupSession _siriV2AcknowledgeHomeOnboarding]
+ -[HDSSetupSession _siriV2CompanionFlowAllowed]
+ -[HDSSetupSession _siriV2EnabledOnAnyAccessoryInHome:]
+ -[HDSSetupSession homePodSiriV2Enabled]
+ -[HDSSetupSession promptForSiriV2OptInHandler]
+ -[HDSSetupSession setPromptForSiriV2OptInHandler:]
+ -[HDSSetupSession siriV2OptedIn:]
+ -[HDSSetupSession siriV2Skipped]
+ GCC_except_table359
+ GCC_except_table424
+ GCC_except_table429
+ GCC_except_table479
+ _AFSiriAvailabilityFunction
+ _HMAccessoryCategoryTypeHomeAccessory
+ _OBJC_IVAR_$_CLISetupInteractor._siriV2OptedIn
+ _OBJC_IVAR_$_HDSSetupSession._companionSiriV2Capable
+ _OBJC_IVAR_$_HDSSetupSession._companionSiriV2Enabled
+ _OBJC_IVAR_$_HDSSetupSession._homePodSiriClassicLanguageCodes
+ _OBJC_IVAR_$_HDSSetupSession._homePodSiriLanguageListsSupported
+ _OBJC_IVAR_$_HDSSetupSession._homePodSiriV2LanguageCodes
+ _OBJC_IVAR_$_HDSSetupSession._isSiriV2Capable
+ _OBJC_IVAR_$_HDSSetupSession._promptForSiriV2OptInHandler
+ _OBJC_IVAR_$_HDSSetupSession._siriEnableState
+ _OBJC_IVAR_$_HDSSetupSession._siriKindLanguageState
+ _OBJC_IVAR_$_HDSSetupSession._siriLanguageDeferral
+ _OBJC_IVAR_$_HDSSetupSession._siriLanguageListsState
+ _OBJC_IVAR_$_HDSSetupSession._siriV2Selection
+ _OBJC_IVAR_$_HDSSetupSession._siriV2UserInputState
+ _OUTLINED_FUNCTION_82
+ _OUTLINED_FUNCTION_83
+ ___32-[HDSSetupSession siriV2Skipped]_block_invoke
+ ___33-[HDSSetupSession siriV2OptedIn:]_block_invoke
+ ___41-[HDSSetupService _handleSessionStarted:]_block_invoke_14
+ ___44-[CLISetupInteractor setCLIPromptsForStates]_block_invoke_24
+ ___45-[HDSSetupSession _runSiriLanguageListsFetch]_block_invoke
+ ___45-[HDSSetupSession _runSiriLanguageListsFetch]_block_invoke_2
+ ___51-[HDSSetupSession _siriV2AcknowledgeHomeOnboarding]_block_invoke
+ _classAFSiriAvailability
+ _getAFSiriAvailabilityClass
+ _initAFIsLinwoodCapableIgnoringUserSetting
+ _initAFSiriAvailability
+ _kDefaultsKey_ForceSiriV2
+ _kDefaultsKey_TestSiriClassicLanguages
+ _kDefaultsKey_TestSiriV2Languages
+ _softLinkAFIsLinwoodCapableIgnoringUserSetting
- GCC_except_table339
- GCC_except_table403
- GCC_except_table408
- GCC_except_table458
CStrings:
+ "### SiriLanguageLists unusable, using the PreAuth language check: %{error}, classic %lu, AI %lu\n"
+ "### SiriV2 acknowledge Home Siri onboarding failed: %{error}\n"
+ "### SiriV2 not sent: inheriting from Odeon/stereo pair peer but it has no value\n"
+ ","
+ "-[CLISetupInteractor setCLIPromptsForStates]_block_invoke_24"
+ "-[HDSSetupService _handleSiriLanguageListsRequest:responseHandler:]"
+ "-[HDSSetupSession _defersSiriLanguageToSiriV2]"
+ "-[HDSSetupSession _personalSiriEnabledInheritedOptedInValue]"
+ "-[HDSSetupSession _readCompanionSiriV2Enabled]"
+ "-[HDSSetupSession _runSiriEnable]"
+ "-[HDSSetupSession _runSiriKindLanguage]"
+ "-[HDSSetupSession _runSiriLanguageListsFetch]"
+ "-[HDSSetupSession _runSiriLanguageListsFetch]_block_invoke"
+ "-[HDSSetupSession _runSiriLanguageListsFetch]_block_invoke_2"
+ "-[HDSSetupSession _runSiriV2UserInput]"
+ "-[HDSSetupSession _shouldRunSiriV2UserInput]"
+ "-[HDSSetupSession _shouldShowPersonalRequestsForSiriV2]"
+ "-[HDSSetupSession _siriV2AcknowledgeHomeOnboarding]"
+ "-[HDSSetupSession _siriV2AcknowledgeHomeOnboarding]_block_invoke"
+ "-[HDSSetupSession _siriV2EnabledOnAnyAccessoryInHome:]"
+ "-[HDSSetupSession siriV2Skipped]_block_invoke"
+ "AFIsLinwoodCapableIgnoringUserSetting"
+ "AFSiriAvailability"
+ "BasicConfig Siri DS from iPhone: %d -> %s\n"
+ "CLISetupInteractor: promptForSiriV2Handler\n"
+ "CmdHomeDeviceSetupNoUI promptForSiriV2Handler %s\n"
+ "Companion SiriV2 capable: %s, enabled: %s\n"
+ "Companion SiriV2 on but can't run: GenerativeModels not enabled\n"
+ "HomePod Siri language lists supported: %s\n"
+ "HomePod SiriV2 hardware capable: %s | %#m\n"
+ "IntelligenceFlow"
+ "Linwood"
+ "PersonalRequests SiriV2 gating: companionCapable=%s companionEnabled=%s homePodCapable=%s siriV2Selection=%d result=%s\n"
+ "PersonalRequests blocked by SiriV2 inconsistency, disabling\n"
+ "PersonalSiriEnabled inheritance: no settings for source accessory %@\n"
+ "PersonalSiriEnabled inheritance: no value found on source accessory %@\n"
+ "Siri"
+ "Siri language checked after the Siri AI flow: %s\n"
+ "Siri language lists supported: %s\n"
+ "SiriEnable done\n"
+ "SiriEnable skipping with no prompt handler\n"
+ "SiriEnable skipping, user chose not to use Siri\n"
+ "SiriEnable start\n"
+ "SiriKindLanguage"
+ "SiriKindLanguage '%@' not supported by HomePod Siri %s, prompting user\n"
+ "SiriKindLanguage '%@' supported by HomePod Siri %s\n"
+ "SiriKindLanguage picked: %@\n"
+ "SiriKindLanguage skipping with no prompt handler\n"
+ "SiriKindLanguage skipping, user already chose not to use Siri\n"
+ "SiriLanguageLists"
+ "SiriLanguageLists classic %##@, AI %##@\n"
+ "SiriLanguageLists request\n"
+ "SiriLanguageLists response: %##@\n"
+ "SiriLanguageLists skipped, not paired yet\n"
+ "SiriV2"
+ "SiriV2 Complete, user choice: %s\n"
+ "SiriV2 Home Siri onboarding already acknowledged or no home (%s)\n"
+ "SiriV2 acknowledged Home Siri onboarding\n"
+ "SiriV2 already enabled in home on %@\n"
+ "SiriV2 already enabled in home on home accessory %@\n"
+ "SiriV2 hardware capable: %s\n"
+ "SiriV2 home check: settings not loaded for %@, counting as off\n"
+ "SiriV2 opted in (inherited from Odeon/stereo pair peer): %@\n"
+ "SiriV2 opted in: %s\n"
+ "SiriV2 skipped, nothing to offer\n"
+ "SiriV2UserInput"
+ "SiriV2UserInput asking user to opt in\n"
+ "SiriV2UserInput auto opting in: Home and iPhone are on SiriV2\n"
+ "SiriV2UserInput gating: owner=%s companionCapable=%s companionEnabled=%s companionFlow=%s homePodCapable=%s force=%s inherited=%s result=%s\n"
+ "SiriV2UserInput skipping with no prompt handler\n"
+ "SiriV2UserInput start\n"
+ "_hds_siri_langs"
+ "forceSiriV2"
+ "linwood_enabled_for_homepod_2ndgen"
+ "root.siri.personalSiriEnabled"
+ "setSetupUserInputConfig SiriV2 opted in set to cli arg %s\n"
+ "siriV2"
+ "siriv2"
+ "siriv2_companion"
+ "sv2_hw"
+ "sv2_la"
+ "sv2_lc"
+ "sv2_ll"
+ "sv2_oi"
+ "testSiriClassicLanguages"
+ "testSiriV2Languages"
```
