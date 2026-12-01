## IntelligenceFlowPlannerRuntime

> `/System/Library/PrivateFrameworks/IntelligenceFlowPlannerRuntime.framework/IntelligenceFlowPlannerRuntime`

```diff

-3610.25.4.551.4
-  __TEXT.__text: 0x86f7ac
+3610.25.5.501.12
+  __TEXT.__text: 0x87ad9c
   __TEXT.__objc_methlist: 0x34c
-  __TEXT.__const: 0x2f650
-  __TEXT.__cstring: 0x1dfea
-  __TEXT.__swift5_typeref: 0xf73a
-  __TEXT.__constg_swiftt: 0xd3dc
-  __TEXT.__swift5_fieldmd: 0xe1cc
+  __TEXT.__const: 0x2f9d0
+  __TEXT.__cstring: 0x1e0ca
+  __TEXT.__swift5_typeref: 0xf85a
+  __TEXT.__constg_swiftt: 0xd578
+  __TEXT.__swift5_fieldmd: 0xe350
   __TEXT.__swift5_builtin: 0x370
-  __TEXT.__swift5_reflstr: 0xc803
+  __TEXT.__swift5_reflstr: 0xc983
   __TEXT.__swift5_assocty: 0xa40
-  __TEXT.__swift5_proto: 0x1b8c
-  __TEXT.__swift5_types: 0x1090
-  __TEXT.__oslogstring: 0x27e2c
-  __TEXT.__swift5_capture: 0x9198
-  __TEXT.__swift_as_entry: 0x14e0
-  __TEXT.__swift_as_ret: 0x1d80
-  __TEXT.__swift_as_cont: 0x397c
-  __TEXT.__swift5_protos: 0x1e8
+  __TEXT.__swift5_proto: 0x1b98
+  __TEXT.__swift5_types: 0x10ac
   __TEXT.__swift5_mpenum: 0x114
+  __TEXT.__oslogstring: 0x280ac
+  __TEXT.__swift5_capture: 0x9168
+  __TEXT.__swift_as_entry: 0x1520
+  __TEXT.__swift_as_ret: 0x1dcc
+  __TEXT.__swift_as_cont: 0x3a30
+  __TEXT.__swift5_protos: 0x1e8
   __TEXT.__gcc_except_tab: 0x34c
-  __TEXT.__unwind_info: 0x1dd98
-  __TEXT.__eh_frame: 0x4ba40
+  __TEXT.__unwind_info: 0x1ea18
+  __TEXT.__eh_frame: 0x4c1f0
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
   __DATA_CONST.__const: 0x858
-  __DATA_CONST.__objc_classlist: 0x510
+  __DATA_CONST.__objc_classlist: 0x518
   __DATA_CONST.__objc_protolist: 0x70
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__weak_got: 0x8
   __DATA_CONST.__objc_selrefs: 0xaa8
   __DATA_CONST.__objc_protorefs: 0x38
   __DATA_CONST.__objc_superrefs: 0x8
-  __DATA_CONST.__got: 0x5ea0
-  __AUTH_CONST.__const: 0x30580
-  __AUTH_CONST.__objc_const: 0xa780
+  __DATA_CONST.__got: 0x5ed8
+  __AUTH_CONST.__const: 0x30560
+  __AUTH_CONST.__objc_const: 0xa850
   __AUTH_CONST.__weak_auth_got: 0x18
-  __AUTH_CONST.__auth_got: 0xd090
-  __AUTH.__objc_data: 0x5e8
-  __AUTH.__data: 0x60b8
+  __AUTH_CONST.__auth_got: 0xd118
+  __AUTH.__objc_data: 0x638
+  __AUTH.__data: 0x6440
   __DATA.__objc_ivar: 0x8
-  __DATA.__data: 0x6780
-  __DATA.__common: 0x248
+  __DATA.__data: 0x68e0
+  __DATA.__common: 0x250
   __DATA_DIRTY.__objc_data: 0xc90
   __DATA_DIRTY.__data: 0x102f0
   __DATA_DIRTY.__bss: 0x8890

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 40967
+  Functions: 41213
   Symbols:   547
-  CStrings:  4410
+  CStrings:  4420
 
CStrings:
+ "%s %{public}s: Found UserContext kept for current turn, using cached results"
+ "MediaPlaybackControls"
+ "UserContextService.fetchRemoteLiveEntities"
+ "[PlannerToolPrecondition:OutdatedClient] tool [%{public}s] does not decide the turn; deciding on the next tool."
+ "[UserContextService] Merging %ld local + %ld remote live entities -> %ld"
+ "[UserContextService] No remote entities will be fetched"
+ "[UserContextService] Remote live entity hydration failed: %s — keeping %ld entities accumulated so far"
+ "[UserContextService] Remote live entity hydration timed out after %s — keeping %ld entities that arrived before the deadline"
+ "[UserContextService] dropped %{public}ld remote live entity(ies) already present on the HAL channel: %{public}s"
+ "[UserContextService] dropped %{public}ld remote local-only live entity(ies)"
+ "dropped client-only after its one with peers"
+ "remoteParticipants"
+ "retrieveClientContext(needsPeerDeviceEntities:consultsTranscript:matchingClientRequestId:)"
+ "retrieveClientContextFromContextStream(for:needsPeerDeviceEntities:matchingClientRequestId:)"
- "%s %{public}s: Found existing UserContext in transcript for current turn, using cached results"
- "[PlannerToolPrecondition:OutdatedClient] planner turn stays on the companion."
- "retrieveClientContext()"
- "retrieveClientContextFromContextStream(for:)"
```
