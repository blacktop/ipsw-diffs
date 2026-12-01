## BacklightServices

> `/System/Library/PrivateFrameworks/BacklightServices.framework/BacklightServices`

```diff

-6.2.3.0.0
-  __TEXT.__text: 0x29364
+6.2.5.0.0
+  __TEXT.__text: 0x2956c
   __TEXT.__objc_methlist: 0x39cc
-  __TEXT.__const: 0x140
+  __TEXT.__const: 0x148
   __TEXT.__cstring: 0x1b91
-  __TEXT.__oslogstring: 0x295e
+  __TEXT.__oslogstring: 0x2a08
   __TEXT.__ustring: 0xfe
   __TEXT.__gcc_except_tab: 0xcb4
-  __TEXT.__unwind_info: 0x1510
+  __TEXT.__unwind_info: 0x1520
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 1368
+  Functions: 1371
   Symbols:   2789
-  CStrings:  533
+  CStrings:  534
 
CStrings:
+ "%p destroying alwaysOnSession:%p model.count:%lu for updatedEnvironment:%@ withDelta:%@"
+ "%p performDesiredFidelityRequest:%{public}@ alwaysOnSession:%p model.count:%lu environment:<%p %{public}@>, createdSession=%{BOOL}u"
+ "%p performFrameSpecifiersRequest:%{public}@ alwaysOnSession:%p model.count:%lu environment:<%p %{public}@>"
+ "frameSpecifiersResponse %s%smodel.count:%lu dateSpecifiers.count:%lu for %{public}@"
+ "frameSpecifiersResponse %s%smodel.count:%lu dateSpecifiers.count:%lu for %{public}@ dateSpecifiers:%{public}@ specifiers:%{public}@"
- "%p destroying alwaysOnSession:%{public}@ for updatedEnvironment:%@ withDelta:%@"
- "%p performDesiredFidelityRequest:%{public}@ alwaysOnSession:%{public}@ environment:<%p %{public}@>, createdSession=%{BOOL}u"
- "%p performFrameSpecifiersRequest:%{public}@ alwaysOnSession:%{public}@ environment:<%p %{public}@>"
- "frameSpecifiersResponse %s%smodel.count:%lu %{public}@ for %{public}@"
```
