# iOS Dylib Catalog

A plain-language list of iOS tweak dylibs that Frank Contreras collected from public GitHub repos. It says what each tweak does, what app or system it targets, and where it came from. No dylib files are stored here. This is a text catalog with links only.

## Read this first

**This page lists only the dylibs that can work on an iOS 26 iPhone with no jailbreak, signed into an IPA with LCSign.** The other 85 rows were moved to [OLDER-IOS.md](OLDER-IOS.md) because TrollStore and TrollFools do not support iOS 26. They were built for iOS 14 to 17, for a rootless jailbreak, for LiveContainer, or for an old app version. None of them are lost: each one has a one-line reason there.

The "likely" rows below are plain dylibs or fixes that only need to be injected into an unsigned IPA and signed with your own certificate. They are not tested on iOS 26. Test one app at a time. A dylib that does not match your iOS version can crash the app.

> I'm here helping the community and would appreciate your help. Venmo me at https://venmo.com/u/Frank-Contreras-80

## How to read the table

- **Dylib**: the file or tweak name. A name with † is source-only: the repo holds source code but no ready-made dylib. A name with ‡ is listed in a repo README; the file is in that repo's GitHub Releases, not in the repo tree.
- **What it does**: one plain sentence, taken from the repo README, its source code, or the tweak's own index page. Where the repo does not say, the entry reads "Purpose not stated".
- **iOS / jailbreak range**: only what the repo states. "Not stated" means the repo gives no range.
- **iOS 26**: every row in [`catalog.json`](catalog.json) has `ios26` (`likely`, `no` or `unknown`) and a short `ios26Reason`. Rows marked `no` are in [OLDER-IOS.md](OLDER-IOS.md).
- Rows marked † are source tweaks, not built dylibs. Rows marked ‡ are README-listed mods whose files are in GitHub Releases.

## Works on iOS 26 (or likely)

These 10 rows are plain dylibs or fixes that only need injection into an unsigned IPA, then signing with your own signer. There is no jailbreak dependency. None are tested on iOS 26, so treat "likely" as "try it on a test app first".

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
| **Privacy and ad blocking** | | | | | |
| `NetworkBlocker(adblocker).dylib` | Blocks connections to known ad and tracking servers. | Any injected app | Not stated | [thanhbinh-ic](https://github.com/thanhbinh-ic/iOS-IPA-Tweaks-Collection), [rifty600](https://github.com/rifty600/dylibs) | Not stated |
| `DisableNetwork.dylib` | Blocks all network connections for the injected app. | Any injected app | Not stated | [thanhbinh-ic](https://github.com/thanhbinh-ic/iOS-IPA-Tweaks-Collection) | Not stated |
| `StopReviews.dylib` | Removes the "Rate this app" review pop-ups. | Any injected app | Not stated | [thanhbinh-ic](https://github.com/thanhbinh-ic/iOS-IPA-Tweaks-Collection), [rifty600](https://github.com/rifty600/dylibs) | Not stated |

Total in this table: **10**.

**Why these are likely:** they are small, generic dylibs built for IPA/sideload injection (not for TrollStore or TrollFools), they do not target a named app version, and they have no jailbreak dependency. Each still needs a test on iOS 26 with LCSign.

## Unknown / needs testing

These 2 rows are generic helpers, but they are source-only (you must build them) and their iOS range is not confirmed. I cannot say if they work on iOS 26 without a build and a test.

| Dylib | What it does | App or system it targets | iOS range | Source repo | Credit | Why unknown |
| --- | --- | --- | --- | --- | --- | --- |
| CloudQuit † | Fixes iOS 16+ crashes in apps that use CloudKit by returning nil from CKContainer. | Apps that use CloudKit | iOS 16+ | [NohamR](https://github.com/NohamR/Tweaks) | NohamR | Generic CloudKit crash fix, but source only, built for iOS 16+ with MobileSubstrate. Not tested on iOS 26. |
| NetworkLogger † | Logs every network request and response from the app to the console for debugging. | Any injected app | Not stated | [NohamR](https://github.com/NohamR/Tweaks) | NohamR | Generic network logger, but source only and iOS range not stated. Needs a build and a test on iOS 26. |

## Skipped on iOS 26

85 rows were moved to [OLDER-IOS.md](OLDER-IOS.md). Reasons in one line: built for TrollFools/TrollStore (iOS 14-17), rootless jailbreak tweak, built for LiveContainer (needs TrollStore), old jailbreak-style `.deb`, or tied to an old app version. Examples: every YouTube, TikTok, Twitter/X, Instagram, Facebook and WeChat++ mod; every NohamR app tweak; every ilian rootless tweak; every LiveContainer tweak.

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

- **iOS 26 is not supported by TrollStore or TrollFools.** TrollStore and TrollFools cover iOS 14.0 to 17.0 only. Everything in [OLDER-IOS.md](OLDER-IOS.md) is skipped for that reason or a related one. The rows that stayed are only "likely"; they are not tested on iOS 26.
- **No source and no releases (cannot be checked).** thanhbinh-ic, rifty600 and wuaan204 ship compiled binaries only. Their READMEs give no version history and no releases. You cannot see what the code does. Treat every binary from these repos as untrusted. This includes the "likely" fixes from thanhbinh-ic and rifty600.
- **Raw zip downloads.** wuaan204 stores loose `.zip` files that hold several dylibs, bundles and frameworks per app. There is no changelog and no license.
- **No license shown.** Only ilian's repo has a license (MIT). The other six repos show no license file, so the authors keep all rights by default. Ask the author before you republish anything.
- **Unknown or thin authorship.** unleashedtechpros-commits has 0 stars, 0 releases, no license and no named author, and it holds code that disables TLS checks and spoofs camera, microphone and permissions. pisknk's README carries a GitAds sponsor link and points to an old repo name (`TrollFools-Mods`) that redirects. No binary is in the pisknk repo tree. wuaan204 has no description and one release with 61 extra assets that were not checked here.
- **Tweaks that patch security checks or bypass protection.** `Sideloadbypass1.org.dylib` (sideload detection; stays in the likely table), `blatantsPatch.dylib` (name and README point to an anti-tamper fix; stays), plus these skipped ones: `hide-dyld`, `BusinessJB`, `CreditAgricoleJB`, `VolkswagenJB`, `SSL`, `DisableScreenCaptureDetection`, `RemoveObserver`, `FindCopyProtected`, `SpoofCloudKit`, `hideiconH5gg-iGameGod.dylib`.
- **Banking and finance apps.** Three tweaks target bank or car apps (Business - La Banque Postale, Ma Banque, Volkswagen). Do not use them on an account you care about. They can break login and may break the app's terms.
- **Recording and spoofing.** The unleashedtechpros source tree includes call recording, microphone and camera spoofing, pitch changing, and location spoofing. These can break the law or app rules where you live. They also risk account bans.
- **Account bans.** Modding TikTok, Instagram, Twitter/X, YouTube, WhatsApp, Telegram, WeChat, Facebook or Grindr can get the account limited or banned. That is the user's risk.
- **"Purpose not stated" rows.** `Messed.dylib`, `RIPass.dylib`, `Faced.dylib`, `YTUHD.dylib`, the three WeChat++ files (`MiYou.dylib`, `WXHelper.dylib`, `xnsp.dylib`) and the iOSGods DA2 `.deb` have no stated purpose in their repos. `adspeed.dylib` is described from strings in the binary because the repo has no text about it. Do not inject a file you cannot identify.
- **"Likely" is not a promise.** The main table says these dylibs could work on iOS 26. It does not say they do. Inject one dylib into a copy of an app, sign it with LCSign, and test it. Keep the original IPA.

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

- Method: shallow clone of each live repo, then read of every README, `index.md`, `control` file and tweak source (`.x`, `.m`). For binary-only zips, the zip index and the dylib strings were read. Nothing was run on a device or on iOS 26.
- How iOS 26 was decided: `likely` = plain dylib or fix for injection into an unsigned IPA, no jailbreak dependency, no named app version. `no` = built for TrollFools/TrollStore (iOS 14-17), rootless jailbreak tweak, LiveContainer tweak, old `.deb`, or built for a named old app version. `unknown` = generic helper, source only, iOS range not confirmed.
- Files with the same name in more than one repo (for example `FilePickerFix.dylib` in thanhbinh-ic and rifty600) share one row, with both repos in the source column.
- Rows marked † are source tweaks, not built dylibs. Rows marked ‡ are README-listed mods whose files are in GitHub Releases.
- `leg45/Coruna-Tweaks-Collection` returned HTTP 404 on 2026-12-28. It was not used.
- Data file: [`catalog.json`](catalog.json) has the same rows and groups, the `ios26` status and reason for every row, plus the left-out list and source list.
