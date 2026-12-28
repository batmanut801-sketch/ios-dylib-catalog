# iOS Dylib Catalog

A plain-language list of iOS tweak dylibs that Frank Contreras collected from public GitHub repos. It says what each tweak does, what app or system it targets, and where it came from. No dylib files are stored here. This is a text catalog with links only.

## Read this first

**Most of these tweaks are made for TikTok, TrollFools or LiveContainer style injection on iOS 14 to 17.** Many of them will not work on an iOS 26 phone. iOS 26 is outside that range, and most of these tweaks are not built or tested for it. Check your iOS version and your injection tool before you download anything. A tweak that does not match your iOS version can crash the app or the phone.

> I'm here helping the community and would appreciate your help. Venmo me at https://venmo.com/u/Frank-Contreras-80

## How to read the table

- **Dylib**: the file or tweak name. A name with † is source-only: the repo holds source code but no ready-made dylib. A name with ‡ is listed in a repo README; the file is in that repo's GitHub Releases, not in the repo tree.
- **What it does**: one plain sentence, taken from the repo README, its source code, or the tweak's own index page. Where the repo does not say, the entry reads "Purpose not stated".
- **iOS / jailbreak range**: only what the repo states. "Not stated" means the repo gives no range. "Build target" means the value comes from the build file.
- **Source repo**: where the file or source lives. Row details for tools are in [`catalog.json`](catalog.json).
- A repo that holds source only has no release. You must build it yourself with Theos or CMake.

## Catalog

| Dylib | What it does | App or system it targets | iOS / jailbreak range | Source repo | Original author / credit |
| --- | --- | --- | --- | --- | --- |
| **Fixes** | | | | | |
| `FilePickerFix.dylib` | Fixes the document/file picker failing to open after tweak injection. | Sideloaded or injected apps | Not stated | [thanhbinh-ic](https://github.com/thanhbinh-ic/iOS-IPA-Tweaks-Collection), [rifty600](https://github.com/rifty600/dylibs) | Not stated |
| `ExtensionFix.dylib` | Fixes app extensions such as widgets and share sheets after tweak injection. | Sideloaded or injected apps | Not stated | [thanhbinh-ic](https://github.com/thanhbinh-ic/iOS-IPA-Tweaks-Collection), [rifty600](https://github.com/rifty600/dylibs) | Not stated |
| `alternativeIPAfix.dylib` | Recommended fix for sideloaded apps that crash on launch after injecting tweaks. | Sideloaded or injected apps | Not stated | [thanhbinh-ic](https://github.com/thanhbinh-ic/iOS-IPA-Tweaks-Collection), [rifty600](https://github.com/rifty600/dylibs) | Not stated |
| `fixipa1.dylib` | Generic stability fix for sideloaded apps after tweak injection; inject together with fixipa2. | Sideloaded or injected apps | Not stated | [thanhbinh-ic](https://github.com/thanhbinh-ic/iOS-IPA-Tweaks-Collection), [rifty600](https://github.com/rifty600/dylibs) | Not stated |
| `fixipa2.dylib` | Second half of the generic IPA crash fix; inject together with fixipa1. | Sideloaded or injected apps | Not stated | [thanhbinh-ic](https://github.com/thanhbinh-ic/iOS-IPA-Tweaks-Collection), [rifty600](https://github.com/rifty600/dylibs) | Not stated |
| `blatantsPatch.dylib` | Fixes crashes in VPN apps, widgets and other apps, per the repo README. | Sideloaded or injected apps | Not stated | [thanhbinh-ic](https://github.com/thanhbinh-ic/iOS-IPA-Tweaks-Collection) | Not stated |
| `Sideloadbypass1.org.dylib` | Bypasses sideload detection in apps that check how they were installed. | Sideloaded or injected apps | Not stated | [thanhbinh-ic](https://github.com/thanhbinh-ic/iOS-IPA-Tweaks-Collection), [rifty600](https://github.com/rifty600/dylibs) | Not stated |
| BGSessionFix † | Redirects background network sessions to normal sessions so apps work in the iOS Simulator. | iOS Simulator apps | iOS 15+ | [NohamR](https://github.com/NohamR/Tweaks) | NohamR |
| CloudQuit † | Fixes iOS 16+ crashes in apps that use CloudKit by returning nil from CKContainer. | Apps that use CloudKit | iOS 16+ | [NohamR](https://github.com/NohamR/Tweaks) | NohamR |
| BusinessJB † | Bypasses jailbreak detection in the Business (La Banque Postale) app. | Business - La Banque Postale, 2.3.000 | iOS 15 (tested on 15.8.6) | [NohamR](https://github.com/NohamR/Tweaks) | NohamR |
| CreditAgricoleJB † | Bypasses jailbreak detection in the Ma Banque (Credit Agricole) app. | Ma Banque (Credit Agricole), 47.0.0 | iOS 15.8.6 | [NohamR](https://github.com/NohamR/Tweaks) | NohamR |
| VolkswagenJB † | Bypasses jailbreak detection in the Volkswagen app. | Volkswagen, 2.72.0 | iOS 16.7.15 | [NohamR](https://github.com/NohamR/Tweaks) | NohamR |
| hide-dyld † | Hides loaded dylib names from apps that check for jailbreak or injected libraries. | Apps with jailbreak detection | iOS 14+ (build target) | [ilian](https://github.com/ilian/ios-tweaks-rootless) | ilian |
| Contacts † | Makes apps see full contacts permission and can supply a fake contact list from a JSON file. | LiveContainer apps | iOS 16+ (build target) | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) | Not stated |
| Telegram † | Fixes Telegram in LiveContainer by downgrading background network sessions and silencing notification entitlement errors. | Telegram | iOS 16+ (build target) | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) | Not stated |
| DisableSiriINPreferences † | Makes apps think Siri is allowed so Telegram, WhatsApp and WeChat can launch without a paid developer account. | Telegram, WhatsApp, WeChat in LiveContainer | iOS 16+ (build target) | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) | Not stated |
| WhatsAppDisableSiriEntitlement † | Same Siri-permission fix for WhatsApp, so it can launch without the Siri entitlement. | WhatsApp | iOS 16+ (build target) | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) | Not stated |
| RemoveObserver † | Blocks UIScreen screen-capture observers that cause problems in Telegram. | Telegram | iOS 16+ (build target) | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) | Not stated |
| **Privacy and ad blocking** | | | | | |
| `NetworkBlocker(adblocker).dylib` | Blocks connections to known ad and tracking servers. | Any injected app | Not stated | [thanhbinh-ic](https://github.com/thanhbinh-ic/iOS-IPA-Tweaks-Collection), [rifty600](https://github.com/rifty600/dylibs) | Not stated |
| `DisableNetwork.dylib` | Blocks all network connections for the injected app. | Any injected app | Not stated | [thanhbinh-ic](https://github.com/thanhbinh-ic/iOS-IPA-Tweaks-Collection) | Not stated |
| `StopReviews.dylib` | Removes the "Rate this app" review pop-ups. | Any injected app | Not stated | [thanhbinh-ic](https://github.com/thanhbinh-ic/iOS-IPA-Tweaks-Collection), [rifty600](https://github.com/rifty600/dylibs) | Not stated |
| `adspeed.dylib` | Ad blocker that targets common ad SDKs (Google Mobile Ads, AppLovin, Snap and Amazon ad classes are named in the binary). | Apps with ads | Not stated | [wuaan204](https://github.com/wuaan204/Dylibs-for-TrollFools) | Not stated |
| `NA.dylib` | Blocks Facebook ads; the binary names itself FacebookNoAds. | Facebook | Not stated | [wuaan204](https://github.com/wuaan204/Dylibs-for-TrollFools) | kiran (FacebookNoAds, from binary path) |
| OqeePlus (iOS) † | Blocks ad setup in the Oqee streaming app. | Oqee (Free TV), 2.40 | iOS | [NohamR](https://github.com/NohamR/Tweaks) | NohamR |
| OqeePlus (tvOS) † | Blocks ad setup in the Oqee streaming app on Apple TV. | Oqee (Free TV), 2.40 | tvOS 18.3 (tested) | [NohamR](https://github.com/NohamR/Tweaks) | NohamR |
| TF1Plus (iOS) † | Blocks ad setup in the TF1+ streaming app. | TF1+, 23.3.1 | iOS 14+ (README table) | [NohamR](https://github.com/NohamR/Tweaks) | NohamR |
| TF1Plus (tvOS) † | Blocks ad setup in the TF1+ streaming app on Apple TV. | TF1+, 11.36.0 | tvOS | [NohamR](https://github.com/NohamR/Tweaks) | NohamR |
| GrindrAds † | Combined ad blocker for Grindr: hides ad views and blocks ad SDK calls. | Grindr | iOS 16+ (build target) | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) | Not stated |
| GrindrAdBlock † | Older combined ad blocker for Grindr; source only, not in the CMake build list. | Grindr | iOS 16+ (build target) | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) | Not stated |
| AppLovin † | Blocks the AppLovin ad SDK in Grindr. | Grindr | iOS 16+ (build target) | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) | Not stated |
| AppLovinMax † | Blocks the AppLovin MAX ad SDK in Grindr. | Grindr | iOS 16+ (build target) | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) | Not stated |
| BidMachine † | Blocks the BidMachine ad SDK in Grindr. | Grindr | iOS 16+ (build target) | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) | Not stated |
| Vungle † | Blocks the Vungle ad SDK in Grindr. | Grindr | iOS 16+ (build target) | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) | Not stated |
| Unity † | Blocks the Unity Ads SDK in Grindr. | Grindr | iOS 16+ (build target) | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) | Not stated |
| SafariPopupBlocker † | Blocks in-app Safari pop-ups and external jumps in Grindr. | Grindr | iOS 16+ (build target) | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) | Not stated |
| adblock † | Blocks Google Mobile Ads from starting in the injected app. | Apps that use Google Mobile Ads | iOS 14+ (build target) | [ilian](https://github.com/ilian/ios-tweaks-rootless) | ilian |
| Skip Ads ‡ | Blocks or skips ads in any app; the README gives the name only. | Any app | iOS 14-17 (TrollStore range) | [pisknk](https://github.com/pisknk/TrollFools-Dylibs) | CyPwn Repo |
| **UI and YouTube tweaks** | | | | | |
| `YTLitePlus.dylib` | YouTube mod with ad blocking, background playback and other improvements. | YouTube | Not stated | [thanhbinh-ic](https://github.com/thanhbinh-ic/iOS-IPA-Tweaks-Collection), [rifty600](https://github.com/rifty600/dylibs) | Not stated |
| `YouPiP.dylib` | Enables YouTube Picture-in-Picture for all users. | YouTube | Not stated | [thanhbinh-ic](https://github.com/thanhbinh-ic/iOS-IPA-Tweaks-Collection), [rifty600](https://github.com/rifty600/dylibs), [wuaan204](https://github.com/wuaan204/Dylibs-for-TrollFools) | Not stated |
| `YouTubeDislikesReturn.dylib` | Brings back the dislike counter on YouTube. | YouTube | Not stated | [thanhbinh-ic](https://github.com/thanhbinh-ic/iOS-IPA-Tweaks-Collection), [rifty600](https://github.com/rifty600/dylibs) | Not stated |
| `iSponsorBlock.dylib` | Skips sponsored segments inside YouTube videos. | YouTube | Not stated | [thanhbinh-ic](https://github.com/thanhbinh-ic/iOS-IPA-Tweaks-Collection), [rifty600](https://github.com/rifty600/dylibs) | Not stated |
| `YTLite.dylib` | YouTube tweak (YTLite); the feature list is not stated in the repo. | YouTube | Not stated | [wuaan204](https://github.com/wuaan204/Dylibs-for-TrollFools) | Not stated |
| `YTUHD.dylib` | YouTube tweak with a UHD settings bundle; purpose is not stated in the repo. | YouTube | Not stated | [wuaan204](https://github.com/wuaan204/Dylibs-for-TrollFools) | Not stated |
| `BHTikTokPlus.dylib` | TikTok mod (BHTikTok Plus) that adds extra features and a settings menu. | TikTok | Not stated | [wuaan204](https://github.com/wuaan204/Dylibs-for-TrollFools), [pisknk](https://github.com/pisknk/TrollFools-Dylibs) | BandarHL |
| `BHTwitter.dylib` | Twitter/X mod (BHTwitter) that adds extra features and a settings menu. | Twitter / X | Not stated | [wuaan204](https://github.com/wuaan204/Dylibs-for-TrollFools) | BandarHL |
| `TwitterNoAds.dylib` | Removes ads in Twitter/X. | Twitter / X | Not stated | [wuaan204](https://github.com/wuaan204/Dylibs-for-TrollFools) | Not stated |
| BHX ‡ | Twitter/X mod (BHX); the README lists the name only. | Twitter / X, 10.56 | iOS 14-17 (TrollStore range) | [pisknk](https://github.com/pisknk/TrollFools-Dylibs) | BandarHL |
| `Rocket.dylib` | Rocket for Instagram: blocks ads and adds extra Instagram features. | Instagram | Not stated | [wuaan204](https://github.com/wuaan204/Dylibs-for-TrollFools) | Not stated |
| `RIPass.dylib` | Purpose not stated. | Not stated | Not stated | [wuaan204](https://github.com/wuaan204/Dylibs-for-TrollFools) | Not stated |
| Regram ‡ | Instagram mod (Regram); the README gives the name only. | Instagram, 345.3.3 | iOS 14-17 (TrollStore range) | [pisknk](https://github.com/pisknk/TrollFools-Dylibs) | CyPwn Repo |
| uYouPlus ‡ | YouTube mod (uYouPlus) with ad blocking and extra playback features. | YouTube, 19.34.2 | iOS 14-17 (TrollStore range) | [pisknk](https://github.com/pisknk/TrollFools-Dylibs) | qnblackcat |
| `Wolf.dylib` | Facebook mod known as "Facebook Wolf"; features are not stated in the repo. | Facebook | Not stated | [wuaan204](https://github.com/wuaan204/Dylibs-for-TrollFools), [pisknk](https://github.com/pisknk/TrollFools-Dylibs) | CyPwn Repo (credit in pisknk README) |
| `Faced.dylib` | Purpose not stated. | Not stated | Not stated | [wuaan204](https://github.com/wuaan204/Dylibs-for-TrollFools) | Not stated |
| `ActionBarReborn.dylib` | Adds Undo, Select and Paste buttons to the keyboard in injected apps. | Any injected app | Not stated | [wuaan204](https://github.com/wuaan204/Dylibs-for-TrollFools) | Not stated in repo; shared by Hung Anhh on the Trollstore VN channel |
| `MiYou.dylib` | Part of the WeChat++ mod package (Wechat++.zip); purpose not stated. | WeChat | Not stated | [wuaan204](https://github.com/wuaan204/Dylibs-for-TrollFools) | Not stated |
| `WXHelper.dylib` | WeChat++ helper component (Wechat++.zip); purpose not stated. | WeChat | Not stated | [wuaan204](https://github.com/wuaan204/Dylibs-for-TrollFools) | Not stated |
| `xnsp.dylib` | WeChat++ helper/settings piece; its code mentions video download and ad toggles, but the repo does not state its purpose. | WeChat | Not stated | [wuaan204](https://github.com/wuaan204/Dylibs-for-TrollFools) | Not stated |
| **Modding and game tools** | | | | | |
| `MaxCheat_v2.7.57.deb` | Memory scanner and game editor in the style of Cheat Engine. | Any game or app | Not stated | [thanhbinh-ic](https://github.com/thanhbinh-ic/iOS-IPA-Tweaks-Collection) | MaxCheat (vql.vn, linked in repo README) |
| `com.ios.libtool_1.0.3_iphoneos-arm.deb` | LibTool for Unity: finds hidden values and offsets in Unity games and dumps them. | Unity games | Not stated | [thanhbinh-ic](https://github.com/thanhbinh-ic/iOS-IPA-Tweaks-Collection) | iOSGods (linked in repo README) |
| `com.test.h5gg_0.0.1_iphoneos-arm.deb` | H5GG mod engine: memory editing with JavaScript APIs and an HTML5 UI. | Any game or app | Not stated | [thanhbinh-ic](https://github.com/thanhbinh-ic/iOS-IPA-Tweaks-Collection) | H5GG project |
| `hideiconH5gg-iGameGod.dylib` | Hides the floating on-screen icons of H5GG and iGameGod. | H5GG and iGameGod | Not stated | [thanhbinh-ic](https://github.com/thanhbinh-ic/iOS-IPA-Tweaks-Collection) | Not stated |
| `iOS Gods Popup Gone.dylib` | Removes the iOSGods login and social pop-ups shown when opening modded games. | iOSGods game mods | Not stated | [thanhbinh-ic](https://github.com/thanhbinh-ic/iOS-IPA-Tweaks-Collection), [rifty600](https://github.com/rifty600/dylibs) | Not stated |
| `iOSGods.com.DA2_5.3.4+iOSGods.com_iphoneos-arm.deb` | Game mod package from iOSGods (DA2); the purpose and game are not stated in the repo. | Not stated | Not stated | [thanhbinh-ic](https://github.com/thanhbinh-ic/iOS-IPA-Tweaks-Collection), [rifty600](https://github.com/rifty600/dylibs) | iOSGods (from file name) |
| HatchDragons † | Changes HatchDragons game requests so spending currency adds it instead, and logs game network calls. | HatchDragons, 1.2.1 | iOS 18.3 (tested) | [NohamR](https://github.com/NohamR/Tweaks) | NohamR |
| `TikTok TipTip.dylib` | H5GG mod engine build by tiptip (floating menu, script loader, memory tools), named for TikTok. | Any app (mod engine) | Not stated | [wuaan204](https://github.com/wuaan204/Dylibs-for-TrollFools) | tiptip / H5GG (paths and UI in the binary) |
| **Automation** | | | | | |
| `xyz.cypwn.autorc_2.4.1_iphoneos-arm64.deb` | AutoRC: automation scripts and configs from CyPwn, per the README. | Not stated | Not stated | [thanhbinh-ic](https://github.com/thanhbinh-ic/iOS-IPA-Tweaks-Collection), [rifty600](https://github.com/rifty600/dylibs) | CyPwn (package name) |
| `zxautorc.deb` | AutoRC automation scripts and configs, per the README. | Not stated | Not stated | [thanhbinh-ic](https://github.com/thanhbinh-ic/iOS-IPA-Tweaks-Collection), [rifty600](https://github.com/rifty600/dylibs) | CyPwn (per README) |
| Autoclicker ‡ | Auto-clicker for any app; the README gives the name only. | Any app | iOS 14-17 (TrollStore range) | [pisknk](https://github.com/pisknk/TrollFools-Dylibs) | CyPwn Repo |
| NetworkLoader † | Lets tweaks be sent to a LiveContainer app over a local network socket and loaded at runtime. | LiveContainer apps | iOS 16+ (build target) | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) | Not stated |
| **Other** | | | | | |
| NetworkLogger † | Logs every network request and response from the app to the console for debugging. | Any injected app | Not stated | [NohamR](https://github.com/NohamR/Tweaks) | NohamR |
| CanardDumper † | Dumps PDFs opened in the Le Canard Enchainee app to Documents/CanardDumps for research. | Le Canard Enchainee | Not stated | [NohamR](https://github.com/NohamR/Tweaks) | NohamR |
| RMHook † | Lets the reMarkable app connect to a self-hosted rmfakecloud server. | reMarkable | Not stated | [NohamR](https://github.com/NohamR/Tweaks) | NohamR (source in NohamR/RMHook-iOS) |
| VTableExplorer † | Lists loaded Objective-C/Swift classes and vtable details at runtime (developer inspection tool). | Any injected app | iOS 16+ (build target) | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) | Not stated |
| FlexDispatcher † | Opens the Flex debugger window after the app starts (needs Flex injected). | Any injected app | iOS 16+ (build target) | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) | Not stated |
| flex † | FLEX, an in-app debugging and view-inspection library, built as flex.dylib. | Any injected app | iOS 14+ (build target) | [ilian](https://github.com/ilian/ios-tweaks-rootless) | FLEXTool/FLEX |
| flex-launcher † | Opens the FLEX explorer window 1.5 seconds after the app starts. | Any injected app | iOS 14+ (build target) | [ilian](https://github.com/ilian/ios-tweaks-rootless) | ilian (uses FLEX) |
| DisableScreenCaptureDetection † | Stops apps from detecting screenshots or screen recording. | Any injected app | iOS 16+ (build target) | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) | Not stated |
| SpoofCloudKit † | Mocks CloudKit answers so new Telegram accounts can be created. | Telegram | iOS 16+ (build target) | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) | Not stated |
| LocationSpoof † | Spoofs GPS location, locale, timezone and phone country from a text file. | Any injected app | iOS 16+ (build target) | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) | Not stated |
| Force-iPad † | Makes apps think the device is an iPad. | Any injected app | iOS 16+ (build target) | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) | Not stated |
| Force-iPhone † | Makes apps think the device is an iPhone. | Any injected app | iOS 16+ (build target) | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) | Not stated |
| SSL † | Disables TLS certificate checks in Grindr for traffic inspection; source only, not in the CMake build list. | Grindr | iOS 16+ (build target) | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) | Not stated |
| FindCopyProtected † | Disables copy-protection and "secret media" flags in Telegram so protected messages can be copied or saved. | Telegram | iOS 16+ (build target) | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) | Not stated |
| WebRecorder † | Logs the URLs WeChat opens in its in-app browser. | WeChat | iOS 16+ (build target) | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) | Not stated |
| WhatsAppBypassSecureEntry † | Lets users take screenshots in WhatsApp by disabling the secure text-entry protection. | WhatsApp | iOS 16+ (build target) | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) | Not stated |
| TelegramBypassSecureEntry † | Lets users take screenshots in Telegram by disabling the secure text-entry protection. | Telegram | iOS 16+ (build target) | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) | Not stated |
| MicSpoof † | Replaces WhatsApp microphone audio with a custom audio source. | WhatsApp | iOS 16+ (build target) | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) | Not stated |
| CameraSpoof † | Replaces the WhatsApp camera feed with a custom image or video source. | WhatsApp | iOS 16+ (build target) | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) | Not stated |
| PitchChanger † | Shifts the microphone pitch during WhatsApp calls. | WhatsApp | iOS 16+ (build target) | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) | Not stated |
| CallRecord † | Records WhatsApp call audio. | WhatsApp | iOS 16+ (build target) | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) | Not stated |
| CallRecordWav † | Records WhatsApp call audio to WAV files. | WhatsApp | iOS 16+ (build target) | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) | Not stated |
| CallRecordExp † | Experimental WhatsApp call recording variant that writes mic and speaker files. | WhatsApp | iOS 16+ (build target) | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) | Not stated |
| CallRecordWavExp † | Experimental WAV call recording variant for WhatsApp. | WhatsApp | iOS 16+ (build target) | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) | Not stated |
| CallDebug_File † | Logs WhatsApp call audio format details to a file (debug helper). | WhatsApp | iOS 16+ (build target) | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) | Not stated |
| CallDebugPlus † | Logs WhatsApp call audio format details to the system log (debug helper). | WhatsApp | iOS 16+ (build target) | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) | Not stated |
| WaLogger † | Logs WhatsApp call manager events (debug helper). | WhatsApp | iOS 16+ (build target) | [unleashedtechpros](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) | Not stated |
| `Messed.dylib` | Purpose not stated. | Not stated | Not stated | [wuaan204](https://github.com/wuaan204/Dylibs-for-TrollFools) | Not stated |

Total rows: **97**.

## Left out on purpose

These tweaks crack in-app purchases, unlock paid apps or paid features, or bypass subscriptions. They are listed by name only, with their source repos, and are not described further. This catalog gives no instructions for them and links to no copy of them.

| Name | Source repo | Why it is left out |
| --- | --- | --- |
| `SatellaJailed.dylib` | [thanhbinh-ic](https://github.com/thanhbinh-ic/iOS-IPA-Tweaks-Collection), [rifty600](https://github.com/rifty600/dylibs) | In-app purchase bypass |
| `SatellaJailed(prettynewversion).dylib` | [thanhbinh-ic](https://github.com/thanhbinh-ic/iOS-IPA-Tweaks-Collection), [rifty600](https://github.com/rifty600/dylibs) | In-app purchase bypass |
| `iAPCracker.deb` | [thanhbinh-ic](https://github.com/thanhbinh-ic/iOS-IPA-Tweaks-Collection), [rifty600](https://github.com/rifty600/dylibs) | In-app purchase bypass |
| `CytusIIUnlock.dylib` | [thanhbinh-ic](https://github.com/thanhbinh-ic/iOS-IPA-Tweaks-Collection) | Unlocks the full paid app |
| `GPXViewer2 Unlock` | [NohamR](https://github.com/NohamR/Tweaks) | Unlocks in-app purchases and an easter egg |
| `GoodnotesPro` | [NohamR](https://github.com/NohamR/Tweaks) | Unlocks GoodNotes Pro subscription features |
| `Infuse (iOS)` | [NohamR](https://github.com/NohamR/Tweaks) | Unlocks Infuse Pro |
| `Infuse (tvOS)` | [NohamR](https://github.com/NohamR/Tweaks) | Unlocks Infuse Pro |
| `ServerCatPremium` | [NohamR](https://github.com/NohamR/Tweaks) | Unlocks ServerCat premium features |
| `TextasticPro` | [NohamR](https://github.com/NohamR/Tweaks) | Unlocks Textastic premium features |
| `B612VIP.dylib` | [wuaan204](https://github.com/wuaan204/Dylibs-for-TrollFools) | VIP unlock |
| `BeautyPlus.dylib (BeautyPlus_vip.zip)` | [wuaan204](https://github.com/wuaan204/Dylibs-for-TrollFools) | VIP unlock |
| `EeveeSpotify.dylib (EeveeSpotify.zip)` | [wuaan204](https://github.com/wuaan204/Dylibs-for-TrollFools) | Spotify Premium unlock |
| `Lightroom.dylib` | [wuaan204](https://github.com/wuaan204/Dylibs-for-TrollFools) | Unlocks paid Lightroom features |
| `Locketgold.dylib (Locket_Gold.zip)` | [wuaan204](https://github.com/wuaan204/Dylibs-for-TrollFools) | Gold unlock |
| `Nicegram.dylib` | [wuaan204](https://github.com/wuaan204/Dylibs-for-TrollFools) | Spoofs Nicegram premium subscription |
| `PicsArt_Gold.dylib` | [wuaan204](https://github.com/wuaan204/Dylibs-for-TrollFools) | Gold subscription unlock |
| `PicsArt.dylib (SnapEdit+Picsart_dylib.zip)` | [wuaan204](https://github.com/wuaan204/Dylibs-for-TrollFools) | Subscription unlock |
| `SnapEditPatch.dylib (SnapEdit+Picsart_dylib.zip)` | [wuaan204](https://github.com/wuaan204/Dylibs-for-TrollFools) | Premium unlock |
| `Surge_pro.dylib (Surge5_pro.zip)` | [wuaan204](https://github.com/wuaan204/Dylibs-for-TrollFools) | Pro unlock |
| `TrueCaller Premium.dylib` | [wuaan204](https://github.com/wuaan204/Dylibs-for-TrollFools) | Premium subscription spoof |
| `XingTu_Vip.dylib (XingTu_Vip.zip)` | [wuaan204](https://github.com/wuaan204/Dylibs-for-TrollFools) | VIP unlock |
| `YTMusicUltimate.dylib (YTMusic_Premium.zip)` | [wuaan204](https://github.com/wuaan204/Dylibs-for-TrollFools) | YouTube Music Premium unlock |

The pisknk v3 release (not listed in its README) also holds these assets that look like paid-feature unlocks and were left out: B612.dylib, BeautyPlus.dylib, CamScanner.dylib, DazzCamera.dylib, Eevee.Spotify.zip, InShot.dylib, OldRoll.dylib, PicsArt.dylib, TeraBoxPremium.dylib, TrueCaller.dylib, WriteNow.dylib, WriteNowLite_1.7.5.tipa. Source: pisknk/TrollFools-Dylibs Releases.

## Warnings

- **Old delivery method.** TrollStore and TrollFools cover iOS 14.0 to 17.0 only. Most dylibs here are for that range. They are not built or tested for iOS 26. Unknown dylibs are made for that same range unless their row says otherwise.
- **No source and no releases (cannot be checked).** thanhbinh-ic, rifty600 and wuaan204 ship compiled binaries only. Their READMEs give no version history and no releases. You cannot see what the code does. Treat every binary from these repos as untrusted.
- **Raw zip downloads.** wuaan204 stores loose `.zip` files that hold several dylibs, bundles and frameworks per app. Some zips mix several apps in one file. There is no changelog and no license.
- **No license shown.** Only ilian's repo has a license (MIT). The other six repos show no license file, so the authors keep all rights by default. Ask the author before you republish anything.
- **Unknown or thin authorship.** unleashedtechpros-commits has 0 stars, 0 releases, no license and no named author, and it holds code that disables TLS checks and spoofs camera, microphone and permissions. pisknk's README carries a GitAds sponsor link and points to an old repo name (`TrollFools-Mods`) that redirects. No binary is in the pisknk repo tree. wuaan204 has no description and one release with 61 extra assets that were not checked here.
- **Tweaks that patch security checks or bypass protection.** These change how an app checks its environment or protects content: `Sideloadbypass1.org.dylib` (sideload detection), `blatantsPatch.dylib` (name and README point to an anti-tamper fix), `hide-dyld` (hides loaded dylibs from jailbreak checks), `BusinessJB`, `CreditAgricoleJB`, `VolkswagenJB` (bank and car app jailbreak checks), `SSL` (disables TLS certificate checks in Grindr), `DisableScreenCaptureDetection` and `RemoveObserver` (stop screenshot detection), `FindCopyProtected` (removes Telegram copy protection), `SpoofCloudKit` (mocks CloudKit for Telegram sign-up), `hideiconH5gg-iGameGod.dylib` (hides mod-menu icons).
- **Banking and finance apps.** Three tweaks target bank or car apps (Business - La Banque Postale, Ma Banque, Volkswagen). Do not use them on an account you care about. They can break login and may break the app's terms.
- **Recordings and spoofing.** The unleashedtechpros source tree includes call recording, microphone and camera spoofing, pitch changing, and location spoofing. These can break the law or app rules where you live. They also risk account bans.
- **Account bans.** Modding TikTok, Instagram, Twitter/X, YouTube, WhatsApp, Telegram, WeChat, Facebook or Grindr can get the account limited or banned. That is the user's risk.
- **"Purpose not stated" rows.** `Messed.dylib`, `RIPass.dylib`, `Faced.dylib`, `YTUHD.dylib`, the three WeChat++ files (`MiYou.dylib`, `WXHelper.dylib`, `xnsp.dylib`) and the iOSGods DA2 `.deb` have no stated purpose in their repos. `adspeed.dylib` is described from strings in the binary because the repo has no text about it. Do not inject a file you cannot identify.
- **Missing dylibs inside zips.** `Rocket_Instagram.zip` holds `Rocket.dylib` and `RIPass.dylib`. `Wolf 2.1.zip` holds `Wolf.dylib`, `Faced.dylib` and `NA.dylib`. `YouTube插件@巨魔商店.zip` holds `YTLite.dylib`, `YouPiP.dylib` and `YTUHD.dylib`. `SnapEdit+Picsart_dylib.zip` and other VIP zips are left out.

## Sources

Each repo below is a public GitHub repo. All were checked live on 2026-12-28. License and status come from the GitHub API and the repo files.

| Repo | License | Status | What it holds |
| --- | --- | --- | --- |
| [thanhbinh-ic/iOS-IPA-Tweaks-Collection](https://github.com/thanhbinh-ic/iOS-IPA-Tweaks-Collection) | None shown | Exists | Binary collection (.dylib, .deb) grouped in folders, with README descriptions. No source code, no releases. |
| [rifty600/dylibs](https://github.com/rifty600/dylibs) | None shown | Exists | Loose binary files at repo root. README says only "some dylibs might not work". No source code, no releases. |
| [unleashedtechpros-commits/iOS-App-Dylib-Patches](https://github.com/unleashedtechpros-commits/iOS-App-Dylib-Patches) | None shown | Exists | Source code only (Objective-C tweaks for LiveContainer apps). No built dylibs, no releases, 0 stars. |
| [NohamR/Tweaks](https://github.com/NohamR/Tweaks) | None shown | Exists | Theos source code for iOS and tvOS tweaks, injected with cyan. 13 releases. Each tweak has its own index.md. |
| [ilian/ios-tweaks-rootless](https://github.com/ilian/ios-tweaks-rootless) | MIT | Exists | Source code for 4 rootless tweaks. No releases. |
| [wuaan204/Dylibs-for-TrollFools](https://github.com/wuaan204/Dylibs-for-TrollFools) | None shown | Exists | Mixed .dylib files and .zip packages for TrollFools. README has one line only. One release (tag dylibs-trollfools) with 61 extra assets not in the repo tree and not cataloged here. |
| [pisknk/TrollFools-Dylibs](https://github.com/pisknk/TrollFools-Dylibs) | None shown | Exists | README only; no binary files in the repo tree. Mods are in 3 GitHub Releases. Row for each mod named in the README. |
| [leg45/Coruna-Tweaks-Collection](https://github.com/leg45/Coruna-Tweaks-Collection) | Unknown | Gone (HTTP 404 on 2026-12-28) | Checked live; repo not found. Nothing cataloged from it. |

## Attribution

All credit goes to the original tweak authors and the people who shared them. This repo only describes them. Credits seen in the repos:

- **BandarHL**: BHTikTokPlus, BHTwitter and BHX (pisknk README credits BHTikTok Plus and BHX to BandarHL).
- **CyPwn Repo** (ipa.cypwn.xyz): Autoclicker, Facebook Wolf, Regram and Skip Ads, per the pisknk README. The CyPwn AutoRC `.deb` files come from the same source (package name).
- **qnblackcat**: uYouPlus (pisknk README).
- **NohamR**: every tweak in NohamR/Tweaks. RMHook points to [NohamR/RMHook-iOS](https://github.com/NohamR/RMHook-iOS) and uses [ddvk/rmfakecloud](https://github.com/ddvk/rmfakecloud). GoodnotesPro (left out) is a port of [c22dev/badnotes](https://github.com/c22dev/badnotes).
- **ilian**: adblock, flex, flex-launcher and hide-dyld. The `flex` target builds [FLEXTool/FLEX](https://github.com/FLEXTool/FLEX); `hide-dyld` uses [facebook/fishhook](https://github.com/facebook/fishhook) and names [IOSSecuritySuite](https://github.com/securing/IOSSecuritySuite) as the check it answers.
- **unleashedtechpros-commits**: the iOS-App-Dylib-Patches source tweaks. No author name is given in the repo. The build uses [facebook/fishhook](https://github.com/facebook/fishhook), [jmpews/Dobby](https://github.com/jmpews/Dobby) and [LiveContainer](https://github.com/LiveContainer/LiveContainer).
- **H5GG project** ([H5GG/H5GG](https://github.com/H5GG/H5GG)): the H5GG `.deb` in thanhbinh-ic's repo. The `TikTok 👑TipTip.dylib` file is an H5GG build by tiptip (paths in the binary).
- **MaxCheat** (vql.vn) and **iOSGods** (iosgods.com): modding tools and game mods in thanhbinh-ic's repo, per its README.
- **tiptip**: the TikTok TipTip H5GG build. **kiran**: FacebookNoAds (`NA.dylib`), from the build path inside the binary. **Hung Anhh** (Trollstore VN Telegram channel): ActionBarReborn, per the channel post that shared it.
- **thanhbinh-ic**, **rifty600**, **wuaan204**, **pisknk**: the collectors who shared the files. Their repos give no author names for many dylibs.
- **Lessica** ([TrollFools](https://github.com/Lessica/TrollFools)) and **opa334** ([TrollStore](https://github.com/opa334/TrollStore)): the injection and signing tools these mods depend on.

## Notes

- Method: shallow clone of each live repo, then read of every README, `index.md`, `control` file and tweak source (`.x`, `.m`). For binary-only zips, the zip index and the dylib strings were read. Nothing was run on a device.
- Files with the same name in more than one repo (for example `FilePickerFix.dylib` in thanhbinh-ic and rifty600) share one row, with both repos in the source column.
- Rows marked † are source tweaks, not built dylibs. Rows marked ‡ are README-listed mods whose files are in GitHub Releases.
- `leg45/Coruna-Tweaks-Collection` returned HTTP 404 on 2026-12-28. It was not used.
- Data file: [`catalog.json`](catalog.json) has the same rows and groups, plus the left-out list and source list.
