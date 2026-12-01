## MediaExperience

> `/System/Library/PrivateFrameworks/MediaExperience.framework/MediaExperience`

```diff

-390.9.1.0.0
-  __TEXT.__text: 0x257e14
+390.9.1.1.2
+  __TEXT.__text: 0x258df4
   __TEXT.__delay_helper: 0x304
   __TEXT.__lazy_helpers: 0xfc
   __TEXT.__objc_methlist: 0x8da8
-  __TEXT.__cstring: 0x39fc6
+  __TEXT.__cstring: 0x3a085
   __TEXT.__const: 0x1d40
-  __TEXT.__gcc_except_tab: 0x5068
-  __TEXT.__oslogstring: 0x53432
+  __TEXT.__gcc_except_tab: 0x50ec
+  __TEXT.__oslogstring: 0x536c6
   __TEXT.__dlopen_cstrs: 0x613
-  __TEXT.__unwind_info: 0x82c8
+  __TEXT.__unwind_info: 0x82f0
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_superrefs: 0x318
   __DATA_CONST.__objc_arraydata: 0xf8
   __DATA_CONST.__got: 0xd58
-  __AUTH_CONST.__const: 0x4ac8
-  __AUTH_CONST.__cfstring: 0x1c860
+  __AUTH_CONST.__const: 0x4ae8
+  __AUTH_CONST.__cfstring: 0x1c900
   __AUTH_CONST.__objc_const: 0xda08
   __AUTH_CONST.__weak_auth_got: 0x18
   __AUTH_CONST.__lazy_load_got: 0x10

   - /usr/lib/libbsm.0.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 10316
-  Symbols:   13814
-  CStrings:  10142
+  Functions: 10322
+  Symbols:   13822
+  CStrings:  10156
 
Symbols:
+ _FigRoutingManager_ClearPendingAddsForContext
+ _FigRoutingManager_ExecutePendingAddsForContext
+ ___routingManager_getPendingAddsStorage_block_invoke
+ _objc_sync_enter
+ _objc_sync_exit
+ _routingManager_queuePendingAddForContext
+ _sPendingAddsForContext
+ _sPendingAddsOnceToken
CStrings:
+ "-FigRoutingManager- %s: Adding endpoint to the aggregate: routeUID=%{public}@, name=%{public}@, endpoint=[%p], routingContextUUID=%{public}@"
+ "-FigRoutingManager- %s: Aggregate not activated, queueing add for activation completion callback"
+ "-FigRoutingManager- %s: Not adding DISSOCIATED endpoint to aggregate: routeUID=%{public}@, name=%{public}@, endpoint=[%p], routingContextUUID=%{public}@"
+ "-FigRoutingManager_iOSEndpointHelpers- %s: Clearing %lu pending adds for context %{public}@ due to aggregate activation failure"
+ "-FigRoutingManager_iOSEndpointHelpers- %s: Discarding pending add for endpoint name='%{public}@', id='%{public}@', ptr=[%p] - aggregate activation failed"
+ "-FigRoutingManager_iOSEndpointHelpers- %s: Executing %lu pending adds for context %{public}@"
+ "-FigRoutingManager_iOSEndpointHelpers- %s: Executing pending add for endpoint name='%{public}@', id='%{public}@', ptr=[%p]"
+ "-FigRoutingManager_iOSEndpointHelpers- %s: Queued pending add for endpoint name='%{public}@', id='%{public}@', ptr=[%p] on context %{public}@, %lu pending"
+ "FigRoutingManager_ClearPendingAddsForContext"
+ "FigRoutingManager_ExecutePendingAddsForContext"
+ "aggregate"
+ "callback"
+ "clientOptions"
+ "endpoint"
+ "internalOptions"
+ "routingManager_queuePendingAddForContext"
- "-FigRoutingManager- %s: Adding a DISSOCIATED endpoint to the aggregate — activation is expected to fail with kFigEndpointError_Dissociated: routeUID=%{public}@, name=%{public}@, endpoint=[%p], routingContextUUID=%{public}@"
- "-FigRoutingManager- %s: Adding endpoint to the aggregate: routeUID=%{public}@, name=%{public}@, endpoint=[%p], isDissociated=NO, routingContextUUID=%{public}@"
```
