## SensingAlgsService

> `/System/Library/PrivateFrameworks/SensingAlgsService.framework/SensingAlgsService`

```diff

-72.1.0.0.0
-  __TEXT.__text: 0x21278
-  __TEXT.__objc_methlist: 0x800
-  __TEXT.__const: 0x1d03
-  __TEXT.__gcc_except_tab: 0xf04
-  __TEXT.__oslogstring: 0x18c3
-  __TEXT.__cstring: 0x45e
+72.1.1.0.0
+  __TEXT.__text: 0x219cc
+  __TEXT.__objc_methlist: 0x830
+  __TEXT.__const: 0x1d63
+  __TEXT.__gcc_except_tab: 0xf84
+  __TEXT.__oslogstring: 0x194a
+  __TEXT.__cstring: 0x5d6
   __TEXT.__unwind_info: 0xc38
   __TEXT.__eh_frame: 0x38
   __TEXT.__objc_stubs: 0x0

   __DATA_CONST.__objc_classlist: 0x10
   __DATA_CONST.__objc_protolist: 0x10
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x5b0
+  __DATA_CONST.__objc_selrefs: 0x5d0
   __DATA_CONST.__objc_superrefs: 0x10
   __DATA_CONST.__got: 0x0
-  __AUTH_CONST.__const: 0x20f8
-  __AUTH_CONST.__cfstring: 0x3c0
-  __AUTH_CONST.__objc_const: 0xb68
+  __AUTH_CONST.__const: 0x2198
+  __AUTH_CONST.__cfstring: 0x560
+  __AUTH_CONST.__objc_const: 0xbc8
   __AUTH_CONST.__weak_auth_got: 0x20
   __AUTH_CONST.__objc_intobj: 0x108
   __AUTH_CONST.__auth_got: 0x2a0
   __AUTH.__objc_data: 0x50
-  __DATA.__objc_ivar: 0xa4
+  __DATA.__objc_ivar: 0xac
   __DATA.__data: 0xd0
   __DATA_DIRTY.__objc_data: 0x50
   __DATA_DIRTY.__bss: 0x40

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 789
-  Symbols:   1436
-  CStrings:  167
+  Functions: 795
+  Symbols:   1458
+  CStrings:  182
 
Symbols:
+ -[SASInterfaceTouch aod_adapt_data]
+ -[SASInterfaceTouch aod_contact_data]
+ -[SASInterfaceTouch setAod_adapt_data:]
+ -[SASInterfaceTouch setAod_contact_data:]
+ GCC_except_table118
+ GCC_except_table129
+ GCC_except_table130
+ GCC_except_table140
+ _OBJC_IVAR_$_SASInterfaceTouch._aod_adapt_data
+ _OBJC_IVAR_$_SASInterfaceTouch._aod_contact_data
+ __ZN13PlainDataNodeI28PhoneAODContactResidencyDataE12injectBufferEPKhm
+ __ZN13PlainDataNodeI28PhoneAODContactResidencyDataED0Ev
+ __ZN13PlainDataNodeI28PhoneAODContactResidencyDataED1Ev
+ __ZN13PlainDataNodeI33PhoneAODAdaptCadenceResidencyDataE12injectBufferEPKhm
+ __ZN13PlainDataNodeI33PhoneAODAdaptCadenceResidencyDataED0Ev
+ __ZN13PlainDataNodeI33PhoneAODAdaptCadenceResidencyDataED1Ev
+ __ZNK13PlainDataNodeI28PhoneAODContactResidencyDataE12sendCallbackEPFvRK22AlgDataCallbackContentERS2_
+ __ZNK13PlainDataNodeI33PhoneAODAdaptCadenceResidencyDataE12sendCallbackEPFvRK22AlgDataCallbackContentERS2_
+ __ZTI13PlainDataNodeI28PhoneAODContactResidencyDataE
+ __ZTI13PlainDataNodeI33PhoneAODAdaptCadenceResidencyDataE
+ __ZTS13PlainDataNodeI28PhoneAODContactResidencyDataE
+ __ZTS13PlainDataNodeI33PhoneAODAdaptCadenceResidencyDataE
+ __ZTV13PlainDataNodeI28PhoneAODContactResidencyDataE
+ __ZTV13PlainDataNodeI33PhoneAODAdaptCadenceResidencyDataE
+ __ZZ39-[SASInterfaceTouch configureCallbacks]EN4$_188__invokeERK22AlgDataCallbackContent
+ __ZZ39-[SASInterfaceTouch configureCallbacks]EN4$_198__invokeERK22AlgDataCallbackContent
- GCC_except_table110
- GCC_except_table125
- GCC_except_table126
- GCC_except_table134
CStrings:
+ "24C5055a"
+ "AOD CA Q2: default=%u fast=%u slow=%u total=%u panel=%u"
+ "AOD CA Q4: absent=%u low=%u mid=%u high=%u pocket=%u grip=%u total=%u panel=%u"
+ "AggDurationAdaptDefaultMs"
+ "AggDurationAdaptFastMs"
+ "AggDurationAdaptSlowMs"
+ "AggDurationContactAbsentMs"
+ "AggDurationCoverageHighMs"
+ "AggDurationCoverageLowMs"
+ "AggDurationCoverageMidMs"
+ "AggDurationGripDetectedMs"
+ "AggDurationPocketDetectedMs"
+ "Panel"
+ "SensingAlgsService-72.1.1~89"
+ "TotalDurationMs"
+ "com.apple.Multitouch.EmbeddedStatistics.AoDAdaptCadenceResidency"
+ "com.apple.Multitouch.EmbeddedStatistics.AoDContactResidency"
- "24C5048a"
- "SensingAlgsService-72.1~1098"
```
