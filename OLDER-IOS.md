# Skipped on iOS 26

These are the 85 rows that were moved out of the main table in [README.md](README.md). Frank is on an iOS 26 iPhone with no jailbreak and signs his own IPAs with LCSign. These dylibs do not fit that setup.

Why a row is here (one line each): built for TrollFools/TrollStore or another iOS 14 to 17 tool, a rootless jailbreak tweak, built for LiveContainer (which needs TrollStore), an old jailbreak-style `.deb`, or built for a named old app version. Full rows, source links and credits are in [README.md](README.md) and [`catalog.json`](catalog.json). Nothing was tested on iOS 26.

> I'm here helping the community and would appreciate your help. Venmo me at https://venmo.com/u/Frank-Contreras-80

_Nothing is lost from these rows: each one is still in `catalog.json` with its purpose, target, iOS range, source repo, credit and `ios26Reason`._


## Fixes (10)

| Dylib | What it does | Why it is skipped on iOS 26 | Source repo |
| --- | --- | --- | --- |
| BGSessionFix † | Redirects background network sessions to normal sessions so apps work in the iOS Simulator. | iOS Simulator debugging helper; not for a signed app on an iPhone. | [NohamR](https://github.com/NohamR/Tweaks) |
| BusinessJB † | Bypasses jailbreak detection in the Business (La Banque Postale) app. | Built for Business 2.3.000 on iOS 15; old app version. | [NohamR](https://github.com/NohamR/Tweaks) |
| CreditAgricoleJB † | Bypasses jailbreak detection in the Ma Banque (Credit Agricole) app. | Built for Ma Banque 47.0.0 on iOS 15.8.6; old app version. | [NohamR](https://github.com/NohamR/Tweaks) |
| VolkswagenJB † | Bypasses jailbreak detection in the Volkswagen app. | Built for Volkswagen 2.72.0 on iOS 16.7.15; old app version. | [NohamR](https://github.com/NohamR/Tweaks) |
| hide-dyld † | Hides loaded dylib names from apps that check for jailbreak or injected libraries. | Rootless jailbreak tweak; no TrollStore/TrollFools on iOS 26. | [ilian](https://github.com/ilian/ios-tweaks-rootless) |
| Contacts † | Makes apps see full contacts permission and can supply a fake contact list from a JSON file. | Built for LiveContainer apps; LiveContainer needs TrollStore, not on iOS 26. | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) |
| Telegram † | Fixes Telegram in LiveContainer by downgrading background network sessions and silencing notification entitlement errors. | Built for LiveContainer apps; LiveContainer needs TrollStore, not on iOS 26. | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) |
| DisableSiriINPreferences † | Makes apps think Siri is allowed so Telegram, WhatsApp and WeChat can launch without a paid developer account. | Built for LiveContainer apps; LiveContainer needs TrollStore, not on iOS 26. | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) |
| WhatsAppDisableSiriEntitlement † | Same Siri-permission fix for WhatsApp, so it can launch without the Siri entitlement. | Built for LiveContainer apps; LiveContainer needs TrollStore, not on iOS 26. | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) |
| RemoveObserver † | Blocks UIScreen screen-capture observers that cause problems in Telegram. | Built for LiveContainer apps; LiveContainer needs TrollStore, not on iOS 26. | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) |

## Privacy and ad blocking (16)

| Dylib | What it does | Why it is skipped on iOS 26 | Source repo |
| --- | --- | --- | --- |
| `adspeed.dylib` | Ad blocker that targets common ad SDKs (Google Mobile Ads, AppLovin, Snap and Amazon ad classes are named in the binary). | From a 2024 TrollFools collection for iOS 14-17; 2024 binary, no source. | [wuaan204](https://github.com/wuaan204/Dylibs-for-TrollFools) |
| `NA.dylib` | Blocks Facebook ads; the binary names itself FacebookNoAds. | From a 2024 TrollFools pack; built for an old Facebook version. | [wuaan204](https://github.com/wuaan204/Dylibs-for-TrollFools) |
| OqeePlus (iOS) † | Blocks ad setup in the Oqee streaming app. | Built for Oqee 2.40 as an injected tweak; old app version. | [NohamR](https://github.com/NohamR/Tweaks) |
| OqeePlus (tvOS) † | Blocks ad setup in the Oqee streaming app on Apple TV. | tvOS tweak; not for iPhone, and built for Oqee 2.40. | [NohamR](https://github.com/NohamR/Tweaks) |
| TF1Plus (iOS) † | Blocks ad setup in the TF1+ streaming app. | Built for TF1+ 23.3.1; old app version. | [NohamR](https://github.com/NohamR/Tweaks) |
| TF1Plus (tvOS) † | Blocks ad setup in the TF1+ streaming app on Apple TV. | tvOS tweak; not for iPhone, and built for TF1+ 11.36.0. | [NohamR](https://github.com/NohamR/Tweaks) |
| GrindrAds † | Combined ad blocker for Grindr: hides ad views and blocks ad SDK calls. | Built for LiveContainer apps; LiveContainer needs TrollStore, not on iOS 26. | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) |
| GrindrAdBlock † | Older combined ad blocker for Grindr; source only, not in the CMake build list. | Built for LiveContainer apps; LiveContainer needs TrollStore, not on iOS 26. | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) |
| AppLovin † | Blocks the AppLovin ad SDK in Grindr. | Built for LiveContainer apps; LiveContainer needs TrollStore, not on iOS 26. | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) |
| AppLovinMax † | Blocks the AppLovin MAX ad SDK in Grindr. | Built for LiveContainer apps; LiveContainer needs TrollStore, not on iOS 26. | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) |
| BidMachine † | Blocks the BidMachine ad SDK in Grindr. | Built for LiveContainer apps; LiveContainer needs TrollStore, not on iOS 26. | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) |
| Vungle † | Blocks the Vungle ad SDK in Grindr. | Built for LiveContainer apps; LiveContainer needs TrollStore, not on iOS 26. | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) |
| Unity † | Blocks the Unity Ads SDK in Grindr. | Built for LiveContainer apps; LiveContainer needs TrollStore, not on iOS 26. | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) |
| SafariPopupBlocker † | Blocks in-app Safari pop-ups and external jumps in Grindr. | Built for LiveContainer apps; LiveContainer needs TrollStore, not on iOS 26. | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) |
| adblock † | Blocks Google Mobile Ads from starting in the injected app. | Rootless jailbreak tweak; no TrollStore/TrollFools on iOS 26. | [ilian](https://github.com/ilian/ios-tweaks-rootless) |
| Skip Ads ‡ | Blocks or skips ads in any app; the README gives the name only. | TrollStore/TrollFools release for iOS 14-17; not supported on iOS 26. | [pisknk](https://github.com/pisknk/TrollFools-Dylibs) |

## UI and YouTube tweaks (20)

| Dylib | What it does | Why it is skipped on iOS 26 | Source repo |
| --- | --- | --- | --- |
| `YTLitePlus.dylib` | YouTube mod with ad blocking, background playback and other improvements. | Hooks YouTube internals; built for older YouTube versions, not iOS 26. | [thanhbinh-ic](https://github.com/thanhbinh-ic/iOS-IPA-Tweaks-Collection), [rifty600](https://github.com/rifty600/dylibs) |
| `YouPiP.dylib` | Enables YouTube Picture-in-Picture for all users. | Hooks YouTube internals; built for older YouTube versions, not iOS 26. | [thanhbinh-ic](https://github.com/thanhbinh-ic/iOS-IPA-Tweaks-Collection), [rifty600](https://github.com/rifty600/dylibs), [wuaan204](https://github.com/wuaan204/Dylibs-for-TrollFools) |
| `YouTubeDislikesReturn.dylib` | Brings back the dislike counter on YouTube. | Hooks YouTube internals; built for older YouTube versions, not iOS 26. | [thanhbinh-ic](https://github.com/thanhbinh-ic/iOS-IPA-Tweaks-Collection), [rifty600](https://github.com/rifty600/dylibs) |
| `iSponsorBlock.dylib` | Skips sponsored segments inside YouTube videos. | Hooks YouTube internals; built for older YouTube versions, not iOS 26. | [thanhbinh-ic](https://github.com/thanhbinh-ic/iOS-IPA-Tweaks-Collection), [rifty600](https://github.com/rifty600/dylibs) |
| `YTLite.dylib` | YouTube tweak (YTLite); the feature list is not stated in the repo. | From a 2024 TrollFools pack for iOS 14-17. Tied to old YouTube versions. | [wuaan204](https://github.com/wuaan204/Dylibs-for-TrollFools) |
| `YTUHD.dylib` | YouTube tweak with a UHD settings bundle; purpose is not stated in the repo. | From a 2024 TrollFools pack for iOS 14-17. Purpose and app version not stated. | [wuaan204](https://github.com/wuaan204/Dylibs-for-TrollFools) |
| `BHTikTokPlus.dylib` | TikTok mod (BHTikTok Plus) that adds extra features and a settings menu. | TrollFools mod for old TikTok versions on iOS 14-17. | [wuaan204](https://github.com/wuaan204/Dylibs-for-TrollFools), [pisknk](https://github.com/pisknk/TrollFools-Dylibs) |
| `BHTwitter.dylib` | Twitter/X mod (BHTwitter) that adds extra features and a settings menu. | TrollFools mod for old Twitter/X versions on iOS 14-17. | [wuaan204](https://github.com/wuaan204/Dylibs-for-TrollFools) |
| `TwitterNoAds.dylib` | Removes ads in Twitter/X. | From a 2024 TrollFools pack for iOS 14-17. Built for old Twitter/X, no source. | [wuaan204](https://github.com/wuaan204/Dylibs-for-TrollFools) |
| BHX ‡ | Twitter/X mod (BHX); the README lists the name only. | TrollStore/TrollFools release for Twitter/X 10.56 on iOS 14-17. | [pisknk](https://github.com/pisknk/TrollFools-Dylibs) |
| `Rocket.dylib` | Rocket for Instagram: blocks ads and adds extra Instagram features. | From a 2024 TrollFools pack for iOS 14-17. Built for an old Instagram version. | [wuaan204](https://github.com/wuaan204/Dylibs-for-TrollFools) |
| `RIPass.dylib` | Purpose not stated. | From a 2024 TrollFools pack for iOS 14-17. Purpose not stated. | [wuaan204](https://github.com/wuaan204/Dylibs-for-TrollFools) |
| Regram ‡ | Instagram mod (Regram); the README gives the name only. | TrollStore/TrollFools release for Instagram 345.3.3 on iOS 14-17. | [pisknk](https://github.com/pisknk/TrollFools-Dylibs) |
| uYouPlus ‡ | YouTube mod (uYouPlus) with ad blocking and extra playback features. | TrollStore/TrollFools release for YouTube 19.34.2 on iOS 14-17. | [pisknk](https://github.com/pisknk/TrollFools-Dylibs) |
| `Wolf.dylib` | Facebook mod known as "Facebook Wolf"; features are not stated in the repo. | From a 2024 TrollFools pack for iOS 14-17. Built for an old Facebook version. | [wuaan204](https://github.com/wuaan204/Dylibs-for-TrollFools), [pisknk](https://github.com/pisknk/TrollFools-Dylibs) |
| `Faced.dylib` | Purpose not stated. | From a 2024 TrollFools pack for iOS 14-17. Purpose not stated. | [wuaan204](https://github.com/wuaan204/Dylibs-for-TrollFools) |
| `ActionBarReborn.dylib` | Adds Undo, Select and Paste buttons to the keyboard in injected apps. | Shared for TrollFools on iOS 14-17; built before iOS 26. | [wuaan204](https://github.com/wuaan204/Dylibs-for-TrollFools) |
| `MiYou.dylib` | Part of the WeChat++ mod package (Wechat++.zip); purpose not stated. | From a 2024 TrollFools pack for iOS 14-17. Purpose not stated. | [wuaan204](https://github.com/wuaan204/Dylibs-for-TrollFools) |
| `WXHelper.dylib` | WeChat++ helper component (Wechat++.zip); purpose not stated. | From a 2024 TrollFools pack for iOS 14-17. Purpose not stated. | [wuaan204](https://github.com/wuaan204/Dylibs-for-TrollFools) |
| `xnsp.dylib` | WeChat++ helper/settings piece; its code mentions video download and ad toggles, but the repo does not state its purpose. | From a 2024 TrollFools pack for iOS 14-17. Purpose not stated. | [wuaan204](https://github.com/wuaan204/Dylibs-for-TrollFools) |

## Modding and game tools (8)

| Dylib | What it does | Why it is skipped on iOS 26 | Source repo |
| --- | --- | --- | --- |
| `MaxCheat_v2.7.57.deb` | Memory scanner and game editor in the style of Cheat Engine. | Old .deb package; needs a jailbreak-style install, not a signed IPA. | [thanhbinh-ic](https://github.com/thanhbinh-ic/iOS-IPA-Tweaks-Collection) |
| `com.ios.libtool_1.0.3_iphoneos-arm.deb` | LibTool for Unity: finds hidden values and offsets in Unity games and dumps them. | Old .deb package; needs a jailbreak-style install, not a signed IPA. | [thanhbinh-ic](https://github.com/thanhbinh-ic/iOS-IPA-Tweaks-Collection) |
| `com.test.h5gg_0.0.1_iphoneos-arm.deb` | H5GG mod engine: memory editing with JavaScript APIs and an HTML5 UI. | Old .deb mod engine; jailbreak-style install, supports older iOS. | [thanhbinh-ic](https://github.com/thanhbinh-ic/iOS-IPA-Tweaks-Collection) |
| `hideiconH5gg-iGameGod.dylib` | Hides the floating on-screen icons of H5GG and iGameGod. | Hides old H5GG/iGameGod menus; tied to older mod tool versions. | [thanhbinh-ic](https://github.com/thanhbinh-ic/iOS-IPA-Tweaks-Collection) |
| `iOS Gods Popup Gone.dylib` | Removes the iOSGods login and social pop-ups shown when opening modded games. | Removes popups from old iOSGods mod menus; tied to old game mod builds. | [thanhbinh-ic](https://github.com/thanhbinh-ic/iOS-IPA-Tweaks-Collection), [rifty600](https://github.com/rifty600/dylibs) |
| `iOSGods.com.DA2_5.3.4+iOSGods.com_iphoneos-arm.deb` | Game mod package from iOSGods (DA2); the purpose and game are not stated in the repo. | Old game mod .deb; not for a signed IPA and game/version not stated. | [thanhbinh-ic](https://github.com/thanhbinh-ic/iOS-IPA-Tweaks-Collection), [rifty600](https://github.com/rifty600/dylibs) |
| HatchDragons † | Changes HatchDragons game requests so spending currency adds it instead, and logs game network calls. | Built for HatchDragons 1.2.1 on iOS 18.3; old app version. | [NohamR](https://github.com/NohamR/Tweaks) |
| `TikTok TipTip.dylib` | H5GG mod engine build by tiptip (floating menu, script loader, memory tools), named for TikTok. | 2024 H5GG mod engine build; made for iOS 14-17 tools. | [wuaan204](https://github.com/wuaan204/Dylibs-for-TrollFools) |

## Automation (4)

| Dylib | What it does | Why it is skipped on iOS 26 | Source repo |
| --- | --- | --- | --- |
| `xyz.cypwn.autorc_2.4.1_iphoneos-arm64.deb` | AutoRC: automation scripts and configs from CyPwn, per the README. | Old .deb package; needs a jailbreak-style install, not a signed IPA. | [thanhbinh-ic](https://github.com/thanhbinh-ic/iOS-IPA-Tweaks-Collection), [rifty600](https://github.com/rifty600/dylibs) |
| `zxautorc.deb` | AutoRC automation scripts and configs, per the README. | Old .deb package; needs a jailbreak-style install, not a signed IPA. | [thanhbinh-ic](https://github.com/thanhbinh-ic/iOS-IPA-Tweaks-Collection), [rifty600](https://github.com/rifty600/dylibs) |
| Autoclicker ‡ | Auto-clicker for any app; the README gives the name only. | TrollStore/TrollFools release for iOS 14-17; not supported on iOS 26. | [pisknk](https://github.com/pisknk/TrollFools-Dylibs) |
| NetworkLoader † | Lets tweaks be sent to a LiveContainer app over a local network socket and loaded at runtime. | Built for LiveContainer apps; LiveContainer needs TrollStore, not on iOS 26. | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) |

## Other (27)

| Dylib | What it does | Why it is skipped on iOS 26 | Source repo |
| --- | --- | --- | --- |
| CanardDumper † | Dumps PDFs opened in the Le Canard Enchainee app to Documents/CanardDumps for research. | Hooks Le Canard Enchaine app internals from an old build; research tool. | [NohamR](https://github.com/NohamR/Tweaks) |
| RMHook † | Lets the reMarkable app connect to a self-hosted rmfakecloud server. | Hooks the reMarkable app; built for an older app version. | [NohamR](https://github.com/NohamR/Tweaks) |
| VTableExplorer † | Lists loaded Objective-C/Swift classes and vtable details at runtime (developer inspection tool). | Built for LiveContainer apps on iOS 16; needs TrollStore. | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) |
| FlexDispatcher † | Opens the Flex debugger window after the app starts (needs Flex injected). | Built for LiveContainer on iOS 16 and needs Flex injected. | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) |
| flex † | FLEX, an in-app debugging and view-inspection library, built as flex.dylib. | Rootless jailbreak tweak; no TrollStore/TrollFools on iOS 26. | [ilian](https://github.com/ilian/ios-tweaks-rootless) |
| flex-launcher † | Opens the FLEX explorer window 1.5 seconds after the app starts. | Rootless jailbreak tweak; no TrollStore/TrollFools on iOS 26. | [ilian](https://github.com/ilian/ios-tweaks-rootless) |
| DisableScreenCaptureDetection † | Stops apps from detecting screenshots or screen recording. | Built for LiveContainer apps; LiveContainer needs TrollStore, not on iOS 26. | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) |
| SpoofCloudKit † | Mocks CloudKit answers so new Telegram accounts can be created. | Built for LiveContainer apps; LiveContainer needs TrollStore, not on iOS 26. | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) |
| LocationSpoof † | Spoofs GPS location, locale, timezone and phone country from a text file. | Built for LiveContainer apps; LiveContainer needs TrollStore, not on iOS 26. | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) |
| Force-iPad † | Makes apps think the device is an iPad. | Built for LiveContainer apps; LiveContainer needs TrollStore, not on iOS 26. | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) |
| Force-iPhone † | Makes apps think the device is an iPhone. | Built for LiveContainer apps; LiveContainer needs TrollStore, not on iOS 26. | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) |
| SSL † | Disables TLS certificate checks in Grindr for traffic inspection; source only, not in the CMake build list. | Built for LiveContainer apps; LiveContainer needs TrollStore, not on iOS 26. | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) |
| FindCopyProtected † | Disables copy-protection and "secret media" flags in Telegram so protected messages can be copied or saved. | Built for LiveContainer apps; LiveContainer needs TrollStore, not on iOS 26. | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) |
| WebRecorder † | Logs the URLs WeChat opens in its in-app browser. | Built for LiveContainer apps; LiveContainer needs TrollStore, not on iOS 26. | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) |
| WhatsAppBypassSecureEntry † | Lets users take screenshots in WhatsApp by disabling the secure text-entry protection. | Built for LiveContainer apps; LiveContainer needs TrollStore, not on iOS 26. | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) |
| TelegramBypassSecureEntry † | Lets users take screenshots in Telegram by disabling the secure text-entry protection. | Built for LiveContainer apps; LiveContainer needs TrollStore, not on iOS 26. | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) |
| MicSpoof † | Replaces WhatsApp microphone audio with a custom audio source. | Built for LiveContainer apps; LiveContainer needs TrollStore, not on iOS 26. | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) |
| CameraSpoof † | Replaces the WhatsApp camera feed with a custom image or video source. | Built for LiveContainer apps; LiveContainer needs TrollStore, not on iOS 26. | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) |
| PitchChanger † | Shifts the microphone pitch during WhatsApp calls. | Built for LiveContainer apps; LiveContainer needs TrollStore, not on iOS 26. | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) |
| CallRecord † | Records WhatsApp call audio. | Built for LiveContainer apps; LiveContainer needs TrollStore, not on iOS 26. | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) |
| CallRecordWav † | Records WhatsApp call audio to WAV files. | Built for LiveContainer apps; LiveContainer needs TrollStore, not on iOS 26. | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) |
| CallRecordExp † | Experimental WhatsApp call recording variant that writes mic and speaker files. | Built for LiveContainer apps; LiveContainer needs TrollStore, not on iOS 26. | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) |
| CallRecordWavExp † | Experimental WAV call recording variant for WhatsApp. | Built for LiveContainer apps; LiveContainer needs TrollStore, not on iOS 26. | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) |
| CallDebug_File † | Logs WhatsApp call audio format details to a file (debug helper). | Built for LiveContainer apps; LiveContainer needs TrollStore, not on iOS 26. | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) |
| CallDebugPlus † | Logs WhatsApp call audio format details to the system log (debug helper). | Built for LiveContainer apps; LiveContainer needs TrollStore, not on iOS 26. | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) |
| WaLogger † | Logs WhatsApp call manager events (debug helper). | Built for LiveContainer apps; LiveContainer needs TrollStore, not on iOS 26. | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) |
| `Messed.dylib` | Purpose not stated. | From a 2024 TrollFools pack for iOS 14-17. Purpose not stated. | [wuaan204](https://github.com/wuaan204/Dylibs-for-TrollFools) |

Total skipped: **85**. Back to [README.md](README.md) for the iOS 26 table (10 likely, 2 unknown).
