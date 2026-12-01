## AuthenticationServicesAgent

> `/usr/libexec/AuthenticationServicesAgent`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__swift5_builtin`
- `__TEXT.__swift5_assocty`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift5_types`
- `__TEXT.__swift5_capture`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__got`
- `__DATA.__objc_selrefs`

```diff

-7626.1.17.0.0
-  __TEXT.__text: 0x393e4
-  __TEXT.__auth_stubs: 0x1d90
+7626.1.17.10.5
+  __TEXT.__text: 0x3cfa8
+  __TEXT.__auth_stubs: 0x1dd0
   __TEXT.__objc_stubs: 0x25e0
   __TEXT.__objc_methlist: 0xa98
-  __TEXT.__cstring: 0xbfe
-  __TEXT.__const: 0xe50
-  __TEXT.__objc_methname: 0x3c99
-  __TEXT.__oslogstring: 0xf48
+  __TEXT.__cstring: 0xc4e
+  __TEXT.__const: 0xeb8
+  __TEXT.__objc_methname: 0x3cd9
+  __TEXT.__oslogstring: 0x11a8
   __TEXT.__objc_classname: 0x23c
   __TEXT.__objc_methtype: 0x1351
   __TEXT.__gcc_except_tab: 0x14c
-  __TEXT.__swift5_typeref: 0xa74
-  __TEXT.__constg_swiftt: 0x2e4
+  __TEXT.__swift5_typeref: 0xa8b
+  __TEXT.__constg_swiftt: 0x2fc
   __TEXT.__swift5_builtin: 0x3c
-  __TEXT.__swift5_reflstr: 0x329
+  __TEXT.__swift5_reflstr: 0x349
   __TEXT.__swift5_assocty: 0x60
-  __TEXT.__swift5_fieldmd: 0x200
+  __TEXT.__swift5_fieldmd: 0x20c
   __TEXT.__swift5_proto: 0x58
   __TEXT.__swift5_types: 0x30
   __TEXT.__swift5_capture: 0x2ac
-  __TEXT.__swift_as_entry: 0xbc
-  __TEXT.__swift_as_ret: 0xb8
-  __TEXT.__swift_as_cont: 0x1c0
-  __TEXT.__unwind_info: 0xea8
-  __TEXT.__eh_frame: 0x2248
+  __TEXT.__swift_as_entry: 0xdc
+  __TEXT.__swift_as_ret: 0xc8
+  __TEXT.__swift_as_cont: 0x1d0
+  __TEXT.__unwind_info: 0xf20
+  __TEXT.__eh_frame: 0x2470
   __DATA_CONST.__const: 0x1240
   __DATA_CONST.__cfstring: 0x200
   __DATA_CONST.__objc_classlist: 0x38

   __DATA_CONST.__objc_intobj: 0x18
   __DATA_CONST.__objc_arraydata: 0x8
   __DATA_CONST.__objc_arrayobj: 0x18
-  __DATA_CONST.__auth_got: 0xed8
+  __DATA_CONST.__auth_got: 0xef8
   __DATA_CONST.__got: 0x5d0
-  __DATA_CONST.__auth_ptr: 0x348
-  __DATA.__objc_const: 0xf18
+  __DATA_CONST.__auth_ptr: 0x368
+  __DATA.__objc_const: 0xf38
   __DATA.__objc_selrefs: 0xbd0
   __DATA.__objc_ivar: 0x74
-  __DATA.__objc_data: 0x390
-  __DATA.__data: 0xb70
+  __DATA.__objc_data: 0x3b0
+  __DATA.__data: 0xb60
   __DATA.__common: 0x18
   - /System/Library/Frameworks/Accounts.framework/Accounts
   - /System/Library/Frameworks/AuthenticationServices.framework/AuthenticationServices

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 817
-  Symbols:   789
-  CStrings:  724
+  Functions: 835
+  Symbols:   797
+  CStrings:  735
 
Symbols:
+ _$s10Foundation4UUIDV2eeoiySbAC_ACtFZ
+ _$s22AuthenticationServices42ASPasskeyAssertionCredentialExtensionInputV14coreExtensionsAC0aB4Core012ASCPublicKeyedF6InputsC_tcfC
+ _$s22AuthenticationServices42ASPasskeyAssertionCredentialExtensionInputV6toObjCSoABCyF
+ _$s22AuthenticationServices42ASPasskeyAssertionCredentialExtensionInputVMa
+ _$s26AuthenticationServicesCore05ASWebA16ManagerInterfaceP22externalPasskeyRequest24forApplicationIdentifier012relyingPartyL012credentialIDSo011ASCExternalhI0_pSgSS_S2StYaFTq
+ _$s26AuthenticationServicesCore05ASWebA16ManagerInterfaceP32isPasskeyAssertionRequestRunning24forApplicationIdentifierSbSS_tYaFTq
+ _$s26AuthenticationServicesCore05ASWebA16ManagerInterfaceP33passkeyAssertionRequestParameters24forApplicationIdentifierSo010ASCPasskeyhiJ0_pSgSS_tYaFTq
+ _$s26AuthenticationServicesCore05ASWebA16ManagerInterfaceP36completeAssertionWithExternalPasskey24forApplicationIdentifier10credentialySS_So030ASCPlatformPublicKeyCredentialH0CntYaFTq
CStrings:
+ "%{public}s Credential doesn't match an external login choice for operation %{public}s"
+ "%{public}s Credential's relying party doesn't match operation %{public}s"
+ "%{public}s No assertion response continuation for %{public}s"
+ "%{public}s, no loginChoices for operation %{public}s"
+ "Assertion options not found"
+ "Login choice corresponding to selected credential for %{private,mask.hash}s not found, should not happen"
+ "No enabled credential provider extensions support passkeys"
+ "Operation not found"
+ "Received nil operation for application identifier"
+ "completeAssertionWithExternalPasskey(forApplicationIdentifier:credential:)"
+ "operationUUIDsOldestFirst"
```
