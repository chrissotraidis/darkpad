# DarkPad

<p align="center">
  <img src="app/ios/icon/AppIcon1024.png" width="128" height="128" alt="DarkPad app icon: a faceted capital D with four chevrons">
</p>

<p align="center">
  <img alt="iOS and iPadOS 15+" src="https://img.shields.io/badge/iOS%20%2F%20iPadOS-15%2B-0A84FF?logo=apple">
  <img alt="Apple Silicon macOS 12+ experimental" src="https://img.shields.io/badge/macOS-12%2B%20experimental-8E8E93?logo=apple">
  <img alt="ANGLE to Metal renderer" src="https://img.shields.io/badge/renderer-ANGLE%20%E2%86%92%20Metal-5E5CE6">
  <img alt="Native decompiled game code" src="https://img.shields.io/badge/game%20code-native%20decompilation-FF9F0A">
  <img alt="Dab's Mod 3.15.1" src="https://img.shields.io/badge/Dab%27s%20Mod-3.15.1-FF9F0A">
  <img alt="Preview" src="https://img.shields.io/badge/status-preview-FFD60A">
  <img alt="Game data not included" src="https://img.shields.io/badge/game%20data-not%20included-FF453A">
  <a href="https://github.com/chrissotraidis/padmint"><img alt="Build DarkPad with PadMint" src="https://img.shields.io/badge/PadMint-build%20your%20own-3EB489"></a>
  <a href="https://discord.gg/xwHfUD2bxW"><img alt="Join the Discord community" src="https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&amp;logoColor=white"></a>
</p>

**Perfect Dark on iPhone, iPad and Apple Silicon Mac, as a native ARM64 app.**
DarkPad brings touch controls, controller support, a native settings menu,
optional HD artwork and personal builds through
[PadMint](https://github.com/chrissotraidis/padmint) to Perfect Dark. Campaign
missions, Combat Simulator bots and optional GoldenEye levels run without an
emulator or JIT. Supply your own ROM.

DarkPad builds on the [Perfect Dark decompilation](https://github.com/n64decomp/perfect_dark),
the [Perfect Dark PC port](https://github.com/perfect-dark-pc-port/perfect_dark)
and [Dab's Mod](https://github.com/DabDavis/perfect-dark-dabs-mod) **v3.15.1**,
which adds character customization, Ghost Trials, Randomizer and netplay. The
Apple shell derives from rebelancap's
[perfect-dark-ios](https://github.com/rebelancap/perfect-dark-ios), including
its 1.0.4 online fixes, and [GoldenPad](https://github.com/chrissotraidis/goldenpad)
provided the controls and menu reference. OpenGL ES rendering reaches Metal
through ANGLE, and the iPhone, iPad and Mac Catalyst builds share one interface
and its settings.

> [!IMPORTANT]
> **Build your own copy on an Apple Silicon Mac.** DarkPad releases contain a
> PadMint recipe and checksums, with source available in the repository. No
> prebuilt app or game data is distributed. Supply your own **Perfect Dark
> (USA) Rev 1 / v1.1** ROM after installing the app.

> [!NOTE]
> **AI disclosure:** DarkPad uses substantial AI assistance for code, tests,
> documentation, debugging and maintenance. There is no audited percentage of
> AI-generated code. Build, test and device-acceptance records state what has
> actually been checked. This describes DarkPad's workflow, not the authorship
> of its upstream projects.

## Get DarkPad

You need:

- An **Apple Silicon Mac**, full **Xcode with the iOS platform**, and Homebrew.
- At least **30 GB free after installing the tools** for the first build.
- Your own **Perfect Dark (USA) Rev 1 / v1.1** ROM as `.z64`, `.v64` or
  `.n64`. PAL, Japanese and USA v1.0 are recognized but refused. See
  [supported game](docs/PLAYER-GUIDE.md#supported-game).
- For iOS: an iPhone or iPad on **iOS/iPadOS 15 or newer**, and a way to sign
  and install a personal IPA, such as AltStore Classic, SideStore, Sideloadly or Xcode.

Use **PadMint 0.5.23 or newer**. Older downloads do not include DarkPad.
Extract the new ZIP and open the launcher in that new folder to update.

1. Install the build tools once: `brew install cmake ninja xcodegen`.
2. Download [PadMint](https://github.com/chrissotraidis/padmint/releases/latest),
   unzip it and open `PadMint.command`.
3. Choose **DarkPad → iPhone / iPad → Make my copy**. Keep the Mac awake and
   connected while it downloads dependencies and builds your personal IPA. The
   first build downloads more than 10 GB of ANGLE sources and dependencies and
   can take an hour or longer. Later builds reuse downloads.
4. Sign and install the resulting IPA with your sideloading tool.
5. Open DarkPad and choose your ROM in Files. Create or select an agent file,
   then choose **Solo Missions** to start.

No game file is needed during compilation. The importer copies your ROM into the
app's storage and leaves the original file unchanged.

**Updating iOS:** install over your existing app with the same signing setup to
preserve its data. Deleting DarkPad removes its saves, settings and imported
content, so back up first if an uninstall is unavoidable.

**No Mac? (experimental)** With PadMint 0.5.27 or newer, GitHub's Mac can build
DarkPad for iPhone/iPad from Windows, Linux or any browser. It needs a
**private** copy of PadMint (a public fork can't run this personal build) and
uses your account's Actions allowance. Follow PadMint's
[private GitHub build steps](https://github.com/chrissotraidis/padmint#darkpad-private-github-build),
then add your own ROM inside DarkPad. A clean hosted build passed, but installing
and playing that build still need testing.

**Mac app (experimental):** the recipe includes a Mac Catalyst target for macOS
12 or newer, but PadMint offers iPhone/iPad only. Build the Mac app from source
with `scripts/build-personal-macos.sh`. See the [Mac guide](docs/MACOS.md).

Controls, the ••• menu, the Perfect Menu, artwork, GoldenEye and multiplayer are
in the [player guide](docs/PLAYER-GUIDE.md).

## Current status

**DarkPad 0.1.2 is an early preview.** It fixes playing on a TV or monitor
connected to an iPad. In November 2026 it was installed over the previous build
with saves kept, opened from PadMint and played on an iPad Pro connected to a
1280×720 TV with a controller. The previous engine was played on an iPad Pro
with an Xbox controller.

| Platform or route | Status |
|---|---|
| iPhone / iPad, iOS 15+ | Personal unsigned IPA built on an Apple Silicon Mac with PadMint 0.5.23 or newer |
| Apple Silicon Mac, macOS 12+ | Experimental Mac Catalyst app from source. [Validation status](docs/MACOS.md#validation-status) |
| No Mac: GitHub's Mac, from Windows, Linux or a browser | Experimental, with PadMint 0.5.27 or newer |
| Local Windows / Linux builds, Android, Apple TV, Vision Pro | Not offered |
| App Store, TestFlight, prebuilt apps | Not offered |

Simulator checks cover saved games, Carrington Institute, GoldenEye's Dam, bot
matches and desktop netplay. Full campaign coverage, iPhone touch play,
sustained performance, heat and battery use, physical gyro aiming and
real-device netplay remain open. Frame rates above 60 Hz are experimental, and
Xbox 360 artwork, Goldfinger 64 and Tomorrow Never Dies 64 are unverified in
DarkPad.

See the [acceptance record](docs/acceptance.md), the
[network test record](docs/network-integration.md) and the
[release notes](docs/releases/).

## Frequently asked questions

<details>
<summary><strong>Is DarkPad an emulator or a streaming app?</strong></summary>

No. It compiles the decompiled game code into a native app. It does not need a
JIT or a connection to your Mac while playing.

</details>

<details>
<summary><strong>Where is the IPA download?</strong></summary>

DarkPad distributes source, a PadMint recipe and checksums. Build your own IPA
on a Mac using [the steps above](#get-darkpad).

</details>

<details>
<summary><strong>Can I play without optional packs?</strong></summary>

Yes. Your supported Perfect Dark ROM is enough. HD artwork and GoldenEye content
are optional, separately supplied additions. See
[graphics and add-ons](docs/PLAYER-GUIDE.md#graphics-and-add-ons).

</details>

<details>
<summary><strong>Does online play work?</strong></summary>

**Online Game** uses Dab's Mod v3.15.1's protocol 33 for lobbies, Direct Connect
and chat. DarkPad in the Simulator has hosted and joined desktop Dab's Mod with
touch look working. Internet lobbies, completed co-op missions and multiplayer
between physical devices remain unverified. LAN room discovery needs an Apple
entitlement that ordinary builds do not request, so use **Direct Connect** with
the host's address. See the [multiplayer guide](docs/PLAYER-GUIDE.md#multiplayer).

</details>

<details>
<summary><strong>Does everything work?</strong></summary>

This is an early preview. Full campaign coverage, iPhone touch play, sustained
performance, heat and battery use, physical gyro aiming and real-device netplay
remain open. Current-engine iPad gameplay also awaits hands-on confirmation.

</details>

## Report a problem

Use **••• → Help & Feedback → Report a Problem…** to prepare a diagnostic log and
open an issue. You can review the log before sharing, and nothing uploads
automatically. Include your device, OS version, DarkPad build (from **About
DarkPad**) and the steps to reproduce the problem.
[Open an issue](https://github.com/chrissotraidis/darkpad/issues) or check
[troubleshooting](docs/PLAYER-GUIDE.md#if-it-does-not-work) first. Report
security issues as described in [Security](SECURITY.md).

Never attach ROMs, extracted assets, saves or signing files.

## Build and contribute

```sh
brew install cmake ninja xcodegen
scripts/build-personal-ipa.sh ~/Downloads/DarkPad.ipa
scripts/build-personal-macos.sh ~/Downloads/DarkPad-Mac.zip
```

The first command builds the same personal unsigned IPA as PadMint, and the
second builds the Mac app (CMake 3.31 or newer). Engine patches live in
[`overlay/patches/`](overlay/patches/), and dependencies are pinned in
`UPSTREAM_PIN` and `dependencies/pins.env`.

[Build instructions](docs/BUILDING.md) · [Mac guide](docs/MACOS.md) ·
[Contributing](CONTRIBUTING.md) · [Release checklist](docs/RELEASE-CHECKLIST.md) ·
[Engineering history](PROGRESS.md)

## Community and support

[Join the Discord](https://discord.gg/xwHfUD2bxW) for help and news, or
[open an issue](https://github.com/chrissotraidis/darkpad/issues) with your
device, its OS version and the steps that led to the problem.

## License

The Apple shell is MIT-licensed. Each upstream component retains its own terms.
See [LICENSE](LICENSE) for the full notices and [art provenance](docs/ART.md)
for DarkPad's original app icon. SDL2, curl and ANGLE supply platform, network
and rendering support.

## Legal

DarkPad is an unofficial project and is not affiliated with or endorsed by
Rare, Microsoft, Nintendo or 4J Studios. Perfect Dark and related names,
characters and game content belong to their respective owners.

No ROM, extracted game assets, saves, signing identity or provisioning profile
is included in this repository or its release downloads.
