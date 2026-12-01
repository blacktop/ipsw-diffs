## HSTouchHIDService

> `/System/Library/HIDPlugins/ServicePlugins/HSTouchHIDService.plugin/HSTouchHIDService`

### Sections with Same Size but Changed Content

- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__objc_dictobj`

```diff

-10110.4.0.0.0
-  __TEXT.__text: 0xcdc00
-  __TEXT.__auth_stubs: 0x1920
-  __TEXT.__objc_stubs: 0x7b40
-  __TEXT.__init_offsets: 0x150c
-  __TEXT.__objc_methlist: 0x5560
-  __TEXT.__const: 0x3e7e
-  __TEXT.__gcc_except_tab: 0xeb0c
-  __TEXT.__cstring: 0xc1f1
-  __TEXT.__oslogstring: 0x4caa
-  __TEXT.__objc_methname: 0x90eb
-  __TEXT.__objc_classname: 0xbb0
-  __TEXT.__objc_methtype: 0x590c
-  __TEXT.__unwind_info: 0x6b18
-  __DATA_CONST.__const: 0x1dd8
-  __DATA_CONST.__cfstring: 0x7760
-  __DATA_CONST.__objc_classlist: 0x3c8
+10110.7.0.0.0
+  __TEXT.__text: 0xd23c8
+  __TEXT.__auth_stubs: 0x1930
+  __TEXT.__objc_stubs: 0x7ee0
+  __TEXT.__init_offsets: 0x1510
+  __TEXT.__objc_methlist: 0x57f8
+  __TEXT.__const: 0x420e
+  __TEXT.__gcc_except_tab: 0xed68
+  __TEXT.__cstring: 0xc881
+  __TEXT.__oslogstring: 0x51be
+  __TEXT.__objc_methname: 0x9a0c
+  __TEXT.__objc_classname: 0xbde
+  __TEXT.__objc_methtype: 0x5afd
+  __TEXT.__unwind_info: 0x6cd8
+  __DATA_CONST.__const: 0x1df8
+  __DATA_CONST.__cfstring: 0x7a00
+  __DATA_CONST.__objc_classlist: 0x3e0
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x60
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_protorefs: 0x18
-  __DATA_CONST.__objc_superrefs: 0x2d0
+  __DATA_CONST.__objc_superrefs: 0x2e8
   __DATA_CONST.__objc_intobj: 0x6a8
   __DATA_CONST.__objc_doubleobj: 0xc0
   __DATA_CONST.__objc_arraydata: 0x508
   __DATA_CONST.__objc_arrayobj: 0x168
   __DATA_CONST.__objc_floatobj: 0x20
   __DATA_CONST.__objc_dictobj: 0x230
-  __DATA_CONST.__auth_got: 0xca0
-  __DATA_CONST.__got: 0x2c8
-  __DATA.__objc_const: 0x9eb8
-  __DATA.__objc_selrefs: 0x2448
-  __DATA.__objc_ivar: 0x730
-  __DATA.__objc_data: 0x25d0
-  __DATA.__data: 0x1610
+  __DATA_CONST.__auth_got: 0xca8
+  __DATA_CONST.__got: 0x2d0
+  __DATA.__objc_const: 0xa5e8
+  __DATA.__objc_selrefs: 0x25d8
+  __DATA.__objc_ivar: 0x7a8
+  __DATA.__objc_data: 0x26c0
+  __DATA.__data: 0x1620
   __DATA.__common: 0x890
   - /AppleInternal/Library/Frameworks/HIDSensingInternalSupport.framework/HIDSensingInternalSupport
   - /System/Library/Frameworks/CoreFoundation.framework/CoreFoundation

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 5288
-  Symbols:   7656
-  CStrings:  4206
+  Functions: 5401
+  Symbols:   7819
+  CStrings:  4404
 
Symbols:
+ -[HIDParser .cxx_destruct]
+ -[HIDParser analyticsFeatureReportID]
+ -[HIDParser collectionsStack]
+ -[HIDParser continuousReportingFeatureReportID]
+ -[HIDParser declaresTouchValid]
+ -[HIDParser firmwareVersionFeatureReportID]
+ -[HIDParser globalsStack]
+ -[HIDParser initWithReportDescriptor:error:]
+ -[HIDParser inputReports]
+ -[HIDParser logicalHeight]
+ -[HIDParser logicalWidth]
+ -[HIDParser logicalX]
+ -[HIDParser logicalY]
+ -[HIDParser maxContacts]
+ -[HIDParser newError:error:]
+ -[HIDParser parsePathsInputReport:hand:error:]
+ -[HIDParser pathsInputReportID]
+ -[HIDParser pathsReportIDSet]
+ -[HIDParser physicalHeight]
+ -[HIDParser physicalWidth]
+ -[HIDParser physicalX]
+ -[HIDParser physicalY]
+ -[HIDParser processCollection:locals:]
+ -[HIDParser processEndCollectionForReportId:]
+ -[HIDParser processFeatureItem:locals:]
+ -[HIDParser processInputItem:locals:]
+ -[HIDParser processOutputItem:locals:]
+ -[HIDParser reportRateFeatureReportID]
+ -[HIDParser scanDiagnosticsFeatureReportID]
+ -[HIDParser setCollectionsStack:]
+ -[HIDParser setGlobalsStack:]
+ -[HIDParser setInputReports:]
+ -[HIDParser surfaceSwitchFeatureReportID]
+ -[HIDParser tryToFillInFinger:forHand:withValue:UsagePage:Usage:Globals:]
+ -[HSTFrameParser _handleHIDSPIFrame:]
+ -[HSTFrameParser _hidspiSABinFrameFromReport:]
+ -[HSTFrameParser digitizerReportParser]
+ -[HSTFrameParser setDigitizerReportParser:]
+ -[HSTHIDDeviceRouter _activateProxyHIDDeviceWithConfig:queue:]
+ -[HSTHIDDeviceRouter _findProxyDeviceConfig:]
+ -[HSTHIDDeviceRouter activateProxyHIDDevice]
+ -[HSTHIDDeviceRouter allowsReportID:]
+ -[HSTMSHIDSPIReportParser .cxx_destruct]
+ -[HSTMSHIDSPIReportParser decodeReport:intoContacts:count:maxContacts:]
+ -[HSTMSHIDSPIReportParser digitizerReportIDs]
+ -[HSTMSHIDSPIReportParser initWithReportDescriptor:error:]
+ -[HSTMSHIDSPIReportParser maxContactCount]
+ -[HSTSensingAlgs _handleScreenOrientationEvent:]
+ -[HSTSensingAlgs _handleTouchModeEvent:]
+ -[HSTSensingAlgsConfig setUseMSHIDSPITransport:]
+ -[HSTSensingAlgsConfig useMSHIDSPITransport]
+ -[SimpleStack .cxx_destruct]
+ -[SimpleStack init]
+ -[SimpleStack pop:length:]
+ -[SimpleStack push:length:]
+ /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Binaries/Multitouch/install/Symbols/BuiltProducts/libHSTPipeline.a(HIDParser.o)
+ /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Binaries/Multitouch/install/Symbols/BuiltProducts/libHSTPipeline.a(HSTMSHIDSPIReportParser.o)
+ /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Binaries/Multitouch/install/Symbols/BuiltProducts/libHSTPipeline.a(ParserLogging.o)
+ /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Binaries/Multitouch/install/Symbols/BuiltProducts/libHSTPipeline.a(SimpleStack.o)
+ /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/Multitouch/HIDSensingTouch/HSTPipeline/MSHIDSPIParsing/
+ GCC_except_table179
+ HIDParser.m
+ HSTMSHIDSPIReportParser.mm
+ ParserLogging.m
+ SimpleStack.m
+ _MTLoggingHIDParser
+ _MTLoggingHIDParser.__logObj
+ _MTLoggingHIDParser.onceToken
+ _OBJC_CLASS_$_HIDParser
+ _OBJC_CLASS_$_HSTMSHIDSPIReportParser
+ _OBJC_CLASS_$_SimpleStack
+ _OBJC_IVAR_$_HIDParser._analyticsFeatureReportID
+ _OBJC_IVAR_$_HIDParser._collectionsStack
+ _OBJC_IVAR_$_HIDParser._continuousReportingFeatureReportID
+ _OBJC_IVAR_$_HIDParser._declaresTouchValid
+ _OBJC_IVAR_$_HIDParser._firmwareVersionFeatureReportID
+ _OBJC_IVAR_$_HIDParser._globalsStack
+ _OBJC_IVAR_$_HIDParser._inputReports
+ _OBJC_IVAR_$_HIDParser._logicalHeight
+ _OBJC_IVAR_$_HIDParser._logicalWidth
+ _OBJC_IVAR_$_HIDParser._logicalX
+ _OBJC_IVAR_$_HIDParser._logicalY
+ _OBJC_IVAR_$_HIDParser._maxContacts
+ _OBJC_IVAR_$_HIDParser._pathsInputReportID
+ _OBJC_IVAR_$_HIDParser._pathsReportIDSet
+ _OBJC_IVAR_$_HIDParser._physicalHeight
+ _OBJC_IVAR_$_HIDParser._physicalWidth
+ _OBJC_IVAR_$_HIDParser._physicalX
+ _OBJC_IVAR_$_HIDParser._physicalY
+ _OBJC_IVAR_$_HIDParser._reportRateFeatureReportID
+ _OBJC_IVAR_$_HIDParser._scanDiagnosticsFeatureReportID
+ _OBJC_IVAR_$_HIDParser._surfaceSwitchFeatureReportID
+ _OBJC_IVAR_$_HSTFrameParser._digitizerReportParser
+ _OBJC_IVAR_$_HSTFrameParser._hidspiFrameId
+ _OBJC_IVAR_$_HSTFrameParser._hidspiPathCollectionBuffer
+ _OBJC_IVAR_$_HSTFrameParser._hidspiSABinPacketBuffer
+ _OBJC_IVAR_$_HSTHIDDeviceRouter._proxyDeviceConfig
+ _OBJC_IVAR_$_HSTHIDDeviceRouter._queue
+ _OBJC_IVAR_$_HSTMSHIDSPIReportParser._hidParser
+ _OBJC_IVAR_$_HSTSensingAlgsConfig._useMSHIDSPITransport
+ _OBJC_IVAR_$_SimpleStack._stackArray
+ _OBJC_METACLASS_$_HIDParser
+ _OBJC_METACLASS_$_HSTMSHIDSPIReportParser
+ _OBJC_METACLASS_$_SimpleStack
+ _ScalePhysicalValue
+ __OBJC_$_INSTANCE_METHODS_HIDParser
+ __OBJC_$_INSTANCE_METHODS_HSTMSHIDSPIReportParser
+ __OBJC_$_INSTANCE_METHODS_SimpleStack
+ __OBJC_$_INSTANCE_VARIABLES_HIDParser
+ __OBJC_$_INSTANCE_VARIABLES_HSTMSHIDSPIReportParser
+ __OBJC_$_INSTANCE_VARIABLES_SimpleStack
+ __OBJC_$_PROP_LIST_HIDParser
+ __OBJC_$_PROP_LIST_HSTFrameParser
+ __OBJC_$_PROP_LIST_HSTMSHIDSPIReportParser
+ __OBJC_CLASS_RO_$_HIDParser
+ __OBJC_CLASS_RO_$_HSTMSHIDSPIReportParser
+ __OBJC_CLASS_RO_$_SimpleStack
+ __OBJC_METACLASS_RO_$_HIDParser
+ __OBJC_METACLASS_RO_$_HSTMSHIDSPIReportParser
+ __OBJC_METACLASS_RO_$_SimpleStack
+ __ZGVN6HSUtil8CoderKey7LiteralIJLc104ELc105ELc100ELc115ELc112ELc105ELc67ELc111ELc110ELc102ELc105ELc103EEE3KeyE
+ __ZN11HSTPipeline21MSHIDSPIConfiguration11fromServiceEj
+ __ZN11HSTPipeline21MSHIDSPIConfiguration6decodeERN6HSUtil7DecoderE
+ __ZN14SABinaryWriter13initRunHeaderE18_SABinaryFrameTypettPKv
+ __ZN14SABinaryWriter17addInjExtDataImplE19_SABinaryInjExtTypeyybtjPKv
+ __ZN14SABinaryWriter9writeDataEtjPKv
+ __ZN6HSUtil11DynamicCastI17HSTTouchModeEventEEPT_P11objc_object
+ __ZN6HSUtil11DynamicCastI25HSTScreenOrientationEventEEPT_P11objc_object
+ __ZN6HSUtil7Decoder12_readCodableIN11HSTPipeline21MSHIDSPIConfigurationEEEvRmRT_
+ __ZN6HSUtil7Decoder12decodeNSDataEv
+ __ZN6HSUtil7Decoder13decodeCodableIN11HSTPipeline21MSHIDSPIConfigurationEEEvRKNS_8CoderKeyERT_
+ __ZN6HSUtil7Encoder13encodeCodableIN11HSTPipeline21MSHIDSPIConfigurationEEEvRKNS_8CoderKeyERT_
+ __ZN6HSUtil8CoderKey7LiteralIJLc104ELc105ELc100ELc115ELc112ELc105ELc67ELc111ELc110ELc102ELc105ELc103EEE3KeyE
+ __ZN6HSUtil8CoderKey7LiteralIJLc104ELc105ELc100ELc115ELc112ELc105ELc67ELc111ELc110ELc102ELc105ELc103EEE4_StrE
+ __ZNK11HSTPipeline21MSHIDSPIConfiguration6encodeERN6HSUtil7EncoderE
+ __ZZ28HIDSPIMachTimeToMicrosecondsyE13sTimebaseInfo
+ ___62-[HSTHIDDeviceRouter _activateProxyHIDDeviceWithConfig:queue:]_block_invoke
+ ___MTLoggingHIDParser_block_invoke
+ ___exp10
+ _objc_msgSend$_activateProxyHIDDeviceWithConfig:queue:
+ _objc_msgSend$_findProxyDeviceConfig:
+ _objc_msgSend$_handleHIDSPIFrame:
+ _objc_msgSend$_hidspiSABinFrameFromReport:
+ _objc_msgSend$activateProxyHIDDevice
+ _objc_msgSend$allowsReportID:
+ _objc_msgSend$declaresTouchValid
+ _objc_msgSend$decodeReport:intoContacts:count:maxContacts:
+ _objc_msgSend$initWithReportDescriptor:error:
+ _objc_msgSend$maxContactCount
+ _objc_msgSend$maxContacts
+ _objc_msgSend$newError:error:
+ _objc_msgSend$parsePathsInputReport:hand:error:
+ _objc_msgSend$pathsInputReportID
+ _objc_msgSend$pathsReportIDSet
+ _objc_msgSend$physicalX
+ _objc_msgSend$physicalY
+ _objc_msgSend$pop:length:
+ _objc_msgSend$processCollection:locals:
+ _objc_msgSend$processEndCollectionForReportId:
+ _objc_msgSend$processFeatureItem:locals:
+ _objc_msgSend$processInputItem:locals:
+ _objc_msgSend$processOutputItem:locals:
+ _objc_msgSend$push:length:
+ _objc_msgSend$removeLastObject
+ _objc_msgSend$set
+ _objc_msgSend$setUseMSHIDSPITransport:
+ _objc_msgSend$setWithObject:
+ _objc_msgSend$tryToFillInFinger:forHand:withValue:UsagePage:Usage:Globals:
+ _objc_msgSend$unsignedShortValue
+ _objc_msgSend$useMSHIDSPITransport
- -[HSTHIDDeviceRouter _configureProxyHIDDeviceWithConfig:queue:]
- -[HSTHIDDeviceRouter _findRoutingOverrideConfigForDevice:]
- GCC_except_table165
- GCC_except_table166
- ___63-[HSTHIDDeviceRouter _configureProxyHIDDeviceWithConfig:queue:]_block_invoke
- _objc_msgSend$_configureProxyHIDDeviceWithConfig:queue:
- _objc_msgSend$_findRoutingOverrideConfigForDevice:
CStrings:
+ "%s %s"
+ "%s HID input report ID 0x%02X contains Finger collections (paths)"
+ "%s HID input report ID 0x%02X contains paths"
+ "%s Height physical %u, logical %u"
+ "%s Max contacts %u"
+ "%s Paths have a HID input report ID 0x%02X"
+ "%s Paths have a different HID input report ID across reports, old:0x%02X new: 0x%02X"
+ "%s Width physical %u, logical %u"
+ "%s X physical %u, logical %u"
+ "%s Y physical %u, logical %u"
+ "-[HIDParser initWithReportDescriptor:error:]"
+ "-[HIDParser processEndCollectionForReportId:]"
+ "-[HIDParser processInputItem:locals:]"
+ "10110.7"
+ "2!"
+ "@\"HIDParser\""
+ "@\"HSTMSHIDSPIReportParser\""
+ "@\"NSMutableData\""
+ "@\"NSMutableSet\""
+ "@\"SimpleStack\""
+ "@24@0:8r^{Config={SurfaceCoordinates=iiii}{SensorSize=II}{MSHIDSPIConfiguration=B@}}16"
+ "@32@0:8@16^@24"
+ "@32@0:8r^{Config={SurfaceCoordinates=iiii}{SensorSize=II}{MSHIDSPIConfiguration=B@}}16@24"
+ "B20@0:8C16"
+ "B32@0:8@16^@24"
+ "B32@0:8^v16Q24"
+ "B32@0:8^{?=IIIIIIIIII}16^{?=[10I]CII[10I]CII[10I]CIII}24"
+ "B40@0:8@16^{?=Q[10{?=BBBSIIIII}]}24^@32"
+ "B48@0:8@16^{?=IBBBdddddddidBBB}24^Q32Q40"
+ "Collection"
+ "Configure for MS HIDSPI transport but missing descriptor"
+ "Configured for MS HIDSPI transport"
+ "Could not allocate collections stack"
+ "Could not allocate globals stack"
+ "Could not allocate input reports dictionary"
+ "Could not allocate report ID sets"
+ "Could not initialize super"
+ "Empty input report"
+ "Error injecting screen orientation to SA: %u"
+ "Error injecting touch mode to SA: 0x%x"
+ "Failed to create HSTFrameParser!"
+ "Failed to initialize digitizer report parser with error: %@"
+ "Found proxy HID device config"
+ "Found proxy HID device usage pair"
+ "Globals"
+ "HIDParser"
+ "HSTFrameParser: reportID=0x%02x contact[%lu] index=%u touching=%d inRange=%d valid=%d pos=(%.3f,%.3f) width=%.3f height=%.3f twist=%.3f hasUnfilteredXY=%d hasSignalSum=%d hasRadiusAccuracy=%d path_flags=0x%02x (frame_id=%u)"
+ "HSTFrameParser: reportID=0x%02x decoded %lu HIDSPI contact(s)"
+ "HSTFrameParser: reportID=0x%02x failed to add PathCollection injection data (num_contacts=%u, handSize=%zu, maxSize=%zu)"
+ "HSTFrameParser: reportID=0x%02x failed to initialize SABinary writer (SA reportID=0x%02x, frame_id=%u, maxSize=%zu)"
+ "HSTFrameParser: reportID=0x%02x is not a digitizer report"
+ "HSTMSHIDSPIReportParser"
+ "Height logical is different across fingers"
+ "Height logical unit is not 0"
+ "Height physical is different across fingers"
+ "Height physical minimum is not 0"
+ "Height unit is not cm"
+ "Invalid report descriptor length"
+ "Locals"
+ "Matched proxy HID device"
+ "Missing globals or locals"
+ "No HID devices matched proxy HID device criteria"
+ "No proxy HID device config"
+ "No proxy HID device config available; nothing to configure"
+ "No report IDs specified for proxy HID Device"
+ "PosX logical unit is not 0"
+ "PosX physical minimum is not 0"
+ "PosX unit is not cm"
+ "PosY logical unit is not 0"
+ "PosY physical minimum is not 0"
+ "PosY unit is not cm"
+ "Proxy HID device config missing usage page or usage"
+ "Reached end of buffer while extracting bits"
+ "Report descriptor does not contain this input report"
+ "Screen orientation injected to SA: %u"
+ "SimpleStack"
+ "T@\"HSTMSHIDSPIReportParser\",&,N,V_digitizerReportParser"
+ "T@\"NSMutableDictionary\",&,N,V_inputReports"
+ "T@\"NSMutableSet\",R,N,V_pathsReportIDSet"
+ "T@\"NSSet\",R,N"
+ "T@\"SimpleStack\",&,N,V_collectionsStack"
+ "T@\"SimpleStack\",&,N,V_globalsStack"
+ "TB,N,V_useMSHIDSPITransport"
+ "TB,R,N,V_declaresTouchValid"
+ "TC,R,N,V_analyticsFeatureReportID"
+ "TC,R,N,V_continuousReportingFeatureReportID"
+ "TC,R,N,V_firmwareVersionFeatureReportID"
+ "TC,R,N,V_maxContacts"
+ "TC,R,N,V_pathsInputReportID"
+ "TC,R,N,V_reportRateFeatureReportID"
+ "TC,R,N,V_scanDiagnosticsFeatureReportID"
+ "TC,R,N,V_surfaceSwitchFeatureReportID"
+ "TI,R,N,V_logicalHeight"
+ "TI,R,N,V_logicalWidth"
+ "TI,R,N,V_logicalX"
+ "TI,R,N,V_logicalY"
+ "TQ,R,N"
+ "Tf,R,N,V_physicalHeight"
+ "Tf,R,N,V_physicalWidth"
+ "Tf,R,N,V_physicalX"
+ "Tf,R,N,V_physicalY"
+ "This is not a paths input report"
+ "Too many designator indexes"
+ "Too many string indexes"
+ "Too many usages"
+ "Touch mode injected to SA: 0x%x"
+ "TouchModes"
+ "Twist logical maximum is not 255"
+ "Twist logical unit is not 0"
+ "Twist physical maximum is not 314 (100*π)"
+ "Twist physical minimum is not 0"
+ "Twist unit exponent is not 10e-2"
+ "Twist unit is not radians"
+ "Unknown global item found"
+ "Unknown main item found"
+ "Unsupported bTag: reserved"
+ "UseMSHIDSPITransport"
+ "Width logical is different across fingers"
+ "Width logical unit is not 0"
+ "Width physical is different across fingers"
+ "Width physical minimum is not 0"
+ "Width unit is not cm"
+ "X logical is different across fingers"
+ "X physical is different across fingers"
+ "Y logical is different across fingers"
+ "Y physical is different across fingers"
+ "_activateProxyHIDDeviceWithConfig:queue:"
+ "_analyticsFeatureReportID"
+ "_collectionsStack"
+ "_continuousReportingFeatureReportID"
+ "_declaresTouchValid"
+ "_digitizerReportParser"
+ "_findProxyDeviceConfig:"
+ "_firmwareVersionFeatureReportID"
+ "_globalsStack"
+ "_handleHIDSPIFrame:"
+ "_hidParser"
+ "_hidspiFrameId"
+ "_hidspiPathCollectionBuffer"
+ "_hidspiSABinFrameFromReport:"
+ "_hidspiSABinPacketBuffer"
+ "_inputReports"
+ "_logicalHeight"
+ "_logicalWidth"
+ "_logicalX"
+ "_logicalY"
+ "_maxContacts"
+ "_pathsInputReportID"
+ "_pathsReportIDSet"
+ "_physicalHeight"
+ "_physicalWidth"
+ "_physicalX"
+ "_physicalY"
+ "_proxyDeviceConfig"
+ "_reportRateFeatureReportID"
+ "_scanDiagnosticsFeatureReportID"
+ "_stackArray"
+ "_surfaceSwitchFeatureReportID"
+ "_useMSHIDSPITransport"
+ "activateProxyHIDDevice"
+ "allowsReportID:"
+ "analyticsFeatureReportID"
+ "bool HSTPipeline::MSHIDSPIConfiguration::decode(HSUtil::Decoder &)"
+ "collectionsStack"
+ "continuousReportingFeatureReportID"
+ "declaresTouchValid"
+ "decodeReport:intoContacts:count:maxContacts:"
+ "digitizerReportIDs"
+ "digitizerReportParser"
+ "firmwareVersionFeatureReportID"
+ "globalsStack"
+ "initWithReportDescriptor:error:"
+ "inputReports"
+ "logicalHeight"
+ "logicalWidth"
+ "logicalX"
+ "logicalY"
+ "maxContactCount"
+ "maxContacts"
+ "newError:error:"
+ "parsePathsInputReport:hand:error:"
+ "parser"
+ "pathsInputReportID"
+ "pathsReportIDSet"
+ "physicalHeight"
+ "physicalWidth"
+ "physicalX"
+ "physicalY"
+ "pop:length:"
+ "processCollection:locals:"
+ "processEndCollectionForReportId:"
+ "processFeatureItem:locals:"
+ "processInputItem:locals:"
+ "processOutputItem:locals:"
+ "push:length:"
+ "removeLastObject"
+ "reportRateFeatureReportID"
+ "scanDiagnosticsFeatureReportID"
+ "set"
+ "setCollectionsStack:"
+ "setDigitizerReportParser:"
+ "setGlobalsStack:"
+ "setInputReports:"
+ "setUseMSHIDSPITransport:"
+ "setWithObject:"
+ "surfaceSwitchFeatureReportID"
+ "tryToFillInFinger:forHand:withValue:UsagePage:Usage:Globals:"
+ "unsignedShortValue"
+ "useMSHIDSPITransport"
+ "v32@0:8r^v16Q24"
+ "v52@0:8C16^{?=Q[10{?=BBBSIIIII}]}20Q28I36I40r^{?=IIIIIIIIII}44"
+ "{Config=\"surfaceCoordinates\"{SurfaceCoordinates=\"left\"i\"right\"i\"bottom\"i\"top\"i}\"sensorSize\"{SensorSize=\"width\"I\"height\"I}\"mshidspiConfig\"{MSHIDSPIConfiguration=\"useMSHIDSPITransport\"B\"descriptor\"@\"NSData\"}}"
- "\"!"
- "10110.4"
- "@24@0:8r^{Config={SurfaceCoordinates=iiii}{SensorSize=II}}16"
- "@32@0:8r^{Config={SurfaceCoordinates=iiii}{SensorSize=II}}16@24"
- "Custom report routing config missing usage page or usage"
- "Found custom report routing config"
- "Found custom report routing usage pair"
- "Matched HID devices for custom routing"
- "No custom report routing specified"
- "No matching HID devices found for custom routing"
- "No report IDs specified for custom routing"
- "_configureProxyHIDDeviceWithConfig:queue:"
- "_findRoutingOverrideConfigForDevice:"
- "{Config=\"surfaceCoordinates\"{SurfaceCoordinates=\"left\"i\"right\"i\"bottom\"i\"top\"i}\"sensorSize\"{SensorSize=\"width\"I\"height\"I}}"
```
