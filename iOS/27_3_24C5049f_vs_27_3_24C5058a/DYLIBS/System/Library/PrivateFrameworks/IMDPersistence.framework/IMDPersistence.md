## IMDPersistence

> `/System/Library/PrivateFrameworks/IMDPersistence.framework/IMDPersistence`

```diff

-1491.300.74.0.0
-  __TEXT.__text: 0x2f996c
-  __TEXT.__objc_methlist: 0xaa7c
-  __TEXT.__const: 0xc4c0
-  __TEXT.__cstring: 0x5ef64
-  __TEXT.__oslogstring: 0x3c4a4
+1491.300.74.2.4
+  __TEXT.__text: 0x2faed4
+  __TEXT.__objc_methlist: 0xaa94
+  __TEXT.__const: 0xc510
+  __TEXT.__cstring: 0x5f4b4
+  __TEXT.__oslogstring: 0x3c514
   __TEXT.__gcc_except_tab: 0xc690
   __TEXT.__ustring: 0x434
   __TEXT.__dlopen_cstrs: 0x30a
-  __TEXT.__swift5_typeref: 0x5314
-  __TEXT.__swift5_capture: 0x2084
-  __TEXT.__constg_swiftt: 0x5a54
+  __TEXT.__swift5_typeref: 0x531a
+  __TEXT.__swift5_capture: 0x2094
+  __TEXT.__constg_swiftt: 0x5a70
   __TEXT.__swift5_builtin: 0x348
-  __TEXT.__swift5_reflstr: 0x3919
-  __TEXT.__swift5_fieldmd: 0x3738
+  __TEXT.__swift5_reflstr: 0x3929
+  __TEXT.__swift5_fieldmd: 0x376c
   __TEXT.__swift5_assocty: 0x770
-  __TEXT.__swift5_proto: 0x4c0
-  __TEXT.__swift5_types: 0x398
+  __TEXT.__swift5_proto: 0x4c4
+  __TEXT.__swift5_types: 0x39c
   __TEXT.__swift5_protos: 0x4c
   __TEXT.__swift_as_entry: 0x17c
   __TEXT.__swift_as_ret: 0x190
   __TEXT.__swift_as_cont: 0x35c
   __TEXT.__swift5_mpenum: 0x44
   __TEXT.__swift5_types2: 0x4
-  __TEXT.__unwind_info: 0xd858
-  __TEXT.__eh_frame: 0x9dec
+  __TEXT.__unwind_info: 0xd888
+  __TEXT.__eh_frame: 0x9e5c
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_catlist: 0x40
   __DATA_CONST.__objc_protolist: 0x358
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x6cd0
+  __DATA_CONST.__objc_selrefs: 0x6ce0
   __DATA_CONST.__objc_protorefs: 0x148
   __DATA_CONST.__objc_superrefs: 0x240
   __DATA_CONST.__objc_arraydata: 0x2c0
   __DATA_CONST.__got: 0x1c70
-  __AUTH_CONST.__const: 0xe610
+  __AUTH_CONST.__const: 0xe6e8
   __AUTH_CONST.__cfstring: 0x131e0
   __AUTH_CONST.__objc_const: 0x14a70
   __AUTH_CONST.__objc_intobj: 0x168

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 13961
+  Functions: 13974
   Symbols:   2879
-  CStrings:  7578
+  CStrings:  7589
 
CStrings:
+ "CREATE TEMP TABLE affected_group_chats (chat_id INTEGER PRIMARY KEY)"
+ "DROP TABLE IF EXISTS temp.affected_group_chats"
+ "Failed to refresh cached room names for chat %s: %@"
+ "GroupChatRoomName"
+ "INSERT INTO temp.affected_group_chats (chat_id) SELECT c.ROWID FROM chat c WHERE c.style = 43 AND LENGTH(c.chat_identifier) > 0 AND c.room_name IS NOT c.chat_identifier"
+ "Remapping room_name for %ld group chats"
+ "SELECT COUNT(*) FROM temp.affected_group_chats"
+ "UPDATE chat SET room_name = chat_identifier WHERE ROWID IN (SELECT chat_id FROM temp.affected_group_chats)"
+ "UPDATE message\nSET cache_roomnames = (\n    SELECT group_concat(CASE WHEN c.guid IN ( ? ,  ? ) THEN  ?  ELSE c.room_name END)\n    FROM chat c\n    INNER JOIN chat_message_join j ON c.ROWID = j.chat_id\n    WHERE j.message_id = message.ROWID\n)\nWHERE message.ROWID IN (\n    SELECT j.message_id FROM chat_message_join j\n    INNER JOIN chat c ON c.ROWID = j.chat_id\n    WHERE c.guid IN ( ? ,  ? )\n)"
+ "UPDATE message SET cache_roomnames = r.names\nFROM (\n    SELECT j.message_id AS message_id, group_concat(c.room_name) AS names\n    FROM chat_message_join j\n    INNER JOIN chat c ON c.ROWID = j.chat_id\n    WHERE j.message_id IN (SELECT message_id FROM chat_message_join WHERE chat_id IN (SELECT chat_id FROM temp.affected_group_chats))\n    GROUP BY j.message_id\n) r\nWHERE message.ROWID = r.message_id AND message.cache_roomnames IS NOT r.names"
+ "newRoomName"
```
