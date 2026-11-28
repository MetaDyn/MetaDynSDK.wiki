## SDK Components (`com.metadyn.sdk`)

All core components live under `MetaDyn/` (`Runtime/`, `Editor/`, and importable `Samples~/`). Drop runtime components onto scene objects or prefabs in Unity 6 to configure multiplayer spaces, interactions, avatars, spatial audio, and embodied AI.

### World & Interaction Components

| Name | Relative Location | Description |
| :--- | :--- | :--- |
| **`EntrancePoint`** | `MetaDyn/Runtime/Core/Components/EntrancePoint.cs` | Defines player spawn position, orientation, and priority when entering a space. |
| **`Interactable`** | `MetaDyn/Runtime/Core/Components/Interactable.cs` | Base component for hover/click world interactions and UnityEvent triggers. |
| **`Trigger`** | `MetaDyn/Runtime/Core/Components/Trigger.cs` | Proximity volume that fires custom scene events on avatar enter/exit. |
| **`SeatHotspot`** | `MetaDyn/Runtime/Core/Components/SeatHotspot.cs` | Interactive seating anchor with sitting-pose animation and occupancy handling. |
| **`MetaDynDoor`** | `MetaDyn/Runtime/Core/Components/MetaDynDoor.cs` | Interactive networked door with open/close state control. |
| **`MetaDynLightSwitch`** | `MetaDyn/Runtime/Core/Components/MetaDynLightSwitch.cs` | Interactive networked switch for toggling scene lighting groups. |
| **`ProjectionSurface`** | `MetaDyn/Runtime/Core/Components/ProjectionSurface.cs` | In-world media and screen projection surface with WebGL browser bridge support. |
| **`MetaDynEmptyFrame`** | `MetaDyn/Runtime/Core/Components/MetaDynEmptyFrame.cs` | Persistent picture frame supporting authenticated in-world image upload, replace, clear, and multi-client sync (`v1.5.0`). |
| **`Emote`** | `MetaDyn/Runtime/Core/Components/Emote.cs` | Triggers full-body avatar emotes synced across connected clients. |
| **`MetaDynPlatformDetector`** | `MetaDyn/Runtime/Core/Components/MetaDynPlatformDetector.cs` | Detects runtime platform (WebGL, desktop, mobile) for conditional behavior. |
| **`MetaDynConsoleLogger`** | `MetaDyn/Runtime/Core/Components/MetaDynConsoleLogger.cs` | Structured runtime logging helper for browser and Editor diagnostics. |

### Multiplayer, Networking & Voice

| Name | Relative Location | Description |
| :--- | :--- | :--- |
| **`MetaDynUGSSessionService`** | `MetaDyn/Runtime/Networking/MetaDynUGSSessionService.cs` | Canonical UGS Multiplayer Sessions & NGO Distributed Authority lifecycle service (join, create, reconnect, disconnect). |
| **`MetaDynUGSPlayerController`** | `MetaDyn/Runtime/Networking/MetaDynUGSPlayerController.cs` | Networked player controller handling movement, spawning, avatar binding, and Distributed Authority RPCs. |
| **`OwnerNetworkAnimator`** | `MetaDyn/Runtime/Networking/OwnerNetworkAnimator.cs` | Owner-authoritative animation sync compatible with Distributed Authority and runtime GLB avatars. |
| **`MetaDynNetworkEventRelay`** | `MetaDyn/Runtime/Networking/MetaDynNetworkEventRelay.cs` | Synchronizes custom scene events across connected participants. |
| **`MetaDynVivoxService`** | `MetaDyn/Runtime/Networking/MetaDynVivoxService.cs` | Native UGS Vivox positional voice and channel integration. |
| **`MetaDynVivoxSpeakingIndicator`** | `MetaDyn/Runtime/Networking/MetaDynVivoxSpeakingIndicator.cs` | Visual speaking-state indicator bound to active voice participants. |
| **`MetaDynUGSUserListManager`** | `MetaDyn/Runtime/UserList/MetaDynUGSUserListManager.cs` | Tracks active session participants, roster state, and mute controls. |
| **`MetaDynUGSUserData`** | `MetaDyn/Runtime/UserList/MetaDynUGSUserData.cs` | Data model for active user identity and local moderation roles. |
| **`UserListUI`** | `MetaDyn/Runtime/UserList/UserListUI.cs` | Tab-toggleable pooled roster panel displaying connected users. |
| **`UserListEntry`** | `MetaDyn/Runtime/UserList/UserListEntry.cs` | Individual pooled roster row with participant actions. |
| **`WebRTCManager`** | `MetaDyn/Runtime/Managers/WebRTCManager.cs` | Peer-to-peer WebGL spatial voice (HRTF) using NGO Distributed Authority signaling. |
| **`WebRTCAudioReceiver`** | `MetaDyn/Runtime/Managers/WebRTCAudioReceiver.cs` | Spatialized audio receiver and playback component for remote WebRTC peers. |
| **`WebRTCJSMessageForwarder`** | `MetaDyn/Runtime/Managers/WebRTCJSMessageForwarder.cs` | Routes WebGL JavaScript voice callbacks back into Unity runtime handlers. |
| **`ChatUI`** | `MetaDyn/Runtime/Chat/ChatUI.cs` | In-world text chat using Distributed Authority RPCs on WebGL and Vivox channels on native builds. |
| **`ChatMessageEntry`** | `MetaDyn/Runtime/Chat/ChatMessageEntry.cs` | UI row component for individual in-world chat messages. |
| **`MicrophoneRecorder`** | `MetaDyn/Runtime/Audio/MicrophoneRecorder.cs` | Push-to-talk audio capture for WebGL and native voice input. |
| **`MicrophoneVisualizer`** | `MetaDyn/Runtime/Audio/MicrophoneVisualizer.cs` | Real-time microphone level meter for HUD feedback. |
| **`AudioUtils`** | `MetaDyn/Runtime/Audio/AudioUtils.cs` | WAV encoding and audio buffer conversion utilities. |

### Avatars & Persistent Media

| Name | Relative Location | Description |
| :--- | :--- | :--- |
| **`MetaDynUGSAvatarRegistry`** | `MetaDyn/Runtime/Networking/MetaDynUGSAvatarRegistry.cs` | `ScriptableObject` registry mapping avatar indices to networked player prefabs. |
| **`GLBAvatarLoader`** | `MetaDyn/Runtime/Avatar/GLBAvatarLoader.cs` | Runtime `.glb` avatar loader with material/shader binding and `Animator` rebind preservation. |
| **`MetaDynAvatarStorageService`** | `MetaDyn/Runtime/Avatar/MetaDynAvatarStorageService.cs` | Authenticated upload, storage, and cross-session restoration service for user avatars. |
| **`MetaDynPictureFrameStorageService`** | `MetaDyn/Runtime/Core/Components/MetaDynPictureFrameStorageService.cs` | Authenticated image upload, metadata sync, and bounded texture cache for `MetaDynEmptyFrame`. |
| **`AvatarSdkPlayerLipSync`** | `MetaDyn/Runtime/Core/Starter/AvatarSdkPlayerLipSync.cs` | Real-time voice-driven lip-sync adapter for Avatar SDK avatars. |
| **`Wolf3DPlayerLipSync`** | `MetaDyn/Runtime/Core/Starter/Wolf3DPlayerLipSync.cs` | Real-time voice-driven lip-sync adapter for Ready Player Me avatars. |
| **`PictureFrameWebGL` (Sample)** | `MetaDyn/Samples~/PictureFrameWebGL/Plugins/WebGL/MetaDynImagePicker.jslib` | Importable UPM sample providing the browser image-picker bridge for WebGL picture frames. |

### Embodied AI (Aurora)

| Name | Relative Location | Description |
| :--- | :--- | :--- |
| **`MetaDynVoiceController`** | `MetaDyn/Runtime/AI/MetaDynVoiceController.cs` | Core conversational AI and voice interaction orchestrator with user-detection event hooks. |
| **`AIPerceptionManager`** | `MetaDyn/Runtime/AI/AIPerceptionManager.cs` | Scans nearby participants and SDK components to generate spatial context for AI agents. |
| **`AIEye`** | `MetaDyn/Runtime/AI/AIEye.cs` | Visual snapshot capture module providing multimodal scene context to AI agents. |
| **`HeadLookController`** | `MetaDyn/Runtime/AI/HeadLookController.cs` | IK-based gaze and speaker-tracking head orientation. |
| **`AIMovementController`** | `MetaDyn/Runtime/AI/AIMovementController.cs` | NavMesh-driven autonomous agent navigation and positioning. |
| **`AIMemoryManager`** | `MetaDyn/Runtime/AI/AIMemoryManager.cs` | Persistent semantic memory bridge for cross-session conversational continuity. |

### Authentication, Runtime & UI Utilities

| Name | Relative Location | Description |
| :--- | :--- | :--- |
| **`MetaDynRuntimeConfig`** | `MetaDyn/Runtime/Core/MetaDynRuntimeConfig.cs` | Active `ScriptableObject` defining Space ID, Room Name, owner identity, and environment config. |
| **`SupabaseAuthManager`** | `MetaDyn/Runtime/Dashboard/SupabaseAuthManager.cs` | Singleton authentication and session manager for Supabase identity. |
| **`SupabaseConfig`** | `MetaDyn/Runtime/Dashboard/SupabaseConfig.cs` | `ScriptableObject` holding Supabase project connection configuration. |
| **`WebAuthBridge`** | `MetaDyn/Runtime/Dashboard/WebAuthBridge.cs` | Browser-to-Unity token handoff bridge for dashboard SSO. |
| **`LoginUI`** | `MetaDyn/Runtime/Dashboard/LoginUI.cs` | In-world fallback login and guest-entry UI flow. |
| **`UIGameMenu`** | `MetaDyn/Runtime/Core/Starter/UIGameMenu.cs` | Entry launcher, avatar selector, and session join/leave menu. |
| **`PlayerInput`** | `MetaDyn/Runtime/Core/Starter/PlayerInput.cs` | Local player camera zoom, rotation, and input handling. |
| **`InputManager`** | `MetaDyn/Runtime/Managers/InputManager.cs` | Centralized movement/input locking when UI panels or chat have focus. |
| **`SettingsManager`** | `MetaDyn/Runtime/Managers/SettingsManager.cs` | Persistent user audio, graphics, and control preferences. |
| **`UIManager`** | `MetaDyn/Runtime/Managers/UIManager.cs` | Core HUD panel and UI audio feedback manager. |
| **`WeatherManager`** | `MetaDyn/Runtime/Managers/WeatherManager.cs` | Scene weather and lighting environment controller. |
| **`NameTag`** | `MetaDyn/Runtime/Core/NameTag.cs` | World-space player nameplate billboard component. |
| **`SettingsUI`** | `MetaDyn/Runtime/Core/SettingsUI.cs` | In-world settings panel bound to `SettingsManager`. |
| **`StatsDisplay`** | `MetaDyn/Runtime/Core/StatsDisplay.cs` | Runtime FPS and network diagnostics overlay. |
| **`PointerInputUtility`** | `MetaDyn/Runtime/UI/PointerInputUtility.cs` | Unified pointer/UI raycast helper to prevent camera rotation over HUD panels. |
| **`UIPanelToggle`** | `MetaDyn/Runtime/UI/UIPanelToggle.cs` | Reusable toggle controller for HUD drawers and modal panels. |
| **`UmamiAnalytics`** | `MetaDyn/Runtime/Analytics/UmamiAnalytics.cs` | Privacy-friendly space visit and event analytics hook. |

### Inventory & Unity Editor Tooling

| Name | Relative Location | Description |
| :--- | :--- | :--- |
| **`MetaDynItemMetadata`** | `MetaDyn/Runtime/Inventory/MetaDynItemMetadata.cs` | Prefab metadata component (GUID, category, rarity, license) for inventory items. |
| **`MetaDynItemBundler`** | `MetaDyn/Editor/Inventory/MetaDynItemBundler.cs` | Editor window (`Tools → MetaDyn → Product Bundler`) for packaging prefabs and generating `item_manifest.json`. |
| **`MetaDynItemMetadataEditor`** | `MetaDyn/Editor/Inventory/MetaDynItemMetadataEditor.cs` | Custom Inspector for editing and validating `MetaDynItemMetadata`. |
| **`MetaDynSDK`** | `MetaDyn/Editor/Core/MetaDynSDK/MetaDynSDK.cs` | Core SDK version constants and package metadata helper. |
| **`MetaDynSDKManifest.json`** | `MetaDyn/Editor/Core/MetaDynSDK/MetaDynSDKManifest.json` | Package manifest tracking SDK version and required UPM dependencies. |
| **`MetaDynDashboard`** | `MetaDyn/Editor/Core/MetaDynSDK/MetaDynDashboard.cs` | In-Editor SDK status window showing installed version, dependencies, and update checks. |
| **`MetaDynSDKValidator`** | `MetaDyn/Editor/Core/MetaDynSDK/MetaDynSDKValidator.cs` | One-click preflight validator for UGS packages, scene setup, `EntrancePoint`, and `MetaDynRuntimeConfig`. |
| **`MetaDynProjectConfig`** | `MetaDyn/Editor/Core/MetaDynSDK/MetaDynProjectConfig.cs` | Editor window for configuring Space IDs, runtime configs, and deployment targets. |
| **`MetaDynDeploymentManager`** | `MetaDyn/Editor/Core/MetaDynSDK/MetaDynDeploymentManager.cs` | WebGL build publishing workflow for BYO hosting and server profiles. |
| **`MetaDynServerProfile`** | `MetaDyn/Editor/Core/MetaDynSDK/MetaDynServerProfile.cs` | `ScriptableObject` defining target hosting/deployment server profiles. |
| **`MetaDynSDKSyncCheckWindow`** | `MetaDyn/Editor/Core/MetaDynSDK/MetaDynSDKSyncCheckWindow.cs` | Editor utility for checking local SDK versions against published releases. |
| **`MetaDynMenu`** | `MetaDyn/Editor/Core/MetaDynSDK/MetaDynMenu.cs` | Registers `Tools → MetaDyn` Editor menu items. |
| **`MetaDynWelcomePanel`** | `MetaDyn/Editor/Core/MetaDynWelcomePanel.cs` | First-run onboarding panel inside the Unity Editor. |
| **`GLTFastShaderMaterialsCreator`** | `MetaDyn/Editor/GLTFastShaderMaterialsCreator.cs` | Editor utility that generates required glTFast shader materials for WebGL runtime avatar loading. |