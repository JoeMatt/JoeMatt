<h1 align="center">Joseph Mattiello</h1>
<p align="center">
  <strong><a href="https://joemattiello.dev/#experience">Engineering leader</a> · <a href="https://joemattiello.dev/#skills">Mobile architecture and systems engineering</a> · <a href="https://joemattiello.dev/ai/">AI/LLM tooling</a></strong><br>
  NYC · <a href="https://joemattiello.dev/#experience">18+ years in mobile and enterprise POSIX/Unix systems</a> · <a href="#us-patents">3 US patents in ML/AI</a>
</p>

<p align="center">
  <strong><a href="mailto:mail@joemattiello.com">Hiring? Get in touch</a> · <a href="https://github.com/JoeMatt">Follow on GitHub</a></strong><br>
  <a href="#other-engineering-work">Systems projects</a> · <a href="https://joemattiello.dev/#impact">Case studies</a> · <a href="#open-source-highlights">Open source</a> · <a href="#press--recognition">Press</a> · <a href="https://www.linkedin.com/in/joemattiello/">LinkedIn</a> · <a href="https://joemattiello.dev/consulting/">Consulting</a>
</p>

## Emulators

I created Provenance EMU, iFly, and iCube, and maintain the Virtual Jaguar libretro core.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://provenance-emu.com/"><img src="assets/provenance-sonic-advance-3.webp" width="360" alt="Sonic Advance 3 running in Provenance EMU next to its iPhone game library"></a><br>
      <strong><a href="https://provenance-emu.com/">Provenance EMU</a></strong> · Sonic Advance 3<br>
      <sub>Multi-system emulator for Apple platforms. <a href="https://apps.apple.com/us/app/provenance-app/id1596862805">App Store</a> · <a href="https://github.com/Provenance-Emu/Provenance">Source and 6.4k GitHub stars</a></sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://ifly-emu.com/#gameplay"><img src="assets/ifly-crazy-taxi-2.webp" width="360" alt="Crazy Taxi 2 Dreamcast gameplay with iFly's on-screen controls"></a><br>
      <strong><a href="https://ifly-emu.com/">iFly</a></strong> · Crazy Taxi 2<br>
      <sub>Dreamcast emulation. <a href="https://ifly-emu.com/#gameplay">Gameplay</a></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://icube-emu.com/#gameplay"><img src="assets/icube-super-smash-bros-melee.webp" width="360" alt="Super Smash Bros. Melee running in iCube with GameCube touch controls"></a><br>
      <strong><a href="https://icube-emu.com/">iCube</a></strong> · Super Smash Bros. Melee<br>
      <sub>GameCube and Wii emulation. <a href="https://icube-emu.com/#gameplay">Gameplay</a></sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://jaguar.provenance-emu.com/app.html"><img src="assets/virtual-jaguar-blue-lightning.webp" width="360" alt="Blue Lightning running on Jaguar CD in the Virtual Jaguar desktop app"></a><br>
      <strong><a href="https://jaguar.provenance-emu.com/app.html">Virtual Jaguar</a></strong> · Blue Lightning<br>
      <sub>Atari Jaguar and Jaguar CD emulation. <a href="https://github.com/libretro/virtualjaguar-libretro#credits-and-license">Libretro core I maintain</a></sub>
    </td>
  </tr>
</table>

## Other engineering work

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://raw.githubusercontent.com/JoeMatt/JoeMatt/master/assets/drobo-driverkit-dashboard.png"><img src="assets/drobo-driverkit-dashboard.png" width="320" alt="Drobo DriverKit dashboard showing capacity, protection, eight drive bays, volumes, and tools"></a><br>
      <strong><a href="https://github.com/JoeMatt/drobo-driverkit">Drobo DriverKit</a></strong><br>
      DriverKit driver and dashboard for the Drobo 8D Thunderbolt array on Apple silicon. Read/Write/Reset and SMART tracking.<br>
      <sub><a href="https://joemattiello.dev/drobo-driverkit/">Project page</a> · Dashboard shown with built-in demo data.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://raw.githubusercontent.com/JoeMatt/JoeMatt/master/assets/usbsmart-four-drive-smart-report.webp"><img src="assets/usbsmart-four-drive-smart-report.webp" width="320" alt="USBSmart showing four SATA drives and a detailed SMART report with temperature, power-on hours, and attribute values"></a><br>
      <strong><a href="https://joemattiello.dev/usbsmart/">USBSmart</a></strong><br>
      Read-only USB SATA drive health on Apple silicon, with a macOS menu bar monitor and <a href="https://github.com/JoeMatt/usbsmart/releases/tag/v0.5.1">Prometheus metrics</a>.<br>
      <sub>USBSmart replaying a saved four-drive hardware scan.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://joemattiello.dev/DriveManager/"><img src="assets/drivemanager-rack.webp" width="320" alt="Drive Manager's Rack view: one row per drive grouped by Thunderbolt and USB port, with volumes, free space, read speed and a role tag"></a><br>
      <strong><a href="https://github.com/JoeMatt/DriveManager">Drive Manager</a></strong><br>
      macOS dashboard for external drives: which drive sits on which port and hub, its volumes, speed and free space. Copies between drives and verifies every file.<br>
      <sub><a href="https://joemattiello.dev/DriveManager/">Project page</a> · Rack view from the design prototype. Talks to USBSmart and Drobo DriverKit over <a href="https://github.com/JoeMatt/drivelink">DriveLink</a>.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://provenance-emu.com/emulator-content-server/"><img src="assets/emulator-content-server.webp" width="320" alt="The Emulator Content Server web library: a grid of game covers filtered by system"></a><br>
      <strong><a href="https://github.com/Provenance-Emu/emulator-content-server">Emulator Content Server</a></strong><br>
      Headless library server for ROMs, saves, artwork and BIOS files, shared by Provenance, iFly and iCube.<br>
      <sub><a href="https://provenance-emu.com/emulator-content-server/">Project page</a> · <a href="https://github.com/Provenance-Emu/emulator-content-server/releases">Releases</a></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/JoeMatt/atari_jaguar_240p_test_suite#screenshots"><img src="assets/jaguar-240p-main-menu.webp" width="320" alt="The 240p Test Suite main menu on the Atari Jaguar: Test Patterns, Video Tests, Audio Tests, Hardware Tools and Screen Savers"></a><br>
      <strong><a href="https://github.com/JoeMatt/atari_jaguar_240p_test_suite">Atari Jaguar 240p Test Suite</a></strong><br>
      Calibration patterns, lag tests and hardware probes on one bare-metal Jaguar cart ROM. <a href="https://github.com/JoeMatt/atari_jaguar_240p_test_suite/releases">v1.3.1</a> runs in PAL or NTSC.<br>
      <sub>Fork of BitJag's port of <a href="https://github.com/ArtemioUrbina/240pTestSuite">Artemio Urbina's suite</a>. Captured in the Virtual Jaguar libretro core.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/JoeMatt/atari_jaguar_240p_test_suite#screenshots"><img src="assets/jaguar-240p-smpte-bars.webp" width="320" alt="SMPTE color bars from the 240p Test Suite on the Atari Jaguar"></a><br>
      <strong>SMPTE color bars</strong><br>
      Its CI builds the Virtual Jaguar core and boots every PR's ROM for 60 frames, then uploads the last frame.<br>
      <sub><a href="https://github.com/JoeMatt/atari_jaguar_240p_test_suite/blob/main/.github/workflows/build.yml">Smoke-test workflow</a></sub>
    </td>
  </tr>
</table>

- **[Wayfair mobile infrastructure](https://joemattiello.dev/#impact)** · Built a video compression and caching pipeline with an estimated **$2M/year** in bandwidth savings.

### GitHub activity

<p align="center">
  <a href="https://github.com/JoeMatt">
    <img
      src="https://github-stats-extended.vercel.app/api?username=JoeMatt&amp;rank_icon=percentile&amp;show_icons=true&amp;include_all_commits=true&amp;theme=radical"
      alt="Joseph Mattiello’s GitHub contribution statistics"
      width="495"
    />
  </a>
</p>

### Open source highlights

| Repo | Stars | Role | What it is |
|---|---|---|---|
| <img src="assets/logos/oss-provenance-emu.webp" width="20" height="20" alt="" align="absmiddle"> [**Provenance-Emu/Provenance**](https://github.com/Provenance-Emu/Provenance) | ![](https://img.shields.io/github/stars/Provenance-Emu/Provenance?style=flat-square&label=&color=00e599) | Creator · Lead | iOS/tvOS/macOS multi-system emulator. App Store. |
| <img src="assets/logos/oss-provenance-emu.webp" width="20" height="20" alt="" align="absmiddle"> [**Provenance-Emu/iCube**](https://github.com/Provenance-Emu/iCube) | ![](https://img.shields.io/github/stars/Provenance-Emu/iCube?style=flat-square&label=&color=00e599) | Creator | GameCube and Wii emulation for iOS, built on Dolphin. |
| <img src="assets/logos/oss-herotransitions.webp" width="20" height="20" alt="" align="absmiddle"> [**HeroTransitions/Hero**](https://github.com/HeroTransitions/Hero) | ![](https://img.shields.io/github/stars/HeroTransitions/Hero?style=flat-square&label=&color=00e599) | Admin · Maintainer | Custom view-controller transitions for Swift. |
| <img src="assets/logos/oss-rxswiftcommunity.webp" width="20" height="20" alt="" align="absmiddle"> [**RxSwiftCommunity/RxRealm**](https://github.com/RxSwiftCommunity/RxRealm) | ![](https://img.shields.io/github/stars/RxSwiftCommunity/RxRealm?style=flat-square&label=&color=00e599) | Maintainer | RxSwift bindings for Realm. |
| <img src="assets/logos/oss-rxswiftcommunity.webp" width="20" height="20" alt="" align="absmiddle"> [**RxSwiftCommunity/RxReachability**](https://github.com/RxSwiftCommunity/RxReachability) | ![](https://img.shields.io/github/stars/RxSwiftCommunity/RxReachability?style=flat-square&label=&color=00e599) | Maintainer | RxSwift bindings for network reachability. |
| <img src="assets/logos/oss-coreoffice.webp" width="20" height="20" alt="" align="absmiddle"> [**CoreOffice/XMLCoder**](https://github.com/CoreOffice/XMLCoder) | ![](https://img.shields.io/github/stars/CoreOffice/XMLCoder?style=flat-square&label=&color=00e599) | Major contributor | Codable XML parsing in Swift. |
| <img src="assets/logos/oss-libretro.webp" width="20" height="20" alt="" align="absmiddle"> [**libretro/virtualjaguar-libretro**](https://github.com/libretro/virtualjaguar-libretro) | ![](https://img.shields.io/github/stars/libretro/virtualjaguar-libretro?style=flat-square&label=&color=00e599) | Maintainer | First OSS Atari Jaguar CD emulation. |
| <img src="assets/logos/dir-jag240p.webp" width="20" height="20" alt="" align="absmiddle"> [**JoeMatt/atari_jaguar_240p_test_suite**](https://github.com/JoeMatt/atari_jaguar_240p_test_suite) | ![](https://img.shields.io/github/stars/JoeMatt/atari_jaguar_240p_test_suite?style=flat-square&label=&color=00e599) | Maintainer | Bare-metal m68k Jaguar calibration ROM, built with Claude Code. |
| <img src="assets/logos/oss-provenance-emu.webp" width="20" height="20" alt="" align="absmiddle"> [**Provenance-Emu/emulator-content-server**](https://github.com/Provenance-Emu/emulator-content-server) | ![](https://img.shields.io/github/stars/Provenance-Emu/emulator-content-server?style=flat-square&label=&color=00e599) | Creator | Headless ROM, save, artwork and BIOS server for the emulators. |
| <img src="assets/logos/dir-drobo.webp" width="20" height="20" alt="" align="absmiddle"> [**JoeMatt/drobo-driverkit**](https://github.com/JoeMatt/drobo-driverkit) | ![](https://img.shields.io/github/stars/JoeMatt/drobo-driverkit?style=flat-square&label=&color=00e599) | Creator | DriverKit driver for the Drobo 8D on Apple silicon. |
| <img src="assets/logos/dir-usbsmart.webp" width="20" height="20" alt="" align="absmiddle"> [**JoeMatt/usbsmart**](https://github.com/JoeMatt/usbsmart) | ![](https://img.shields.io/github/stars/JoeMatt/usbsmart?style=flat-square&label=&color=00e599) | Creator | SMART health for SATA drives in USB docks. |
| <img src="assets/logos/dir-drivemanager.webp" width="20" height="20" alt="" align="absmiddle"> [**JoeMatt/DriveManager**](https://github.com/JoeMatt/DriveManager) | ![](https://img.shields.io/github/stars/JoeMatt/DriveManager?style=flat-square&label=&color=00e599) | Creator | macOS dashboard and verified copies for external drives. |
| <img src="assets/logos/dir-drivemanager.webp" width="20" height="20" alt="" align="absmiddle"> [**JoeMatt/drivelink**](https://github.com/JoeMatt/drivelink) | ![](https://img.shields.io/github/stars/JoeMatt/drivelink?style=flat-square&label=&color=00e599) | Creator | Swift package: Bonjour pairing and an encrypted channel between the drive apps. |

#### Other contributions

| | |
|---|---|
| **Emulation** | <img src="assets/logos/oss-libretro.webp" width="16" height="16" alt=""> [RetroArch](https://github.com/libretro/RetroArch): Apple camera, microphone, CoreMIDI and CoreLocation drivers<br><img src="assets/logos/oss-gonetz.webp" width="16" height="16" alt=""> [GLideN64](https://github.com/gonetz/GLideN64) · <img src="assets/logos/oss-mupen64plus.webp" width="16" height="16" alt=""> [mupen64plus-core](https://github.com/mupen64plus/mupen64plus-core) · <img src="assets/logos/oss-flyinghead.webp" width="16" height="16" alt=""> [Flycast](https://github.com/flyinghead/flycast) · <img src="assets/logos/oss-utmapp.webp" width="16" height="16" alt=""> [UTM](https://github.com/utmapp/UTM) |
| **Apple platforms** | <img src="assets/logos/oss-sidestore.webp" width="16" height="16" alt=""> [SideStore](https://github.com/SideStore/SideStore): org member, 21 merged PRs<br>[swift-corelibs-foundation](https://github.com/swiftlang/swift-corelibs-foundation) · [GNUstep PBXBuild](https://github.com/gnustep/tools-pbxbuild) |
| **.NET on the Mac** | <img src="assets/logos/oss-mono.webp" width="16" height="16" alt=""> [Mono / Xamarin](https://github.com/mono/mono): CoreMIDI, CoreAudio and Foundation C# wrappers for MonoMac |
| **My smaller projects** | [PINCache.Swift](https://github.com/JoeMatt/PINCache.Swift) · [Beatport Pro to Traktor](https://github.com/JoeMatt/beatportproToTraktor) (Ruby) · [RetroArch shaders compiled for Metal](https://github.com/JoeMatt/slang-shaders-metal) |

<details>
<summary>Early iPhone projects and commercial apps</summary>

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://apps.apple.com/us/app/cabsense-nyc/id364146012"><img src="assets/cabsense-nyc.webp" height="240" alt="An early CabSense NYC iPhone screenshot with a radar pointing toward taxi pickup corners"></a><br>
      <strong><a href="https://apps.apple.com/us/app/cabsense-nyc/id364146012">CabSense NYC</a></strong> · Sense Networks, 2010<br>
      I built the original iPhone app, which used historical taxi pickups to suggest where to hail a cab by time and day.
    </td>
    <td width="50%" valign="top">
      <a href="https://www.wired.com/2009/03/theres-gold-in/"><img src="assets/citysense-iphone.webp" height="240" alt="Citysense on iPhone showing a real-time San Francisco nightlife heat map"></a><br>
      <strong><a href="https://www.wired.com/2009/03/theres-gold-in/">Citysense</a></strong> · Sense Networks, 2008<br>
      I built the iPhone app. It mapped how busy San Francisco neighborhoods were in real time.<br>
      The heat map appears in Michael R. Solomon’s <em>Consumer Behavior: Buying, Having, and Being</em> (9th ed., 2011). <a href="https://vcampbethel.blob.core.windows.net/public/Courses/OL_4340/Unit_3/read.pdf#page=100">See the textbook image, p. 403</a>.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://newscorp.com/2020/01/29/start-spreadin-the-knewz/"><img src="assets/knewz-newscorp.webp" height="240" alt="Archived Knewz App Store screenshot showing headlines grouped by story and publisher"></a><br>
      <strong><a href="https://newscorp.com/2020/01/29/start-spreadin-the-knewz/">Knewz</a></strong> · News Corp, 2020<br>
      I built and shipped the original iOS app from scratch. Knewz grouped headlines from different publishers so readers could compare coverage of the same story. <a href="https://appshunter.io/ios/app/knewz-current-us-news-feed/id1484853366">Archived App Store listing</a>.
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/JoeMatt/iphreak"><img src="assets/iphreak-launch-screen.webp" height="240" alt="Original iPhreak launch screen with the iPhreak wordmark"></a><br>
      <strong><a href="https://github.com/JoeMatt/iphreak">iPhreak</a></strong> · My first iPhone project<br>
      A native Objective-C project for jailbroken iPhones, written before Apple released the official SDK and originally published on Google Code.
    </td>
  </tr>
</table>

</details>

### Max for Live and MIDI

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/JoeMatt/Hawk800_Max4Live"><img src="assets/hawk-800-max-for-live.webp" width="340" alt="Hawk-800 Max for Live editor with Korg synthesizer controls and envelopes"></a><br>
      <strong><a href="https://github.com/JoeMatt/Hawk800_Max4Live">Hawk-800 Editor</a></strong><br>
      MIDI patch editor for Korg Poly-800 and EX-800 synths fitted with the Hawk-800 mod. <a href="https://maxforlive.com/library/device/3002/hawk-800-editor">Max for Live device</a>.
    </td>
    <td width="50%" valign="top">
      <a href="https://raw.githubusercontent.com/JoeMatt/BassStationIIMaxForLive/master/Media/BS2Screenshot.png"><img src="assets/bass-station-ii-max-for-live.webp" width="340" alt="Bass Station II Max for Live panel details showing oscillator, envelope, modulation, and mixer controls"></a><br>
      <strong><a href="https://github.com/JoeMatt/BassStationIIMaxForLive">Bass Station II Editor</a></strong><br>
      I built the Ableton Live interface for the Novation Bass Station II on top of Justin Foster’s original Max patch. <a href="https://maxforlive.com/library/device/2453/bass-station-ii-editor">Max for Live device</a>.
    </td>
  </tr>
</table>

[More Max for Live patches](https://github.com/JoeMatt/Max4Live) · [Korg EX-800 controller](https://github.com/JoeMatt/Max4Live/tree/master/EX-800) · [MIDI Filter](https://github.com/JoeMatt/Max4Live/tree/master/MIDIFilter)

---

### About

I started writing iOS apps [before Apple released the SDK](https://joemattiello.dev/#about), hacking together Objective-C on jailbroken hardware. I work on [Wayfair’s App Infrastructure team](https://joemattiello.dev/#impact) and previously directed [iOS Platform at NewsCorp](https://joemattiello.dev/#experience) across eight regions. I’m a named inventor on [three US patents](#us-patents) from Sense Networks, covering location analytics and event detection.

[Live site metrics](https://joemattiello.dev/status/) · [Stack Overflow](https://stackoverflow.com/users/3412622/joem)

---

### Currently building

- **[Provenance](https://github.com/Provenance-Emu/Provenance)** — multi-system iOS/tvOS/macOS emulator, App Store launch Jan 2025, 6.4k GitHub stars, 79 contributors, 9.3k Discord members, 388k+ GitHub release downloads
- **[Multi-agent CI orchestration](https://joemattiello.dev/ai/)** across the Provenance org — Claude (Sonnet+Opus auto-routed by static diff analysis) + Cursor + Kimi sharing one dispatch vocabulary. [Case study →](https://joemattiello.dev/#impact)
- **[Atari Jaguar 240p Test Suite](https://github.com/JoeMatt/atari_jaguar_240p_test_suite)**: my fork of BitJag's bare-metal Jaguar port of Artemio Urbina's 240p Test Suite. Built with Claude Code, with a Copilot or Qodo review on every merged PR. **31 PRs merged and 12 releases between April 19 and 28, 2026.** [PR #27 (PAL pass)](https://github.com/JoeMatt/atari_jaguar_240p_test_suite/pull/27) · [smoke-test CI](https://github.com/JoeMatt/atari_jaguar_240p_test_suite/blob/main/.github/workflows/build.yml)
- **[virtualjaguar-libretro](https://github.com/libretro/virtualjaguar-libretro)** — maintainer; first open-source Atari Jaguar CD emulation. 28 merged PRs.
- **[AI tooling at Wayfair](https://joemattiello.dev/ai/)** — custom MCP servers, Claude skills/plugins, n8n workflows for the App Infrastructure team supporting 60+ mobile engineers

---

### Press & recognition

- **[mobilegamer.biz](https://mobilegamer.biz/emulation-arrived-on-the-app-store-two-years-ago-60m-downloads-later-whats-changed/)** (Apr 2026) — featured developer interview in the 2-year App Store emulator retrospective
- **[9to5Mac](https://9to5mac.com/2024/04/19/provenance-playstation-emulator-app-store/)**, **[iMore](https://www.imore.com/gaming/the-provenance-playstation-nintendo-and-atari-game-emulator-is-now-available-for-beta-download-on-iphone-and-ipad-and-an-apple-tv-version-is-next)** (exclusive), **[Time Extension](https://www.timeextension.com/news/2024/05/multi-console-emulator-provenance-coming-the-iphone-app-store-nintendo-be-damned)**, **[Android Authority](https://www.androidauthority.com/provenance-app-store-3435686/)**, **[AppleInsider](https://appleinsider.com/articles/24/04/19/provenance-plans-to-bring-sony-sega-console-emulation-to-the-app-store)**, **[Pocket Gamer](https://www.pocketgamer.com/provenance/)** (dedicated hub)
- **YouTube coverage:** [TWiT](https://www.youtube.com/@twit) (2.3M subs), [ETA PRIME](https://www.youtube.com/@etaprime) (2.2M), [Spawn Wave](https://www.youtube.com/@SpawnWaveMedia)
- **Earlier:** Newsweek cover ("The Next Google" — Sense Networks, 2009), Bloomberg Businessweek "25 Most Intriguing Startups", New York Times, CNN Money

---

### US patents

- [**US 8,224,766**](https://patents.google.com/patent/US8224766B2) — Comparing spatial-temporal trails in location analytics
- [**US 8,620,624**](https://patents.google.com/patent/US8620624B2) — Event identification in sensor analytics
- [**US 9,571,962**](https://patents.google.com/patent/US9571962B2) — System and method of performing location analytics

Patent portfolio acquired twice — by YP/YellowPages in 2014, then by Verve in 2017.

---

### Get in touch

| If you're… | Best path |
|---|---|
| **Hiring** for Head of AI Platform / VP Eng / Director / CTO | [LinkedIn DM](https://www.linkedin.com/in/joemattiello/) |
| **Looking for a consultant** for a Mobile AI Launch Readiness Audit | [joemattiello.dev/consulting/](https://joemattiello.dev/consulting/) |
| **Curious how I work** | [Case studies](https://joemattiello.dev/#impact) (Wayfair · NewsCorp · Cameo · AI multi-agent CI) |
| **Press, podcasting, or speaking** | [LinkedIn](https://www.linkedin.com/in/joemattiello/) or [joemattiello.dev](https://joemattiello.dev) |

<sub>Site, status dashboard, and consulting offer are all open source — see <a href="https://github.com/JoeMatt/joematt.github.io">joematt.github.io</a>.</sub>
