## CoreSpeechFoundation

> `/System/Library/PrivateFrameworks/CoreSpeechFoundation.framework/CoreSpeechFoundation`

```diff

-3610.19.5.0.0
-  __TEXT.__text: 0xd1568
-  __TEXT.__objc_methlist: 0xe2e0
+3610.19.5.11.2
+  __TEXT.__text: 0xd1ac0
+  __TEXT.__objc_methlist: 0xe358
   __TEXT.__const: 0x1088
   __TEXT.__dlopen_cstrs: 0x24a
   __TEXT.__constg_swiftt: 0x2cc
   __TEXT.__swift5_typeref: 0x1dc
   __TEXT.__swift5_builtin: 0x28
   __TEXT.__swift5_types: 0x30
-  __TEXT.__cstring: 0x17805
+  __TEXT.__cstring: 0x17886
   __TEXT.__swift5_reflstr: 0x278
   __TEXT.__swift5_assocty: 0x78
   __TEXT.__swift5_fieldmd: 0x250
   __TEXT.__swift5_proto: 0x74
   __TEXT.__swift5_mpenum: 0x8
   __TEXT.__gcc_except_tab: 0x3eec
-  __TEXT.__oslogstring: 0x131e2
-  __TEXT.__unwind_info: 0x4d10
+  __TEXT.__oslogstring: 0x132b7
+  __TEXT.__unwind_info: 0x4d38
   __TEXT.__eh_frame: 0x270
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0

   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
   __DATA_CONST.__const: 0x29f0
-  __DATA_CONST.__objc_classlist: 0x790
+  __DATA_CONST.__objc_classlist: 0x798
   __DATA_CONST.__objc_catlist: 0x58
   __DATA_CONST.__objc_protolist: 0x238
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__weak_got: 0x18
-  __DATA_CONST.__objc_selrefs: 0x79e0
+  __DATA_CONST.__objc_selrefs: 0x79f8
   __DATA_CONST.__objc_protorefs: 0x30
-  __DATA_CONST.__objc_superrefs: 0x598
+  __DATA_CONST.__objc_superrefs: 0x5a0
   __DATA_CONST.__objc_arraydata: 0x1c8
-  __DATA_CONST.__got: 0x1088
-  __AUTH_CONST.__const: 0x1c20
+  __DATA_CONST.__got: 0x1098
+  __AUTH_CONST.__const: 0x1c40
   __AUTH_CONST.__cfstring: 0xa0c0
-  __AUTH_CONST.__objc_const: 0x15d08
+  __AUTH_CONST.__objc_const: 0x15de0
   __AUTH_CONST.__weak_auth_got: 0x28
   __AUTH_CONST.__objc_dictobj: 0x1e0
   __AUTH_CONST.__objc_intobj: 0x4f8
   __AUTH_CONST.__objc_arrayobj: 0xa8
   __AUTH_CONST.__objc_doubleobj: 0x10
   __AUTH_CONST.__objc_floatobj: 0x1a0
-  __AUTH_CONST.__auth_got: 0x1008
-  __AUTH.__objc_data: 0x448
-  __DATA.__objc_ivar: 0xe70
+  __AUTH_CONST.__auth_got: 0x1010
+  __AUTH.__objc_data: 0x498
+  __DATA.__objc_ivar: 0xe78
   __DATA.__data: 0x1b20
   __DATA_DIRTY.__objc_data: 0x4810
   __DATA_DIRTY.__data: 0x2e8

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 5447
-  Symbols:   10220
-  CStrings:  3952
+  Functions: 5458
+  Symbols:   10243
+  CStrings:  3957
 
Symbols:
+ +[CSIntelligenceAsrOnServerEnabledMonitor sharedInstance]
+ -[CSIntelligenceAsrOnServerEnabledMonitor _checkAsrOnServerEnabled]
+ -[CSIntelligenceAsrOnServerEnabledMonitor _didReceiveAsrOnServerEnabledChanged:]
+ -[CSIntelligenceAsrOnServerEnabledMonitor _notifyObserver:withEnabled:]
+ -[CSIntelligenceAsrOnServerEnabledMonitor _startMonitoringWithQueue:]
+ -[CSIntelligenceAsrOnServerEnabledMonitor _stopMonitoring]
+ -[CSIntelligenceAsrOnServerEnabledMonitor init]
+ -[CSIntelligenceAsrOnServerEnabledMonitor isEnabled]
+ GCC_except_table4881
+ GCC_except_table4891
+ GCC_except_table4947
+ GCC_except_table4952
+ GCC_except_table4955
+ GCC_except_table4957
+ GCC_except_table4959
+ GCC_except_table4960
+ GCC_except_table4962
+ GCC_except_table4964
+ GCC_except_table4965
+ GCC_except_table4967
+ GCC_except_table5003
+ GCC_except_table5069
+ GCC_except_table5074
+ GCC_except_table5115
+ GCC_except_table5181
+ _AFDeviceIsLinwoodCapableWithAsrOnServer
+ _AFMeDeviceLinwoodEnablementDidChangeNotification
+ _OBJC_CLASS_$_CSIntelligenceAsrOnServerEnabledMonitor
+ _OBJC_IVAR_$_CSIntelligenceAsrOnServerEnabledMonitor._isAsrOnServerEnabled
+ _OBJC_IVAR_$_CSIntelligenceAsrOnServerEnabledMonitor._notifyToken
+ _OBJC_METACLASS_$_CSIntelligenceAsrOnServerEnabledMonitor
+ __OBJC_$_CLASS_METHODS_CSIntelligenceAsrOnServerEnabledMonitor
+ __OBJC_$_INSTANCE_METHODS_CSIntelligenceAsrOnServerEnabledMonitor
+ __OBJC_$_INSTANCE_VARIABLES_CSIntelligenceAsrOnServerEnabledMonitor
+ __OBJC_CLASS_RO_$_CSIntelligenceAsrOnServerEnabledMonitor
+ __OBJC_METACLASS_RO_$_CSIntelligenceAsrOnServerEnabledMonitor
+ ___57+[CSIntelligenceAsrOnServerEnabledMonitor sharedInstance]_block_invoke
+ ___69-[CSIntelligenceAsrOnServerEnabledMonitor _startMonitoringWithQueue:]_block_invoke
+ ___80-[CSIntelligenceAsrOnServerEnabledMonitor _didReceiveAsrOnServerEnabledChanged:]_block_invoke
+ _isAudioStreamProvidingEnabled.result
- GCC_except_table4870
- GCC_except_table4880
- GCC_except_table4936
- GCC_except_table4937
- GCC_except_table4938
- GCC_except_table4940
- GCC_except_table4941
- GCC_except_table4942
- GCC_except_table4943
- GCC_except_table4944
- GCC_except_table4946
- GCC_except_table4956
- GCC_except_table4992
- GCC_except_table5058
- GCC_except_table5063
- GCC_except_table5104
- GCC_except_table5170
CStrings:
+ "%s Cannot start monitoring Intelligence ASR on server enablement because it was already started"
+ "%s Start monitoring: Intelligence ASR on server enablement"
+ "%s Stop monitoring: Intelligence ASR on server enablement"
+ "-[CSIntelligenceAsrOnServerEnabledMonitor _startMonitoringWithQueue:]"
+ "-[CSIntelligenceAsrOnServerEnabledMonitor _stopMonitoring]"
```
