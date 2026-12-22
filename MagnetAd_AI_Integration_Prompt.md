# MagnetAd Unity SDK — AI Integration Prompt

Copy everything below the line and give it to your AI coding assistant (Claude Code, Cursor, Copilot Agent, and so on) while your Unity project is open as the workspace.

---

You are a senior Unity developer. Your job is to add the **MagnetAd** ad SDK to this Unity project, with a clean ad layer that other ad networks can plug into later. Do all the work yourself: read the project, get the SDK, set up Gradle, write the code, and check it compiles. At the end, give the developer a short, clear list of the things only they can do.

Use simple, short language when you talk to the developer. Reply in the same language the developer uses with you.

## 0. Ground rules

- The facts in section 2 are the SDK API. Do not invent methods, classes or events that are not there. After you get the SDK, open its C# files in `Assets/MagnetAd/Runtime/` and trust the code if it differs from this prompt.
- Never edit files inside `Assets/MagnetAd/`. That is the SDK. Only add your own files outside it.
- Do not add SDK permissions manually to `AndroidManifest.xml`; they are included with the package. Only change the app manifest when an explicit app requirement calls for it.
- Do not edit `.unity` scene files or `ProjectSettings.asset` by hand. Tell the developer what to change in the Unity Editor instead.
- Do not put real ids in the code. Use clear placeholders. The developer fills them in.
- Match the project's own style: namespaces, folder layout, naming, and whether it uses assembly definitions (`.asmdef`).
- If the project already has an ad manager or another ad SDK, do not create a second parallel system. Fit MagnetAd into the existing one as a new network, and explain what you did.

## 1. Read the project first

Before writing anything, find out and note:

1. Unity version (`ProjectSettings/ProjectVersion.txt`). The SDK supports **2021.3 LTS up to Unity 6**.
2. The root namespace and the scripts folder the project uses.
3. Whether scripts live in assembly definitions. If yes, your new `.asmdef` (or the existing one you use) must reference the SDK assembly. Read the `name` field of `Assets/MagnetAd/Runtime/*.asmdef` to get the exact reference name.
4. Whether an older copy of the SDK already exists (`Assets/MagnetAd/`, or old names like `Assets/MagAds/`).
5. Whether **External Dependency Manager for Unity (EDM4U)** is present (for example a folder `Assets/ExternalDependencyManager/` or `Google.JarResolver` dlls).
6. Which Gradle templates exist in `Assets/Plugins/Android/`: `mainTemplate.gradle`, `settingsTemplate.gradle`, `baseProjectTemplate.gradle`.
7. The Android Target API level, if you can see it.
8. Any existing ad code (search for `Ads`, `AdManager`, `Interstitial`, `Rewarded`, `Banner`, `AdMob`, `AppLovin`, `Tapsell`, `Adivery`).
9. UI that sits at the very top or bottom of the screen (HUD bars, buttons, joysticks). A banner is drawn over the game there.

## 2. SDK facts (MagnetAd for Unity 1.5.3)

- Public release repo: `https://github.com/MagnetAds/magad-unity-package`
- Releases page: `https://github.com/MagnetAds/magad-unity-package/releases`
- Namespace: `MagnetAdSDK`. Main static class: `MagnetAd`. Ad classes: `InterstitialAd` (full screen) and `BannerAd`.
- Platform: **Android builds only**. In the Unity Editor every call does nothing, prints a `[MagnetAd]` warning, `Initialize` returns `false` and requests fail through the normal error events. This is expected.
- Ad formats: **full-screen Interstitial** (image, video or HTML5) and **Banner**. HTML5 uses the existing `InterstitialAd` API without additional Unity dependencies and is for plain interstitial placements; rewarded placements use video. An interstitial placement is made **plain** or **rewarded** in the publisher panel; both use the same `InterstitialAd` class. Banners use a separate `BannerAd` class (`LoadAd` once, then the SDK refreshes it). There is no Native or App Open.
- Create and use ad objects and read their properties on the Unity main thread. **All SDK callbacks run on the Unity main thread.**

```csharp
namespace MagnetAdSDK
{
    public static class MagnetAd
    {
        public const string Version;
        public const long DefaultInitTimeoutMs;
        public static bool IsInitialized();
        public static string GetSDKVersion();
        public static event Action<bool> OnInitializationComplete;

        public static void Initialize(string appId, Action<bool> onComplete = null);
        public static void Initialize(string appId, bool debugMode, Action<bool> onComplete = null);
        public static void Initialize(string appId, bool debugMode, long timeoutMs, Action<bool> onComplete = null);

        public static float VideoVolume { get; set; }
        public static bool VideoMuted { get; set; }

        public static void ClearCache();
        public static void Shutdown();
    }

    public sealed class InterstitialAd : IDisposable
    {
        public const long DefaultRequestTimeoutMs;

        public InterstitialAd(string placementId);
        public string PlacementId { get; }
        public PlacementType PlacementType { get; }
        public AdState State { get; }
        public bool IsLoaded { get; }
        public bool IsLoading { get; }

        public event Action OnAdLoading;
        public event Action OnAdLoaded;
        public event Action<AdError> OnAdFailedToLoad;
        public event Action OnAdShown;
        public event Action OnAdClicked;
        public event Action OnAdDismissed;
        public event Action<AdError> OnAdFailedToShow;
        public event Action OnRewarded;

        public void RequestAd();
        public void RequestAd(long timeoutMs);
        public void Show();
        public void Destroy();
        public void Dispose();
    }

    public sealed class BannerAd : IDisposable
    {
        public BannerAd(string placementId, BannerPosition position = BannerPosition.BOTTOM);
        public string PlacementId { get; }
        public BannerPosition Position { get; }
        public bool IsVisible { get; }
        public int HeightPx { get; }

        public event Action OnAdLoaded;
        public event Action<AdError> OnAdFailedToLoad;
        public event Action OnAdImpression;
        public event Action<int> OnAdHeightChanged;
        public event Action OnAdClicked;

        public void LoadAd();
        public void Show();
        public void Hide();
        public void PauseAutoRefresh();
        public void ResumeAutoRefresh();
        public void Destroy();
        public void Dispose();
    }

    public sealed class AdError
    {
        public string Code { get; }
        public string Message { get; }
    }

    public enum AdState { IDLE, LOADING, LOADED, SHOWING, DESTROYED }
    public enum PlacementType { UNKNOWN, INTERSTITIAL, REWARDED, BANNER }
    public enum BannerPosition { TOP, BOTTOM }


}
```

Error codes are public `const string` fields on `AdErrorCode`, not an enum. Read their exact names from `Runtime/AdError.cs`. Relevant codes include `NOT_INITIALIZED`, `NETWORK_ERROR`, `NO_FILL`, `AD_NOT_READY`, `AD_EXPIRED`, `TIMEOUT`, `UNKNOWN_PLACEMENT`, `PLACEMENT_INACTIVE`, and `THROTTLED`.

Behaviour you must respect (full-screen ads):

- Call `Initialize` once at startup with a positive timeout. Wait for its callback before requesting ads. A failed or timed-out initialization must be reported without starting an automatic initialization retry loop. Repeated calls after completion do not start a fresh initialization attempt. Use either the callback or `OnInitializationComplete` to drive startup, so startup work runs once.
- `debugMode: true` turns on verbose native logs. Use it only in development builds.
- `MagnetAd.VideoVolume` (0..1, default 1) and `MagnetAd.VideoMuted` control video and HTML5 audio and can be set before `Initialize` or at any time, even while a video is playing. `VideoMuted` keeps the volume value.
- Make **one `InterstitialAd` object per placement** and reuse it for the whole session.
- Subscribe to **all** events, including `OnRewarded`, **before** calling `RequestAd()`. If no `OnRewarded` handler is attached when the reward happens, the reward is lost.
- Each `RequestAd()` ends in exactly one `OnAdLoaded` or `OnAdFailedToLoad`. A second `RequestAd()` while one is running is ignored.
- `Show()` with no ready ad raises `OnAdFailedToShow` with `AD_NOT_READY`.
- Every show uses up the ad. After `OnAdDismissed` or `OnAdFailedToShow`, call `RequestAd()` again for the next one.
- Loaded ads can expire; do not assume a fixed validity period. Check `IsLoaded` on the main thread before `Show()`. Also handle `OnAdFailedToShow` with `AD_EXPIRED`, since readiness can change before showing, and call `RequestAd()` for a fresh ad.
- Full-screen ads, including HTML5, close after a valid click opens the destination. Use `OnAdClicked` only for click notifications; finish the show flow through `OnAdDismissed` or `OnAdFailedToShow`.
- The user can close a rewarded video before watching long enough. Then only `OnAdDismissed` fires, with no `OnRewarded`, so `ShowRewarded` must be able to end with `onClosed(false)`.
- If the ad image fails to render after opening, only `OnAdFailedToShow(ASSET_LOAD_FAILED)` fires, with **no** `OnAdDismissed`. So anything you pause in `OnAdShown` must be resumed in **both** `OnAdDismissed` and `OnAdFailedToShow`.
- `OnRewarded` fires once, only for a rewarded video that was watched long enough. Never hard-code a watch time. `PlacementType` is `UNKNOWN` until `OnAdLoaded`.
- `NO_FILL` is not a bug. It means no ad right now; retry later.
- Call `Destroy()` when the owner of the ad is destroyed. If an ad is on screen, `OnAdDismissed` still fires.
- `ClearCache()` is an optional cache-management API. Do not call it during routine preloading or showing. Do not call `Shutdown()` in normal gameplay or when changing scenes.
- `GetSDKVersion()` returns the native SDK version (`"unsupported"` in the Editor). `MagnetAd.Version` is the Unity package version.
- Always compare `AdError.Code` with `AdErrorCode` constants, never with hand-written strings.

Behaviour you must respect (banner):

- A banner overlays the game at the constructor's `TOP` or `BOTTOM` position and persists across scenes. To move it, destroy it and create a new object. Use a separate banner placement id.
- Subscribe to all five banner events before calling `LoadAd()` once, after initialization succeeds. The banner manages subsequent loads; do not add load timers or call `LoadAd()` from a failure callback. `OnAdLoaded` and `OnAdFailedToLoad` can occur repeatedly during the object's lifetime.
- `Show()` and `Hide()` control visibility without recreating the banner. `PauseAutoRefresh()` and `ResumeAutoRefresh()` control refresh. A banner click must not pause gameplay or complete a full-screen show flow.
- `IsVisible` represents the requested show/hide state; it does not prove an ad is loaded or an impression occurred. Use `OnAdLoaded` for load notifications and `OnAdImpression` for impression notifications.
- `HeightPx` is the measured banner height in device pixels, excluding system-bar and cutout insets. It is `-1` until measured. Subscribe to `OnAdHeightChanged(int)` to update UI spacing when the size changes, including after rotation. Hiding preserves the last measured height, so reserve space only while the game requests the banner to be shown. Reset reserved space when hiding or destroying it.
- Fit important UI into `Screen.safeArea`, then reserve the measured banner height at the selected edge inside that area. Convert device pixels to the UI layout's coordinate units (for a screen-space Canvas, account for its scale factor). Do not treat pixels as dp or add safe-area insets twice. Until a measurement arrives, keep important controls away from that edge or delay showing the banner.
- Compare errors with `AdErrorCode` constants. Treat `NO_FILL` as unavailable inventory. For `UNKNOWN_PLACEMENT` or `PLACEMENT_INACTIVE`, tell the developer to check the placement id and publisher panel. For `THROTTLED`, stop manual load requests and leave the existing banner alone. Do not classify configuration errors as ordinary no-fill.

## 3. Get the latest SDK

1. Find the latest release. Use the GitHub API if you can make web requests:
   `https://api.github.com/repos/MagnetAds/magad-unity-package/releases/latest`
   Take the `tag_name` and the asset whose name ends with `.unitypackage` (for example `MagnetAd-X.Y.Z.unitypackage`). Do not use a hard-coded version and do not guess.
2. Install it with the `.unitypackage` file. Do not use the git URL in Package Manager.
3. If an older copy of the SDK exists, tell the developer to delete that folder in the Unity Editor before importing, so old and new files do not mix.
4. How to import:
   - If you can run shell commands, download the file into the project root, then import it by extracting it. A `.unitypackage` is a gzip tar. Each folder inside has a `pathname` file (the target path), an `asset` file (the content) and an `asset.meta` file. Copy each `asset` to its `pathname` and each `asset.meta` to `pathname + ".meta"`. Skip folders without an `asset` file, but still create the folder and its `.meta`. After that, delete the downloaded file and the temp folder.
   - If you cannot download or extract, stop this step and tell the developer to download the file from the releases page and import it with `Assets → Import Package → Custom Package…`. Then continue with the rest of the work.
5. After import, confirm that `Assets/MagnetAd/Runtime/MagnetAd.cs` exists and read `MagnetAd.Version` from it. Read the real C# files and adjust your code if the API differs from section 2.

## 4. Android Gradle setup

Read `Assets/MagnetAd/Editor/MagnetAdDependencies.xml` after import and use its dependency versions if they differ from the list below. The SDK needs these Maven libraries at runtime. Without them the app crashes with `NoClassDefFoundError`.

**If EDM4U is present:** do nothing. The SDK's `Editor/MagnetAdDependencies.xml` is picked up. Tell the developer to run `Assets → External Dependency Manager → Android Resolver → Force Resolve`.

**If EDM4U is not present:** the dependencies go in `Assets/Plugins/Android/mainTemplate.gradle`.

- If the file exists, add these lines inside its `dependencies { }` block, just before `**DEPS**`, and skip any line that is already there:

```gradle
    implementation 'org.jetbrains.kotlin:kotlin-stdlib:2.0.21'
    implementation 'org.jetbrains.kotlinx:kotlinx-coroutines-android:1.8.1'
    implementation 'androidx.core:core-ktx:1.12.0'
    implementation 'com.squareup.okhttp3:okhttp:4.12.0'
    implementation 'org.jetbrains.kotlinx:kotlinx-serialization-json:1.8.1'
    implementation 'org.jetbrains.kotlinx:kotlinx-serialization-core-jvm:1.8.1'
    implementation 'com.google.android.gms:play-services-ads-identifier:18.1.0'
```

- If the file does not exist, do not write it from scratch (its content depends on the Unity version). Tell the developer to turn on **Custom Main Gradle Template** in `Project Settings → Player → Android → Publishing Settings`, then add the lines above. Give them the exact lines.
- These dependency versions require compileSdk 34 or newer. Use an installed Target API Level of at least 34 with a compatible Unity Android build toolchain; projects compiling against API 33 must update their build setup.
- `play-services-ads-identifier` is required at runtime, even if the app removes the `AD_ID` permission. Removing the library can cause `NoClassDefFoundError` when requesting an ad.
- The tested Serialization versions are JSON 1.8.1 and Core 1.8.1. Do not mix JSON 1.8.1 with an older Core. Inspect `force`, `strictly`, substitutions, and raw jar/aar copies if resolution differs. If another SDK needs newer versions, verify a compatible pair instead of forcing an older one.
- When diagnosing `AbstractMethodError`, check the selected Core and JSON runtime versions in the exported Android Gradle project with `./gradlew :launcher:dependencyInsight --dependency kotlinx-serialization --configuration releaseRuntimeClasspath`. Adapt the module and configuration to the affected release variant; on Windows use `gradlew.bat`.

**Maven mirror for Iran:** `dl.google.com` is often blocked in Iran, so add the Myket mirror **before** `google()`:

```gradle
maven { url 'https://maven.myket.ir/' }
```

- Unity 2022.2 and newer: put it in `settingsTemplate.gradle`, in **both** the `pluginManagement.repositories` and `dependencyResolutionManagement.repositories` blocks.
- Unity 2021.3: put it in the `repositories` blocks of `baseProjectTemplate.gradle`.
- If the needed template does not exist, tell the developer to turn on **Custom Gradle Settings Template** (or **Custom Base Gradle Template** on 2021.3) and add the line before `google()`.

If a `Duplicate class kotlin.collections.jdk8...` build error is possible (an old plugin brings `kotlin-stdlib-jdk7`/`jdk8`), mention this fix in your final notes for `mainTemplate.gradle`:

```gradle
configurations.all {
    resolutionStrategy.eachDependency { details ->
        if (details.requested.group == 'org.jetbrains.kotlin' && details.requested.name.startsWith('kotlin-stdlib-jdk')) {
            details.useTarget 'org.jetbrains.kotlin:kotlin-stdlib:2.0.21'
        }
    }
}
```

## 5. Code to write

Create the layer below. Use the project's namespace and scripts folder. If none exists, use the namespace `Game.Ads` and the folder `Assets/Scripts/Ads/`. One public type per file. If the project uses `.asmdef` files, add one for this folder (or use the existing one) that references the MagnetAd runtime assembly.

```
Ads/
  Core/
    AdType.cs
    AdBannerPosition.cs
    AdNetworkError.cs
    IAdNetwork.cs
    AdManager.cs
  Config/
    AdsConfig.cs
  Networks/
    Magnet/
      MagnetAdNetwork.cs
```

Do not build a sample or test screen. The deliverable is the ad layer plus clear usage instructions for the developer (section 7).

### 5.1 `AdType`, `AdBannerPosition`, `AdNetworkError`

- `enum AdType { Interstitial, Rewarded }` (full-screen types only; the banner has its own members below).
- `enum AdBannerPosition { Top, Bottom }`: the network-neutral banner edge. Do not name it `BannerPosition`, which clashes with the SDK type.
- `AdNetworkError`: a small immutable class with `string NetworkName`, `string Code`, `string Message`, `bool IsNoFill`, and a good `ToString()`. It keeps SDK-specific error types out of game code.

### 5.2 `AdsConfig` — the only place for ids

A static class with constants. This is the single place the developer edits:

```csharp
public static class AdsConfig
{
    public const string MagnetAppId = "YOUR_MAGNET_APP_ID";
    public const string MagnetInterstitialPlacementId = "YOUR_MAGNET_INTERSTITIAL_PLACEMENT_ID";
    public const string MagnetRewardedPlacementId = "YOUR_MAGNET_REWARDED_PLACEMENT_ID";
    public const string MagnetBannerPlacementId = "YOUR_MAGNET_BANNER_PLACEMENT_ID";
}
```

Also add:

- `bool MagnetDebugLogs` that is `true` only in the Editor and development builds (use `Debug.isDebugBuild`).
- Helper `IsPlaceholder(string id)` that returns `true` for empty ids or ids starting with `YOUR_`.

At startup, if an id is still a placeholder, log **one** clear error that says exactly which constant in which file must be filled in, and skip that network or ad type. Do not crash.

### 5.3 `IAdNetwork` — the network contract

Any ad network (MagnetAd now, others later) implements this:

```csharp
public interface IAdNetwork
{
    string Name { get; }
    bool IsInitialized { get; }
    bool Supports(AdType type);

    void Initialize(Action<bool> onComplete);
    void RequestAd(AdType type);
    bool IsAdReady(AdType type);
    bool IsAdLoading(AdType type);
    void ShowAd(AdType type);
    void DestroyAd(AdType type);
    void DestroyAll();

    event Action<AdType> AdLoaded;
    event Action<AdType, AdNetworkError> AdFailedToLoad;
    event Action<AdType> AdShown;
    event Action<AdType> AdClicked;
    event Action<AdType> AdClosed;
    event Action<AdType, AdNetworkError> AdFailedToShow;
    event Action<AdType> RewardEarned;

    bool SupportsBanner { get; }
    bool IsBannerVisible { get; }
    int BannerHeightPx { get; }
    void ShowBanner(AdBannerPosition position);
    void HideBanner();
    void PauseBannerRefresh();
    void ResumeBannerRefresh();
    void DestroyBanner();

    event Action BannerLoaded;
    event Action<AdNetworkError> BannerFailedToLoad;
    event Action BannerImpression;
    event Action BannerClicked;
    event Action<int> BannerHeightChanged;
}
```

### 5.4 `MagnetAdNetwork : IAdNetwork` — the MagnetAd implementation

A plain C# class (not a MonoBehaviour). Constructor takes the app id, the placement id for each `AdType`, and the banner placement id.

Implement the APIs required by the integration; expose optional controls only when useful:

- `Initialize` calls `MagnetAd.Initialize(appId, AdsConfig.MagnetDebugLogs, MagnetAd.DefaultInitTimeoutMs, callback)`. If already initialized (`MagnetAd.IsInitialized()`), complete right away with `true`. Guard against double calls while init is running and complete all waiting callbacks with the one result. Use the initialization callback as the single completion path; do not also drive startup from the global event.
- Keep one `InterstitialAd` per `AdType`, created lazily on first request. `Supports(type)` returns `false` when that type's placement id is a placeholder.
- When creating an `InterstitialAd`, subscribe to all 8 events **before** the first `RequestAd()`: `OnAdLoading`, `OnAdLoaded`, `OnAdFailedToLoad`, `OnAdShown`, `OnAdClicked`, `OnAdDismissed`, `OnAdFailedToShow`, `OnRewarded`. Map them to the `IAdNetwork` events. Convert `AdError` to `AdNetworkError`; set `IsNoFill` when `Code == AdErrorCode.NO_FILL`.
- `RequestAd(type)`: if not initialized, raise `AdFailedToLoad` with code `NOT_INITIALIZED` instead of calling the SDK. If already loading or loaded, do nothing. Otherwise call `RequestAd(InterstitialAd.DefaultRequestTimeoutMs)`.
- `IsAdReady` uses `IsLoaded`; for `AdType.Rewarded`, also require `PlacementType == PlacementType.REWARDED` before enabling a reward offer. If a loaded placement is not rewarded, report the configuration mismatch and do not promise a reward. `IsAdLoading` uses `IsLoading`.
- `ShowAd(type)` calls `Show()`. If the ad is not ready, it still calls `Show()` so the SDK reports `AD_NOT_READY` through the normal event.
- `DestroyAd` calls `Destroy()`, unsubscribes the handlers and drops the reference. `DestroyAll` does it for every type **and** the banner.
- Banner: keep at most one `BannerAd`. `SupportsBanner` is `false` when the banner placement id is a placeholder.
  - `ShowBanner(position)`: if not initialized, raise `BannerFailedToLoad` with `NOT_INITIALIZED` and do nothing else. If there is no banner yet, create `new BannerAd(id, position)` (map `AdBannerPosition` to `BannerPosition`), subscribe to all 5 events, then call `LoadAd()` once. If a banner exists at the **same** position, only call `Show()`. If it exists at a **different** position, destroy it and create a new one at the new position.
  - `HideBanner` → `Hide()`. `PauseBannerRefresh`/`ResumeBannerRefresh` → `PauseAutoRefresh()`/`ResumeAutoRefresh()`. `IsBannerVisible` → a banner exists and `IsVisible`. `BannerHeightPx` → `HeightPx`, or `-1` if no banner exists. Forward `OnAdHeightChanged` to `BannerHeightChanged`; discard callbacks from a destroyed or replaced banner.
  - `DestroyBanner` calls `Destroy()`, unsubscribes the handlers and drops the reference.
  - Map `OnAdLoaded`, `OnAdFailedToLoad`, `OnAdImpression`, `OnAdClicked`, and `OnAdHeightChanged` to `BannerLoaded`, `BannerFailedToLoad`, `BannerImpression`, `BannerClicked`, and `BannerHeightChanged`, respectively. Set `IsNoFill` only for `AdErrorCode.NO_FILL`; preserve other error codes for diagnosis. Never call `LoadAd()` again from a failure: let the banner manage subsequent loads.
- Extra MagnetAd-only members, for game code that needs them through `AdManager.Instance.GetNetwork<MagnetAdNetwork>()`: `SetVideoVolume(float)` → `MagnetAd.VideoVolume`, `SetVideoMuted(bool)` → `MagnetAd.VideoMuted`, `float VideoVolume`, `bool VideoMuted`, `ClearCache()` → `MagnetAd.ClearCache()`, `string NativeSdkVersion` → `MagnetAd.GetSDKVersion()`, `string PackageVersion` → `MagnetAd.Version`, `AdState GetState(AdType)`, `PlacementType GetPlacementType(AdType)`.
- In the Editor, log once that MagnetAd ads only work in an Android build, so the developer is not confused by failures.

### 5.5 `AdManager` — what game code talks to

A `MonoBehaviour` singleton that survives scene loads (`DontDestroyOnLoad`). It creates itself on first access to `AdManager.Instance`, so no scene edits are needed.

- Holds an ordered list of `IAdNetwork` (priority order). In `Awake`, register `MagnetAdNetwork` built from `AdsConfig` (skip it with a clear error if the app id is a placeholder). Expose `RegisterNetwork(IAdNetwork)` for future networks.
- `Initialize(Action<bool> onComplete = null)`: initializes all networks, safe to call many times. On success, preload every supported `AdType`. On initialization failure, complete waiting callbacks with `false`, disable ad requests for that network, and report the failure. Do not schedule repeated SDK initialization attempts. `bool IsInitialized`.
- `bool AutoInitialize` (serialized, default `true`): if on, `Initialize()` runs in `Start`.
- Preloading: after a load failure, retry transient failures with backoff (for example 5s, 10s, 20s, max 60s; longer for `NO_FILL`), using unscaled time. Keep at most one pending retry per network/type and cancel it on success or destruction. Report invalid placement configuration instead of repeatedly requesting it. After an ad closes or fails to show, request the next one right away. Do not use any timer that checks or requests ads on a fixed interval. Check readiness when a show is requested and load a fresh ad if needed. Handle `AD_EXPIRED` if readiness changes before showing; do not hard-code an expiry duration.
- `bool IsInterstitialReady`, `bool IsRewardedReady`: `true` if any network has that type ready.
- `ShowInterstitial(Action onClosed = null)`: shows from the first network that is ready. If none is ready, call `onClosed` right away and request a new ad.
- `ShowRewarded(Action onRewardEarned, Action<bool> onClosed = null)`: same, but `onRewardEarned` is called only when `RewardEarned` fires, and `onClosed(bool rewarded)` tells if the reward was earned.
- Each show's callbacks must fire **exactly once**, whether the ad ends with `AdClosed` or `AdFailedToShow`. Guard against both arriving.
- Allow only one full-screen show at a time, including the interval before `AdShown` arrives. Reject a concurrent call with a warning and complete that caller with `onClosed` or `onClosed(false)` without changing the active show callbacks or awarding a reward.
- `bool PauseGameDuringAds` (serialized, default `true`): on `AdShown`, save `Time.timeScale` and `AudioListener.pause`, then set timeScale to 0 and pause audio. Restore the saved values on `AdClosed` **and** on `AdFailedToShow`.
- Public C# events so game code can listen: `InterstitialLoaded`, `RewardedLoaded`, `AdShown`, `AdClosed`, `AdClicked`, `AdFailedToLoad`, `AdFailedToShow`, `RewardEarned` (with `AdType` and `AdNetworkError` where it makes sense).
- Banner:
  - `ShowBanner(AdBannerPosition position = AdBannerPosition.Bottom)`: shows the banner from the first network where `SupportsBanner` is `true`. If ads are not initialized yet, remember the request and do it right after `Initialize` succeeds. Safe to call many times.
  - `HideBanner()`, `DestroyBanner()`, `PauseBannerRefresh()`, `ResumeBannerRefresh()`, `bool IsBannerVisible`. Remember whether the game asked for the banner to be shown or hidden, so a later init or a position change keeps that choice.
  - Do **not** retry banner loads yourself and do not use any timer for the banner; the SDK refreshes and retries on its own. `NO_FILL` banner failures are logged once at info level; report configuration errors clearly without starting manual retries.
  - Public C# events: `BannerLoaded`, `BannerFailedToLoad` (with `AdNetworkError`), `BannerImpression`, `BannerClicked`, `BannerHeightChanged(int heightPx)`. Expose `int BannerHeightPx` and update any game UI spacing through the height event and visibility changes.
  - The banner does not pause the game or the audio, and `PauseGameDuringAds` does not apply to it.
- `T GetNetwork<T>() where T : class, IAdNetwork` for network-specific features.
- `OnDestroy` cancels pending retries, completes any active show without awarding an unearned reward, restores paused game/audio state, and calls `DestroyAll()` on every network (this also removes the banner). Guard teardown so ad events cannot schedule new loads. A duplicate singleton must not destroy the active singleton's networks.
- Log with a clear prefix like `[AdManager]`.

### 5.6 Code quality

- Null-safe everywhere. No exceptions leak to game code.
- Do not add code comments.
- No `async void`, no blocking waits, no `Thread.Sleep`.
- Unsubscribe every handler you subscribe.
- No `#if UNITY_ANDROID` around SDK calls; the SDK already handles other platforms. Use `#if UNITY_EDITOR` only for the one-time Editor note.
- Code must compile for both the Editor and the Android target.

## 6. Check your work

- Make sure every file compiles: namespaces, `using MagnetAdSDK;`, `.asmdef` references, no missing types. If you can run Unity in batch mode or read `Editor.log`, use it. Otherwise re-read each file against the real SDK source.
- Make sure each `IAdNetwork` event is wired in `MagnetAdNetwork` and handled in `AdManager`, including all 5 banner events and the measured-height property.
- Make sure nothing calls `BannerAd.LoadAd()` more than once per banner object, and nothing retries it from `OnAdFailedToLoad` or a timer.
- Check initialization completes once without a retry loop; show callbacks and rewards complete once; pending retries are cancelled during teardown.
- Check banner UI spacing uses `HeightPx`/`OnAdHeightChanged`, handles `-1`, hide/show, destruction, rotation, and Canvas scaling.
- Make sure no real ids are in the code, and no files inside `Assets/MagnetAd/` were changed.

## 7. Final message to the developer

End with a short report in the developer's language, in this order:

**A. What I did** — files added or changed, the SDK version installed, and how Gradle was set up.

**B. What you must do now** — a numbered checklist with exact file paths and exact menu paths. Include only the items that apply:

1. **Import the SDK**, if you could not do it yourself: download link and import menu path. Delete the old SDK folder first if one exists.
2. **Put your ids from the MagnetAd publisher panel** in `<exact path>/AdsConfig.cs`:
   - App Id → `MagnetAppId`
   - Interstitial (plain) Placement Id → `MagnetInterstitialPlacementId`
   - Rewarded Placement Id → `MagnetRewardedPlacementId`
   - Banner Placement Id → `MagnetBannerPlacementId`
   - Use a rewarded placement only where you really give a reward. If you do not use a type (or the banner), leave its placeholder; it is then skipped.
3. **Gradle**: any template toggle to turn on in `Project Settings → Player → Android → Publishing Settings`, the lines to paste, or `Force Resolve` if EDM4U is used.
4. **Player Settings (Android)**: Minimum API Level 21 or higher, Scripting Backend **IL2CPP**, Target Architectures includes **ARM64**. Note which of these already look wrong.
5. **Use `AdManager` in your game**. Give short, ready-to-paste C# examples that fit this project's code, for:
   - Starting ads: access `AdManager.Instance` once at app startup so the auto-created object can run `Start`; if `AutoInitialize` is off, call `AdManager.Instance.Initialize()` explicitly.
   - Showing an interstitial at a natural break (for example level end) with `ShowInterstitial(onClosed)`, and continuing the game inside `onClosed`.
   - A rewarded button: enable it only when `IsRewardedReady` is `true`, call `ShowRewarded(onRewardEarned, onClosed)`, and give the reward only inside `onRewardEarned`. If the reward matters for money, also record it on your own server.
   - Listening to `AdManager` events, if the game needs them.
   - Video sound: syncing the game's sound settings with `GetNetwork<MagnetAdNetwork>().SetVideoVolume(...)` and `SetVideoMuted(...)`.
   - Banner: `AdManager.Instance.ShowBanner(AdBannerPosition.Bottom)` on the screens that should have one (for example the main menu), `HideBanner()` where it must not cover the game (for example during gameplay), and `DestroyBanner()` when it is no longer needed. Name the affected UI and show how to reserve measured banner space using `BannerHeightPx` and `BannerHeightChanged`, within the safe area and converted to Canvas units.
   - Turning off `PauseGameDuringAds` if the game pauses itself.
   If you found good places in the project for these calls (level end, reward buttons, sound settings), name the exact files and methods, but do not change game logic without asking.
6. **Test on a real Android device**. Ads do not show in the Editor. Check init, request and show for both full-screen types, check that the banner appears at the right edge, hides and shows, and does not cover important UI, and watch the `[AdManager]` and `[MagnetAd]` logs in logcat.
7. **Before release**: make sure debug logs are off in release builds (they follow `Debug.isDebugBuild`).
8. **Google Play only**: the SDK adds the `com.google.android.gms.permission.AD_ID` permission, so check the merged manifest and complete the applicable Google Play advertising ID and data disclosures for your app. For apps made for children that must not have it, add `<uses-permission android:name="com.google.android.gms.permission.AD_ID" tools:node="remove" />` to your own manifest. Keep the `play-services-ads-identifier` dependency anyway.

**C. If something goes wrong** — a short table:

| Problem | Fix |
|---|---|
| `NoClassDefFoundError` on device | Gradle dependencies are missing |
| `Could not resolve ...` during build | Add the Myket mirror before `google()` |
| `Duplicate class ...` | Remove raw duplicate jar/aar files, or use the `kotlin-stdlib-jdk` fix |
| `NO_FILL` | No ad right now; use full-screen backoff and let the banner manage its own loads |
| `AD_EXPIRED` | The loaded ad expired; request a fresh ad and wait for `OnAdLoaded` |
| Nothing shows in the Editor | Expected; test on an Android device |
| Banner never appears | Check `BannerFailedToLoad`: `UNKNOWN_PLACEMENT` or `PLACEMENT_INACTIVE` means the banner id or panel setting is wrong. Also check `HideBanner()` was not called |
| `THROTTLED` on the banner | Stop repeated manual banner loads; call `LoadAd()` only once per object |
| Banner covers game UI | Reserve measured `BannerHeightPx` within the safe area, update on `BannerHeightChanged`, and clear spacing when hidden |
