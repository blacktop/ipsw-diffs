## DisplayArchiveService

> `/System/Library/PrivateFrameworks/BackBoardServices.framework/XPCServices/DisplayArchiveService.xpc/DisplayArchiveService`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__data`

```diff

-877.3.9.0.0
+877.3.10.0.0
   __TEXT.__text: 0xa45c
   __TEXT.__auth_stubs: 0x460
   __TEXT.__objc_stubs: 0x10e0
   __TEXT.__objc_methlist: 0x404
   __TEXT.__const: 0x68
   __TEXT.__gcc_except_tab: 0x344
-  __TEXT.__cstring: 0x125c
+  __TEXT.__cstring: 0x128b
   __TEXT.__objc_classname: 0xd6
   __TEXT.__objc_methname: 0xcee
   __TEXT.__objc_methtype: 0x2a8
CStrings:
+ "^\\s*(?<contextID>[0-9a-f]+):(?: level (?<level>[^;]+);)?(?: display (?<displayID>[0-9]+);)? pid (?<pid>[0-9]+) \\[(?<process>[^\\]]*)\\](?<contextProperties>(?: (?:\\([^\\)]*\\)|\"[^\"]*\"))*)$"
- "^\\s*(?<contextID>[0-9a-f]+):(?: level (?<level>[^;]+);)? pid (?<pid>[0-9]+) \\[(?<process>[^\\]]*)\\](?<contextProperties>(?: \\([^\\)]+\\))*)$"
```
