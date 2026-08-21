# Installation

Pre-built binaries are attached to every [GitHub Release](https://github.com/StruisICT/InLook/releases). The current release is **1.1.1**.

## Windows

The easiest way is [winget](https://learn.microsoft.com/windows/package-manager/):

```powershell
winget install StruisICT.InLook
winget upgrade StruisICT.InLook   # later, to update
```

Or download `inlook-<version>-x86_64.msi` (installer) or the standalone `inlook.exe` from the releases page.

> **WebView2:** InLook renders the email body with the Microsoft Edge WebView2 Runtime, which ships with Windows 10/11 by default. If it is missing, InLook shows a clear message telling you how to install it (it is a free Microsoft download).

> **Unsigned for now:** Windows builds are not yet code-signed, so SmartScreen may warn on first run — choose **More info → Run anyway**. See [Security & privacy](Security-and-Privacy#build-integrity).

### Make InLook your default email-file viewer

After installing, run once from an **elevated** terminal:

```powershell
inlook register
```

This registers InLook for `.eml`, `.msg`, and `.oft` and opens Windows Settings on InLook's page — click **Set default** (Windows 11) or pick InLook per file type (Windows 10). InLook also offers this the first time you open a file. To undo: `inlook unregister`.

### Enterprise / IT deployment (silent, per-machine)

The `.msi` is a **per-machine** installer suited to Group Policy, Microsoft Intune, SCCM/Configuration Manager, PDQ Deploy, or a login script. It installs into `Program Files`, registers the `.eml`/`.msg`/`.oft` associations and Start-Menu shortcut for **all users**, and upgrades in place (the `UpgradeCode` never changes).

The executable **statically links the Visual C++ runtime**, so the MSI is self-contained — **no VCRedist to deploy**. The only OS requirement is the Edge WebView2 Runtime (already on Windows 10/11; push the [Evergreen WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) to older images). No telemetry, and the update check is per-user and off by default, so managed installs never phone home.

```powershell
# Silent per-machine install (run elevated / as SYSTEM)
msiexec /i inlook-1.1.1-x86_64.msi /qn

# ...with a verbose log, for troubleshooting a rollout
msiexec /i inlook-1.1.1-x86_64.msi /qn /l*v inlook-install.log

# ...to a custom directory
msiexec /i inlook-1.1.1-x86_64.msi /qn APPLICATIONFOLDER="D:\Apps\InLook"

# Silent uninstall
msiexec /x inlook-1.1.1-x86_64.msi /qn
```

Via winget: `winget install --scope machine StruisICT.InLook`.

## Linux

| Package | Install |
|---|---|
| Debian/Ubuntu `.deb` | `sudo apt install ./inlook_<version>-1_amd64.deb` |
| AppImage | `chmod +x InLook-<version>-x86_64.AppImage && ./InLook-<version>-x86_64.AppImage` |
| Flatpak | `com.struisict.InLook` (Flathub, once accepted) |

The `.deb` pulls in the WebKitGTK runtime it needs. For the AppImage you may need `libwebkit2gtk-4.1-0` installed. The `.deb` and Flatpak also register the `.eml`/`.msg`/`.oft` file associations for the desktop.

## macOS

Download `InLook-<version>-universal.dmg` (works on Apple Silicon and Intel), or use the Homebrew cask:

```sh
brew install --cask inlook
```

> **Gatekeeper note:** signed + notarized builds are coming. Until then the
> `.dmg` is unsigned, so on first launch macOS may say InLook "is damaged" or
> "cannot be verified." Open it once with **right-click → Open → Open**, or run
> `xattr -dr com.apple.quarantine /Applications/InLook.app`. This is a one-time
> step.
