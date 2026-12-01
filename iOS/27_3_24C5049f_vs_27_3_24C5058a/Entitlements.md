## 🔑 Entitlements

### filesystem

### SpringBoard

> `/System/Library/CoreServices/SpringBoard.app/SpringBoard`

```diff

 	<true/>
 	<key>com.apple.private.mediaexperience.controlcentervolumeclient.allow</key>
 	<true/>
+	<key>com.apple.private.mediaexperience.queryrecordingclients.allow</key>
+	<true/>
 	<key>com.apple.private.mediaexperience.setsilentmode.allow</key>
 	<true/>
 	<key>com.apple.private.mediaexperience.useindependentinputaudioresourcesession</key>

```
### SpringBoardAppReplacement

> `/System/Library/ExtensionKit/Extensions/SpringBoardAppReplacement.appex/SpringBoardAppReplacement`

```diff

 <dict>
 	<key>com.apple.springboard.addApplicationIcon</key>
 	<true/>
+	<key>com.apple.springboard.modifyHomeScreenLayout</key>
+	<true/>
 </dict>
 </plist>
 

```

### 🆕 SyncAgentMultitouchSessionFilter

> `/System/Library/HIDPlugins/SessionFilters/SyncAgentMultitouchSessionFilter.plugin/SyncAgentMultitouchSessionFilter`

- No entitlements *(yet)*
### intelligencecontextd

> `/System/Library/PrivateFrameworks/IntelligenceFlowContextRuntime.framework/intelligencecontextd`

```diff

 		<string>private-controller-api</string>
 		<string>private-provider-api</string>
 	</array>
+	<key>com.apple.developer.homekit</key>
+	<true/>
 	<key>com.apple.frontboard.launchapplications</key>
 	<true/>
 	<key>com.apple.frontboardservices.display-layout-monitor</key>

 	<true/>
 	<key>com.apple.private.dmd.policy</key>
 	<true/>
+	<key>com.apple.private.homekit</key>
+	<true/>
 	<key>com.apple.private.intelligenceplatform.use-cases</key>
 	<dict>
 		<key>ContextRetrieval</key>

 		<string>com.apple.linkd.mediator</string>
 		<string>com.apple.coreservices.quarantine-resolver</string>
 		<string>com.apple.generativeexperiences.agentMediaStore</string>
+		<string>com.apple.homed.xpc</string>
 		<string>com.apple.siri.device_resolution</string>
 	</array>
 	<key>com.apple.security.exception.shared-preference.read-only</key>

 		<string>com.apple.assistant.public</string>
 		<string>com.apple.TelephonyUtilities</string>
 		<string>com.apple.UnifiedAssetFramework</string>
+		<string>com.apple.homed</string>
 	</array>
 	<key>com.apple.security.iokit-user-client-class</key>
 	<array>

```
### intentrecommendd

> `/System/Library/PrivateFrameworks/IntentRecommendRuntime.framework/intentrecommendd`

```diff

 	<true/>
 	<key>com.apple.application-identifier</key>
 	<string>com.apple.aeroml.intentrecommend.intentrecommendd</string>
+	<key>com.apple.appprotectiond.read.access</key>
+	<true/>
 	<key>com.apple.corespotlight.privateindex.unsandboxed</key>
 	<true/>
 	<key>com.apple.developer.healthkit</key>

 		<string>com.apple.linkd.registry</string>
 		<string>com.apple.linkd.transcript</string>
 		<string>com.apple.linkd.application-service</string>
+		<string>com.apple.appprotectiond.read</string>
 	</array>
 	<key>com.apple.security.exception.shared-preference.read-write</key>
 	<array>

```
### ind

> `/System/Library/PrivateFrameworks/iCloudNotification.framework/ind`

```diff

 	<key>com.apple.security.exception.shared-preference.read-only</key>
 	<array>
 		<string>com.apple.CloudSubscriptionFeatures</string>
+		<string>com.apple.assistant.public</string>
+		<string>com.apple.assistant.backedup</string>
 	</array>
 	<key>com.apple.security.ts.springboard-services</key>
 	<true/>

```


