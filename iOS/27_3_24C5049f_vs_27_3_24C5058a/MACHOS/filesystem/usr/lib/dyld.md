## dyld

> `/usr/lib/dyld`

### Sections with Same Size but Changed Content

- `__TEXT.__cstring`

```diff
CStrings:
+ "@(#)VERSION:Darwin Ignition Sequence Version 1.0.0: Tue Nov 17 18:30:29 PST 2026; root:libignition-64~30701/libignition_core/RELEASE_ARM64E"
+ "Darwin Ignition Sequence Version 1.0.0: Tue Nov 17 18:30:29 PST 2026; root:libignition-64~30701/libignition_core/RELEASE_ARM64E"
- "@(#)VERSION:Darwin Ignition Sequence Version 1.0.0: Tue Nov 10 21:40:54 PST 2026; root:libignition-64~30628/libignition_core/RELEASE_ARM64E"
- "Darwin Ignition Sequence Version 1.0.0: Tue Nov 10 21:40:54 PST 2026; root:libignition-64~30628/libignition_core/RELEASE_ARM64E"
```
