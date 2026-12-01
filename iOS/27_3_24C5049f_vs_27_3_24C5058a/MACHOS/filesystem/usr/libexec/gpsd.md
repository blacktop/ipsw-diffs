## gpsd

> `/usr/libexec/gpsd`

### Sections with Same Size but Changed Content

- `__TEXT.__init_offsets`
- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__swift5_entry`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_typeref`
- `__TEXT.__oslogstring`
- `__TEXT.__unwind_info`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

 369.0.1.0.0
-  __TEXT.__text: 0x17318c
+  __TEXT.__text: 0x1731b8
   __TEXT.__auth_stubs: 0x20b0
   __TEXT.__objc_stubs: 0x860
   __TEXT.__init_offsets: 0x30

   __DATA_CONST.__objc_intobj: 0x108
   __DATA_CONST.__objc_doubleobj: 0x20
   __DATA_CONST.__auth_got: 0x1070
-  __DATA_CONST.__got: 0x348
+  __DATA_CONST.__got: 0x350
   __DATA_CONST.__auth_ptr: 0xe0
   __DATA.__objc_const: 0xd28
   __DATA.__objc_selrefs: 0x2d0

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   Functions: 10172
-  Symbols:   15599
+  Symbols:   15600
   CStrings:  2570
 
Symbols:
+ /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Binaries/CoreGPS/install/Symbols/BuiltProducts/libGPSDaemon.a(GpsdClientManager-53f0bdfb13cb2b28736099dda0df695d.o)
+ _$s9Tightbeam0A15DecoderProtocolPAARi_zrlE16decodeArrayCount2ofs6UInt64Vqd__m_tlF
+ _$ss5UInt8VN
- /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Binaries/CoreGPS/install/Symbols/BuiltProducts/libGPSDaemon.a(GpsdClientManager-c8300d79cb68cac9209b12a357e5dd0d.o)
- _$s9Tightbeam0A7DecoderV6decode2ass6UInt64VAGm_tF
Functions:
~ _$s6GPSRPC10downstreamC6ServerC8endpoint7handlerAE9Tightbeam0F8EndpointO_xtcAA0B7HandlerRzlufcAH0F7MessageVSgAH0F7DecoderVnSo10tb_error_taYKcfU_Tm : 1352 -> 1372
~ _$s6GPSRPC8upstreamC6ServerC8endpoint7handlerAE9Tightbeam0F8EndpointO_xtcAA0B7HandlerRzlufcAH0F7MessageVSgAH0F7DecoderVnSo10tb_error_taYKcfU_Tm : 824 -> 848
CStrings:
+ "#version,CoreGPS-369.0.1,machContSec,%{public}.3f,BuildTime,{Nov 17 2026,21:41:47}"
- "#version,CoreGPS-369.0.1,machContSec,%{public}.3f,BuildTime,{Nov 10 2026,21:55:54}"
```
