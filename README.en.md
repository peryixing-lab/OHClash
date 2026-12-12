# OHClash

[简体中文](./README.md) · **English**

# This project is deprecated; please check out my newer project [LexiClash](https://github.com/peryixing-lab/LexiClash)
A native proxy client for **HarmonyOS NEXT**. The UI and application logic are built with **ArkTS / ArkUI**, while the proxy data plane uses **Go / mihomo**, bridging to HarmonyOS system VPN / TUN via C N-API. Adapted from FlClash source code without relying on the Flutter runtime.

The app includes four pages — Dashboard, Proxies, Profiles, and Tools — and supports Light, Classic Dark, and Follow System themes.

> This is a development verification release targeting **arm64 devices running HarmonyOS 7.0 or later with API 26 support**. Both target SDK and minimum compatible SDK are **26.0.0**. The bundle version is currently `0.8.98`, inherited from the upstream identifier; newer OS versions still require hands-on verification and do not imply compatibility across all devices or AppGallery certification.

## Currently Implemented Features

| Module | Capabilities |
| --- | --- |
| Dashboard | Real-time upload/download speeds, recent 60-sample chart, cumulative traffic and ratio, connection duration, local IPv4, outbound IP and region check |
| VPN | Start, stop, disconnect/reconnect; session isolation, startup cancellation, and resource cleanup; dedicated VPN extension handling TUN |
| Outbound Mode | Rule, Global, and Direct; queries core confirmation on online switch, and pre-selects next-launch mode when offline |
| Proxies | Proxy groups, node search and selection, offline pre-selection; real online/offline latency tests with up to 8 concurrent checks, progress, and cancellation |
| Profiles | URL subscription and local file import, edit, delete, select, update; displays traffic usage and expiration when subscription response headers include them |
| Base64 | Standard/URL-safe Base64, omitted padding, and line breaks; supports encoded YAML and node share link lists recognized by the mihomo converter |
| Tools | View active requests/connections, close specific connections, inspect rules, local or external controller settings, local file backup and restore, disclaimer |
| Appearance | Dark / Light / Follow System, persisted selection; synchronized adaptation across charts, icons, status bar, and HDS Dock |
| Animations | Bottom tab switch transitions, detail page offset and fade transitions, scroll edge elastic bounce; page transitions respect system "Reduce Motion" settings |

Speed and traffic figures come from real counters in the mihomo controller; network checks and latency tests send real requests. Failures display an error state rather than generating simulated latencies or hardcoded locations.

## Download & Installation: Personal Signing & Sideloading with DevEco Studio

Currently, installation is done by downloading the source code, **configuring your own debug signature in DevEco Studio, then building and sideloading**. The repository does not ship prebuilt HAPs or native libraries; you must compile the Go core before your first build.

"Self-signing" here means using your own Huawei Developer account to generate a debug certificate and Profile. Debug packages are bound by the device list and validity period in the Profile, so you must sign specifically for your own device; do not treat someone else's debug HAP as a universal installer. Refer to Huawei's official [Configure Debug Signing](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing) and [Auto Signing](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing-auto) guides.

### 1. Prepare Device & Development Environment

| Item | Requirement |
| --- | --- |
| Device OS | HarmonyOS 7.0 or later, with device-supported API level at least the project's minimum API 26 |
| Architecture | arm64; currently configured only for `arm64-v8a` with no x86 emulator core provided |
| Dev Tools | DevEco Studio capable of installing and using the **26.0.0 SDK**, including HarmonyOS SDK, Native C/C++ toolchain, and HDC |
| Huawei Account | Used for DevEco Studio developer sign-in and debug signing; if prompted to activate developer services or verify identity, complete the official flow |
| USB Connection | Data-capable USB cable, Developer Mode and USB Debugging enabled on the device, with this computer authorized |
| Core Toolchain | OpenHarmony Go 1.24.5 supporting `GOOS=openharmony`; standard Go cannot be used directly |

Download the IDE from the [Huawei DevEco Studio Official Site](https://developer.huawei.com/consumer/cn/deveco-studio/) and follow the first-launch wizard to install SDKs and dependencies. The native core build script has been verified on macOS; other host environments require preparing the corresponding toolchain and a compatible shell environment yourself.

### 2. Download Project Source Code

Choose either method:

- **ZIP Download**: On the [repository homepage](https://github.com/peryixing-lab/OHClash), click **Code → Download ZIP** and extract locally; or [download the main branch source ZIP directly](https://github.com/peryixing-lab/OHClash/archive/refs/heads/main.zip).
- **Git Clone**: Run the commands below in your terminal so you can pull source updates later via Git.

```sh
git clone https://github.com/peryixing-lab/OHClash.git
cd OHClash
```

After extracting the ZIP, the folder is usually named `OHClash-main`. Run all subsequent commands from the project root — the directory containing `README.md`, `entry/`, `native/`, and `build-profile.example.json5`. Core source code is already included in the repository; no submodule initialization is needed.

### 3. Create Local Build Config & Open Project

On first download, copy `build-profile.example.json5` to `build-profile.json5` in the same directory:

```sh
# macOS / Linux
cp build-profile.example.json5 build-profile.json5
```

```powershell
# Windows PowerShell
Copy-Item build-profile.example.json5 build-profile.json5
```

You can also copy and rename it in a file manager. Do not overwrite an existing file if you already have local build or signing settings.

On the DevEco Studio welcome screen, choose **Open**, open the project root directory, and wait for project sync and OHPM dependency installation to finish. If prompted about a missing SDK, install the **26.0.0** components as guided; do not lower `compatibleSdkVersion` to bypass checks, as this project uses API 26 features. Make sure the SDK's Native toolchain is installed, since building the Go core requires it.

### 4. Compile the Native Proxy Core

This step must be completed before running the app for the first time; otherwise CMake will fail to find `libflclash_core.so` or the generated header file.

Prepare the OpenHarmony Go toolchain first (exact version and commit are listed in [native/SOURCE.md](native/SOURCE.md)). Once ready, run:

```sh
# The example below uses the default macOS DevEco Studio path.
# Replace OHOS_GO with the actual path to your local OpenHarmony Go binary.
OHOS_GO=/path/to/openharmony-go/bin/go \
OHOS_SDK=/Applications/DevEco-Studio.app/Contents/sdk/default/openharmony \
sh native/build-core.sh
```

`/path/to/openharmony-go/bin/go` is a placeholder path and cannot be executed literally. If you don't have the toolchain yet, follow the setup steps in the [Native Core build instructions](#native-core) below. The first build downloads Go dependencies and requires a working internet connection.

On success, the script generates:

```text
entry/libs/arm64-v8a/libflclash_core.so
entry/src/main/cpp/prebuilt/arm64-v8a/flclash_core.h
```

### 5. Connect Your HarmonyOS Device

1. Search for "Software version" in device Settings, open the page, tap the version number 7 times in a row, and follow prompts to enable Developer Mode (reboot if required).
2. Go to **Settings → System → Developer options** and enable **USB debugging**. Menu names may vary slightly across devices; search for "Developer options" in Settings if needed.
3. Connect the device to your computer with a data cable, unlock the screen, and confirm allowing USB debugging from this computer.
4. Confirm the device appears in DevEco Studio's device selector. Keep the device unlocked and screen awake during installation and launch to handle debugging and VPN authorization prompts.

See [Huawei's Official USB Debugging Guide](https://consumer.huawei.com/cn/support/content/zh-cn00407281/) for setup details. If the computer charges the device without recognizing it, check that the cable supports data transfer and that device-side authorization was accepted.

### 6. Generate Personal Debug Signing in DevEco Studio

1. With the target device connected, open **File → Project Structure… → Project → Signing Configs** in DevEco Studio.
2. Click **Sign In**, log in with your own Huawei Developer account, and select the corresponding personal or team account.
3. Use the debug signing flow without linking a registered app by checking **Automatically generate signature**; if **Support HarmonyOS** is shown, check it as well. For personal sideloading, there is no need to bind the project to the author's app or account.
4. Verify the Bundle name matches `com.flclash.harmony` in `AppScope/app.json5`; keeping the default bundle name is recommended for first-time installation. If you must change it due to a bundle-name conflict under your account, update both `AppScope/app.json5` and the hardcoded `bundleName` for the VPN launch Want in `entry/src/main/ets/pages/ReferenceHome.ets` and `Home.ets`, then regenerate the signature and update the bundle name in the HDC launch command below.
5. Click **Apply / OK** and wait for signing to finish. Confirm the generated certificate and Profile are shown, `signingConfigs` is populated in root `build-profile.json5`, and the `default` product references that signing config.

Follow the [Auto Signing Guide](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing-auto) for the latest official UI steps. If auto-signing is unavailable, prepare your own debug certificate and device Profile per the [Manual Signing Guide](https://developer.huawei.com/consumer/cn/doc/doccenter-deveco-studio/ide-signing-manual) and enter them under Signing Configs; never use the author's or anyone else's private keys.

### 7. Build & Sideload to Your Device

**Method A: Install directly via DevEco Studio (recommended for first-time setup).**

Select the `entry` run configuration and your connected device at the top, then click **Run ▶**. DevEco Studio compiles, signs, installs, and launches the app; once **OHClash** appears on your home screen, it is ready to use.

**Method B: Build the HAP first, then install via HDC.**

In DevEco Studio's **Build** menu, choose the Build HAP action (typically **Build Hap(s)/APP(s) → Build Hap(s)** across versions), or follow the [command-line build steps](#arkts-app) below. Once built, locate:

```text
entry/build/default/outputs/default/entry-default-signed.hap
```

Add the SDK's `hdc` tool to your `PATH` or invoke it with its full path. Run from the project root:

```sh
hdc list targets
hdc install entry/build/default/outputs/default/entry-default-signed.hap
hdc shell aa start -a EntryAbility -b com.flclash.harmony
```

Under the default macOS install location, you can also run directly:

```sh
/Applications/DevEco-Studio.app/Contents/sdk/default/openharmony/toolchains/hdc \
  install entry/build/default/outputs/default/entry-default-signed.hap
```

When multiple devices are connected, pass `-t <device-id>` to HDC commands, e.g. `hdc -t <device-id> install <hap-path>`. Replace placeholders with the actual target ID from `hdc list targets`. Refer to the [Official HDC Docs](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hdc) or `hdc -h` in the SDK for full flags.

Sideloading must use the **signed** HAP; `entry-default-unsigned.hap` lacks a valid device signature and cannot be used with this install flow. Copying the HAP onto the phone and tapping it does not replace the DevEco Studio / HDC debug sideloading flow either.

### 8. First Use, Updates & Troubleshooting

Once installed, import your own valid subscription or YAML profile on the Profiles page, pick a node, and tap connect on the Dashboard; the first connection requires approving the system VPN prompt. If another VPN is currently active, disconnect it first in that app or System Settings.

After pulling source updates, rebuild the core if needed and build/reinstall using the **same bundle name and signing key**; this generally preserves app data. Changing the signing key or bundle name does not count as an in-place upgrade of the original app. Before uninstalling, export a backup via **Tools → Backup & Restore**, as uninstalling wipes internal app config.

| Symptom | How to Check |
| --- | --- |
| Project config not found | Verify you copied `build-profile.example.json5` and opened the project root directory |
| Missing SDK / HDS / API | Install the API 26 SDK and matching DevEco Studio components instead of merely editing version numbers |
| Missing `.so` or `flclash_core.h` | Compile the native core first and check toolchain paths and build output |
| `unsupported GOOS/GOARCH pair` | Check whether standard Go was used by mistake; you must use the OpenHarmony Go fork |
| Device unrecognized / unauthorized | Check the data cable, USB debugging, device-side authorization prompt, and DevEco Studio device list |
| Signing or Profile check failed | Verify bundle name, certificate validity, Profile authorized devices, and product signing config, then re-sign and rebuild |
| Cannot overwrite existing install | Ensure bundle name and signature match the installed app; export a backup first if uninstalling is required |
| Installed, but OS refuses launch | Unlock and keep the screen awake, confirm Developer Mode is enabled, and check specific errors in the Run window |

Personal `.p12` keystores, certificate passwords, device UDIDs, and Profiles should stay strictly inside your own dev environment. `.gitignore` excludes local build configs and common signing files; still double-check staged files before committing changes.

## Usage

1. On the Profiles page, import your own subscription URL or local config and select it.
2. On the Proxies page, select a node. When VPN is disconnected, you can still test latency for nodes that already have full local parameters.
3. Tap connect on the Dashboard and grant system VPN authorization on first use.
4. Switch between Rule, Global, or Direct mode as needed; Global mode uses the node selected in the `GLOBAL` group.
5. Under **Tools → Theme**, choose Dark, Light, or Follow System to apply immediately and save.
6. Before uninstalling, export a backup to an external directory via **Tools → Backup & Restore**; re-import it after reinstalling.

This software does not provide proxy nodes, subscriptions, or network services. Backups contain subscription URLs and node credentials, so store them securely; restoring a backup replaces your current configuration.

## Sources & Reference Projects

| Project | Role |
| --- | --- |
| [FlClash](https://github.com/chen08209/FlClash) | Original project base using user-provided v0.8.98 source; referenced for page structure, config management, and core interface |
| [Clash.Meta · FlClash Branch](https://github.com/chen08209/Clash.Meta/tree/FlClash) | Actual upstream source for the mihomo submodule, with HarmonyOS adaptation changes applied in this repo |
| [mihomo](https://github.com/MetaCubeX/mihomo) | Upstream project providing proxy protocols, rules, DNS, controller, and traffic handling |
| [ClashBox](https://github.com/xiaobaigroup/ClashBox) | Referenced for HarmonyOS VPN extension, TUN setup, and native core integration patterns; the actual compiled core comes from the FlClash submodule above |
| [Clash Verge Rev](https://github.com/clash-verge-rev/clash-verge-rev) | Referenced for subscription/profile handling and client feature organization; its desktop runtime is not used |
| ClashH (user-provided local project) | Cross-referenced for HarmonyOS VPN service, socket protection, and lifecycle handling when diagnosing connection issues |
| [OpenHarmony Go](https://gitcode.com/openharmony-sig/ohos_golang_go) | Provides the Go toolchain supporting `GOOS=openharmony` to build the arm64 native core |

Exact commits and toolchain sources are documented in [native/SOURCE.md](native/SOURCE.md). Page layouts also referenced FlClash screenshots provided by the user. The OHClash app icon was created with an AI image generation tool, with its prompt preserved in [design/ohclash-icon-prompt.md](design/ohclash-icon-prompt.md).

This project has no official affiliation with or endorsement from the upstream projects above and preserves original copyright and license notices in the source code.

## Current Limitations

- VPN currently routes IPv4 only; IPv6 VPN routing is not yet wired up.
- Offline latency testing requires local node parameters. Uncached provider nodes and chained proxies relying on `dialer-proxy` must be tested while connected.
- The **Requests** page shows currently active requests rather than a persistent historical audit log.
- The current UI language is Simplified Chinese; language switching, per-app proxy, and WebDAV sync are not yet implemented.
- Node availability depends on your subscription, server, and network conditions; timeout retries do not guarantee dead nodes will recover.
- Extended screen-off periods, live Wi-Fi/cellular handoffs, foldable devices, and split-screen layouts still require further device testing.
- Connection persistence is not guaranteed if the OS force-stops the app, revokes authorization, or another VPN takes over.

## Build

### ArkTS App

After cloning for the first time, copy the unsigned build template and compile the native core per the next section:

```sh
cp build-profile.example.json5 build-profile.json5
```

Then open the project in DevEco Studio with the **API 26 SDK** installed, sync dependencies, and configure your own signing certificate and debug device. `build-profile.json5` and `local.properties` stay local and are not committed to Git. Do not overwrite existing local configs.

```sh
/Applications/DevEco-Studio.app/Contents/tools/ohpm/bin/ohpm install

DEVECO_SDK_HOME=/Applications/DevEco-Studio.app/Contents/sdk \
JAVA_HOME=/Applications/DevEco-Studio.app/Contents/jbr/Contents/Home \
/Applications/DevEco-Studio.app/Contents/tools/hvigor/bin/hvigorw assembleHap --no-daemon
```

The paths above are default macOS installation locations; adjust them for other environments. Never publish personal signing keys or local subscription files.

Outputs are written to `entry/build/default/outputs/default/`: `entry-default-signed.hap` (generated once valid signing is configured) and `entry-default-unsigned.hap`.

### Native Core

The repository includes full Go core source code (including modified `Clash.Meta` sources), and does not commit prebuilt `.so` libraries, generated C headers, or HAPs. On first clone and after modifying the Go core, you must compile the core with OpenHarmony-enabled Go 1.24.5 before building the HAP. The build script outputs `entry/libs/arm64-v8a/libflclash_core.so` and the required C header:

If you do not have the toolchain yet, install official host **Go 1.24.5** on macOS first, then compile the OpenHarmony Go branch used by this project. The commands below place the toolchain inside the git-ignored `.local-toolchains/` directory from the project root:

```sh
mkdir -p .local-toolchains
git clone --branch release-branch.go1.24 \
  https://gitcode.com/openharmony-sig/ohos_golang_go.git \
  .local-toolchains/ohos-go
git -C .local-toolchains/ohos-go checkout 302a5306b6fad2f47196360b82561d1db1f954cf
cd .local-toolchains/ohos-go/src
GOROOT_BOOTSTRAP=/path/to/host-go1.24.5 bash make.bash
cd ../../..
```

`GOROOT_BOOTSTRAP` must point to the installed host Go **root directory** (containing `bin/go`), not the `go` binary itself. Replace the placeholder with your installation path; host Go installers are available on the [Go Downloads Page](https://go.dev/dl/). Once the toolchain finishes building, run from the project root:

```sh
OHOS_GO="$PWD/.local-toolchains/ohos-go/bin/go" \
OHOS_SDK=/Applications/DevEco-Studio.app/Contents/sdk/default/openharmony \
sh native/build-core.sh
```

If you already have the toolchain installed, pass its path directly:

```sh
OHOS_GO=/path/to/openharmony-go/bin/go \
OHOS_SDK=/Applications/DevEco-Studio.app/Contents/sdk/default/openharmony \
sh native/build-core.sh
```

Exact version and commit details are in [native/SOURCE.md](native/SOURCE.md).

## Project Structure

```text
entry/src/main/ets/
  pages/                 Pages, interactions, and navigation
  components/            Live speed chart and traffic ring components
  data/                  Config, backup, theme, authorization, and diagnostics
  entryability/          App lifecycle and system theme change handling
  vpnextension/          VPN extension and session cleanup
entry/src/main/resources/
  base/                  Light-mode and shared resources
  dark/                  Dark-mode colors and icons
entry/src/main/cpp/       C N-API bridge
native/core/             Go core and HarmonyOS adaptations
native/core/Clash.Meta/   mihomo submodule source
tests/                  Host regression tests for ArkTS logic
```

## Open-Source Scope

Committed files include ArkTS / C / Go source code, app icons and resources, dependency lockfiles, tests, build templates, and upstream licenses.

`.gitignore` excludes personal signing configs and certificates, local SDK paths, toolchains and dependency caches, IDE state, build artifacts, preview files, logs, subscriptions, and backup directories; upstream `docs/config.yaml` and `test/config/` files containing auth fields are also excluded. Keep personal configs in these local locations and never write them into source code or test cases.

Project regression tests do not depend on those upstream test configs. To run full upstream mihomo protocol integration tests, retrieve test files from the [corresponding public commit](https://github.com/chen08209/Clash.Meta/tree/70f0570405c3c2c47bb113b88db95006d239b346/test/config) or generate your own test certificates and configs; do not use them for live services.

## Verification Records

Builds, on-device outbound proxy routing, offline latency tests, backup/restore, repeated reconnects, and background crash fixes have recorded verification results. Specific results and uncovered scope are listed in [TESTING.md](TESTING.md), and historical adaptation notes are in [docs/DEVELOPMENT_HISTORY.md](docs/DEVELOPMENT_HISTORY.md). These records do not constitute complete testing across every device and feature.

```sh
node --test tests/vpn-lifecycle.test.cjs tests/vpn-authorization.test.cjs tests/backup-validator.test.cjs
```

Tests depend on the TypeScript compiler bundled with DevEco Studio; native lifecycle, real loopback proxy requests, and controller start/stop behavior also have Go race tests.

## Disclaimer

OHClash is provided solely for learning, technical research, and academic exchange. When using this software, comply with all applicable local laws and regulations.

Do not use this software for any illegal or criminal activity, nor infringe upon the legitimate rights and interests of others.

Users are solely responsible for their own actions. Any liability arising from unlawful use of this software rests entirely with the user, and the author assumes no responsibility.

This software does not provide proxy nodes, subscriptions, or network services; please verify the legality and security of any services you use yourself.

## License

This project retains the original **GNU GPL v3** license; see [LICENSE](LICENSE). Third-party source files retain their respective copyright and license notices. Comply with all applicable licenses when modifying or redistributing; the disclaimer does not replace or alter open-source license terms.
