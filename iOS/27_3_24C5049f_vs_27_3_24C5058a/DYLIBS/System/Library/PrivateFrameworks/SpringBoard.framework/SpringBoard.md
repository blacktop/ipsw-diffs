## SpringBoard

> `/System/Library/PrivateFrameworks/SpringBoard.framework/SpringBoard`

```diff

-4637.2.17.3.0
-  __TEXT.__text: 0xc671dc
+4637.2.17.107.0
+  __TEXT.__text: 0xc67c2c
   __TEXT.__init_offsets: 0x4
-  __TEXT.__objc_methlist: 0xd4f04
-  __TEXT.__const: 0x11ef0
-  __TEXT.__oslogstring: 0x7b37a
-  __TEXT.__cstring: 0x93c21
-  __TEXT.__gcc_except_tab: 0x1b4fc
+  __TEXT.__objc_methlist: 0xd4f54
+  __TEXT.__const: 0x11f00
+  __TEXT.__oslogstring: 0x7b55d
+  __TEXT.__cstring: 0x93c56
+  __TEXT.__gcc_except_tab: 0x1b4a8
   __TEXT.__ustring: 0x102c
   __TEXT.__dlopen_cstrs: 0x373
-  __TEXT.__unwind_info: 0x41180
+  __TEXT.__unwind_info: 0x41190
   __TEXT.__eh_frame: 0x48
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0

   __DATA_CONST.__objc_nlcatlist: 0x8
   __DATA_CONST.__objc_protolist: 0x2ce8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x57b78
+  __DATA_CONST.__objc_selrefs: 0x57ba8
   __DATA_CONST.__objc_protorefs: 0xe0
   __DATA_CONST.__objc_superrefs: 0x4738
   __DATA_CONST.__objc_arraydata: 0x1dc0
   __DATA_CONST.__got: 0xb500
-  __AUTH_CONST.__const: 0x11d88
+  __AUTH_CONST.__const: 0x11dc8
   __AUTH_CONST.__cfstring: 0x831e0
-  __AUTH_CONST.__objc_const: 0x2c6ab0
+  __AUTH_CONST.__objc_const: 0x2c6a70
   __AUTH_CONST.__weak_auth_got: 0x10
   __AUTH_CONST.__objc_arrayobj: 0x1bf0
   __AUTH_CONST.__objc_doubleobj: 0xba0
-  __AUTH_CONST.__objc_intobj: 0x32b8
+  __AUTH_CONST.__objc_intobj: 0x32a0
   __AUTH_CONST.__objc_dictobj: 0x2f8
   __AUTH_CONST.__auth_got: 0x2ed8
   __AUTH.__objc_data: 0x12570
-  __DATA.__objc_ivar: 0x12080
+  __DATA.__objc_ivar: 0x12088
   __DATA.__data: 0x22820
   __DATA.__common: 0xa40
   __DATA_DIRTY.__objc_data: 0x27830

   - /usr/lib/libsp.dylib
   - /usr/lib/libsqlite3.dylib
   - /usr/lib/libutil.dylib
-  Functions: 82886
-  Symbols:   133127
-  CStrings:  26540
+  Functions: 82895
+  Symbols:   133137
+  CStrings:  26546
 
Symbols:
+ +[SBAssistantIslandStageController coverSheetTopEdgeZoneContainsX:containerWidth:windowScene:]
+ -[SBAssistantIslandStageController _deactivateReachabilityIfStageIsActiveWithoutGesture]
+ -[SBCoverSheetPrimarySlidingViewController grabberTongue:shouldReceiveTouch:]
+ -[SBDashBoardCameraPageViewController _noteHostedSceneFrameInKeyboardReferenceSpaceMayHaveChanged]
+ -[SBInCallPresentationManager isAwaitingSceneContentToPresentCall]
+ -[SBInCallPresentationSession isAwaitingSceneContentToPresentCall]
+ -[SBInputUISceneController _noteHostedInSpringBoardDidChange:]
+ -[SBReachabilityController _topEdgeRegionSizeForOffset:bounds:edgeDepth:]
+ -[SBReachabilityController reachabilityTopEdgeRegionSizeForEdgeDepth:]
+ -[SBReachabilitySettings horizontalGestureLeftEdgeCaseAdjustment]
+ -[SBReachabilitySettings horizontalGestureRightEdgeCaseAdjustment]
+ -[SBReachabilitySettings horizontalTopEdgeGrabDepth]
+ -[SBReachabilitySettings setHorizontalGestureLeftEdgeCaseAdjustment:]
+ -[SBReachabilitySettings setHorizontalGestureRightEdgeCaseAdjustment:]
+ -[SBReachabilitySettings setHorizontalTopEdgeGrabDepth:]
+ -[SBRecordingIndicatorSystemApertureElement highLevelContainerParentOffsetDidChange:]
+ -[SBVolumeControl _lockScreenWindowScene]
+ -[SBWindowSceneAuxiliaryContentController _wasPutToSleepByFoldClose]
+ -[SBWindowSceneManager lockScreenWindowSceneForWindowScene:]
+ GCC_except_table183
+ GCC_except_table201
+ GCC_except_table252
+ GCC_except_table444
+ _OBJC_IVAR_$_SBHomeScreenController._currentSearchTopEdgeBlockingGestureEdgeRegionSize
+ _OBJC_IVAR_$_SBHomeScreenController._spotlightInteractiveGestureCommitted
+ _OBJC_IVAR_$_SBInCallPresentationSession._isAwaitingSceneContentForSwitcherPresentation
+ _OBJC_IVAR_$_SBReachabilityController._inverseReachabilityTransform
+ _OBJC_IVAR_$_SBReachabilityController._reachabilityTransform
+ _OBJC_IVAR_$_SBReachabilitySettings._horizontalGestureLeftEdgeCaseAdjustment
+ _OBJC_IVAR_$_SBReachabilitySettings._horizontalGestureRightEdgeCaseAdjustment
+ _OBJC_IVAR_$_SBReachabilitySettings._horizontalTopEdgeGrabDepth
+ _OBJC_IVAR_$_SBRecordingIndicatorViewController._shakeableParentView
+ _OBJC_IVAR_$_SBSystemApertureViewController._indicatorContainerWillMatchMove
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_OPT_SBSystemApertureHighLevelContainerRenderingObserving
+ __SBReachabilityGestureCaseAdjustmentForEdge
+ __SBReachabilityGestureCaseAdjustmentForEdge.leftEdgeAdjustment
+ __SBReachabilityGestureCaseAdjustmentForEdge.onceToken
+ __SBReachabilityGestureCaseAdjustmentForEdge.rightEdgeAdjustment
+ ___59-[SBSystemApertureViewController setContainerParentCenter:]_block_invoke
+ ___88-[SBAssistantIslandStageController _deactivateReachabilityIfStageIsActiveWithoutGesture]_block_invoke
+ ____SBReachabilityGestureCaseAdjustmentForEdge_block_invoke
+ ___block_descriptor_136_e8_32s40s48s56s_e5_v8?0ls32l8s40l8s48l8s56l8
- -[SBLockOnFoldCoordinator _hideStatusBarOnWindowScene:]
- -[SBLockOnFoldCoordinator _noteLockStartedForStatusBarHide]
- -[SBLockOnFoldCoordinator _releaseStatusBarHide]
- -[SBLockOnFoldCoordinator statusBarAssertionManager:addStatusBarSettingsAssertion:]
- -[SBSAShakeBehaviorProvider _isNonCenterPillSensorVariantInContext:]
- -[SBSAShakeBehaviorProvider _userHorizontalVectorFromContext:]
- -[SBSystemApertureSettings nonCenterPillShakeDisplacement]
- -[SBSystemApertureSettings nonCenterPillShakeSensorExpansion]
- -[SBSystemApertureSettings nonCenterPillShakeSensorOffset]
- -[SBSystemApertureSettings setNonCenterPillShakeDisplacement:]
- -[SBSystemApertureSettings setNonCenterPillShakeSensorExpansion:]
- -[SBSystemApertureSettings setNonCenterPillShakeSensorOffset:]
- GCC_except_table169
- GCC_except_table225
- GCC_except_table231
- GCC_except_table283
- GCC_except_table289
- GCC_except_table293
- GCC_except_table392
- GCC_except_table413
- _OBJC_IVAR_$_SBLockOnFoldCoordinator._statusBarAssertionManager
- _OBJC_IVAR_$_SBLockOnFoldCoordinator._statusBarHideAssertion
- _OBJC_IVAR_$_SBLockOnFoldCoordinator._statusBarHideGeneration
- _OBJC_IVAR_$_SBLockOnFoldCoordinator._statusBarHideLockStarted
- _OBJC_IVAR_$_SBReachabilityController._reachabilityAffineTransform
- _OBJC_IVAR_$_SBSystemApertureSettings._nonCenterPillShakeDisplacement
- _OBJC_IVAR_$_SBSystemApertureSettings._nonCenterPillShakeSensorExpansion
- _OBJC_IVAR_$_SBSystemApertureSettings._nonCenterPillShakeSensorOffset
- ___59-[SBLockOnFoldCoordinator _noteLockStartedForStatusBarHide]_block_invoke
- ___79-[SBReachabilityController _updateReachabilityWindowForOffset:mode:completion:]_block_invoke_6
- ___83-[SBLockOnFoldCoordinator statusBarAssertionManager:addStatusBarSettingsAssertion:]_block_invoke
- ___block_descriptor_248_e8_32s40s48s56s64s_e5_v8?0ls32l8s40l8s48l8s56l8s64l8
CStrings:
+ "Acquired keyboard home affordance assertion (keyboard hosting scene: %{public}@, keyboard showing: %{BOOL}u)"
+ "Display region %{public}@ blanked for %{public}@; activating %{public}@"
+ "Display region %{public}@ blanked for %{public}@; no app to activate"
+ "Display region %{public}@ blanked for %{public}@; not activating an app: a call presentation is waiting for its scene content"
+ "Invalidated keyboard home affordance assertion (keyboard hosting scene: %{public}@, keyboard showing: %{BOOL}u)"
+ "Left Edge Inset for Touch-Blocking Case"
+ "Right Edge Inset for Touch-Blocking Case"
+ "Top Edge Grab Depth"
+ "[Auxiliary Content] leaving the backlight alone on %{public}@ for %{public}@, it was put to sleep by the fold closing"
+ "horizontalGestureLeftEdgeCaseAdjustment"
+ "horizontalGestureRightEdgeCaseAdjustment"
+ "horizontalTopEdgeGrabDepth"
+ "\xd2\xf0\xf0\xf0\xf0\xf0!"
+ "\xf0\xf0!"
- "Shake Displacement"
- "Shake Sensor Expand"
- "Shake Sensor Offset"
- "[SBLockOnFoldCoordinator %p]: cover sheet did not hide the status bar within %.0f s of the lock starting; showing it again"
- "nonCenterPillShakeDisplacement"
- "nonCenterPillShakeSensorExpansion"
- "nonCenterPillShakeSensorOffset"
- "\xf0R"
```
