# Security & privacy

InLook's entire purpose is to open an email — including a hostile one — *safely*. The design reflects that.

## The threat model

Opening an email file should never let that email run code, track you, or reach the network. Email is attacker-controlled input, so InLook treats every file as potentially hostile.

## How the body is contained

HTML email bodies are rendered with **two independent layers of containment**:

1. An **empty-sandbox iframe** (`sandbox=""`) — this disables scripts, forms, popups, top-navigation, downloads, and same-origin access, unconditionally.
2. A strict **Content-Security-Policy** inside that iframe — no remote anything; inline `data:` images only.

If one layer were ever bypassed, the other still contains the content. On top of that, every header, address, subject, and attachment name is HTML-escaped, so nothing from the email can inject markup into InLook's own interface. No script from email content ever runs. The opt-in [technical details panel](Usage#technical-details-power-user-view) is display-only and follows the same escaping rules.

## Remote content

Remote images and tracking pixels are **blocked by default** — opening a message never silently tells the sender you read it. Embedded (`cid:`) images still display, because they are rendered from bytes inside the message itself, never fetched.

When a message references remote images, InLook shows a **“Load images”** banner above the body. Clicking it fetches *that message’s* remote images on demand — a per-message choice that resets when you open another message. Only images are ever loaded this way; scripts, remote fonts, stylesheets, and other remote resources stay blocked regardless.

## Attachments

Attachments are listed but inert until you act. Saving is always an explicit **Save As** with a sanitized filename; InLook never auto-opens or executes an attachment. Attached emails open in a new InLook window (same safe renderer).

## Privacy: offline by default

InLook has **no telemetry and phones nothing home**. Email content stays on your machine.

InLook only ever contacts the network to check for a newer version (Windows only), and only when you ask it to. You can check **manually any time** via **About → "Check for updates"**, and on first run InLook also asks once whether to check automatically on startup. In every case it contacts `github.com` over HTTPS using **Windows' own secure connection stack, with no third-party HTTP or TLS code compiled in**, reads only the latest release tag, and **never downloads or installs anything** or sends any information about you or your email.

The automatic-check preference is remembered per user; the manual **Check for updates** menu item always works regardless.

## Build integrity

Every release is built from source in public GitHub Actions CI. Each binary carries a **SLSA build-provenance attestation** and a **CycloneDX SBOM**, so you can verify a download was produced from this repository's source and not tampered with:

```sh
gh attestation verify inlook-<version>-x86_64.msi --repo StruisICT/InLook
```

> **Code signing:** Windows and macOS release binaries are **not yet code-signed**. Until then, Windows SmartScreen may warn on first run and macOS Gatekeeper blocks the unsigned `.dmg` (see the [Installation](Installation) notes for the one-time bypass). Signed builds are planned; the verifiable build provenance above is the current integrity guarantee.

## Reporting an issue

Found a security problem? Please open an issue at <https://github.com/StruisICT/InLook/issues> (or contact Struis ICT for anything sensitive).
