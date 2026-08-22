# FAQ

**Does InLook send or reply to email?**
No. It is a viewer only — no accounts, no sending, no mailbox access.

**Does it connect to the internet?**
Not unless you opt in to update checks (Windows). Otherwise it makes no network connection — remote images in emails are blocked too. See [Security & privacy](Security-and-Privacy).

**Why are images in some emails not showing?**
Remote images (loaded from a server) are blocked by default to stop tracking. When a message uses them, InLook shows a **“Load images”** banner — click it to fetch that message’s remote images. Images *embedded* in the message (`cid:`) always display.

**Can I see the raw headers, routing, or MIME/MAPI structure?**
Yes — click **⚙ Technical details** under the subject line for all headers, the raw source, the `Received:` path, SPF/DKIM/DMARC results, and the MIME/MAPI structure. See [Usage](Usage#technical-details-power-user-view).

**It says WebView2 is missing on Windows.**
Install the free Microsoft Edge WebView2 Runtime and reopen the email. Windows 10/11 usually already have it.

**Can it open Outlook `.msg` files?**
Yes — and `.oft` templates. See [Supported formats](Supported-Formats).

**An old `.msg` opens with an empty body.**
That message stores its body only as compressed RTF (rare, old Outlook). Headers and attachments still show. See [Supported formats](Supported-Formats#known-limitation-rtf-only-msg-bodies).

**How do I make InLook the default for `.eml`/`.msg`?**
Run `inlook register` (elevated) on Windows, then click **Set default**. See [Installation](Installation#make-inlook-your-default-email-file-viewer).

**How do I deploy InLook across many Windows machines?**
Use the per-machine `.msi` with a silent install (`msiexec /i inlook-<version>-x86_64.msi /qn`) via Group Policy, Intune, SCCM, or PDQ. It is self-contained (no VCRedist). See [Installation → Enterprise / IT deployment](Installation#enterprise--it-deployment-silent-per-machine).

**Is it code-signed?**
Not yet — Windows/macOS builds are currently unsigned, but every release ships with a verifiable SLSA build-provenance attestation and an SBOM. See [Security & privacy](Security-and-Privacy#build-integrity).

**How do I update?**
`winget upgrade StruisICT.InLook`, or download the latest [release](https://github.com/StruisICT/InLook/releases).

**Is it really free?**
Yes — Free Software, dual-licensed MIT OR Apache-2.0.
