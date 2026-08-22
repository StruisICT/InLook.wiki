# Usage

InLook opens one email file in a clean native window and shows its headers, body, and attachments.

## Opening a message

- **Double-click** an `.eml`, `.msg`, or `.oft` file once InLook is registered as the handler (see [Installation](Installation#make-inlook-your-default-email-file-viewer)).
- **Drag and drop** a file onto the InLook window, or onto the welcome screen.
- **Launch with no file** to get a welcome screen with a drop zone and a **Open** button (file picker).
- **From a terminal:** `inlook path\to\message.eml`

Opening an attached email (a message inside a message) opens it in a **new InLook window** using the same safe renderer.

## Reading the message

The window shows the sender, To/Cc, subject, and date, then the body — the HTML part when present (sandboxed; see [Security & privacy](Security-and-Privacy)), otherwise plain text. Inline `cid:` images embedded in the message display normally. Remote images (hosted on a server) are blocked by default; when a message uses them a **“Load images”** banner appears above the body — click it to fetch that message’s remote images (a per-message choice).

**Attachments** are listed at the bottom. Click one to **Save As** (InLook never auto-runs an attachment); attached emails open in a new window.

## Technical details (power-user view)

Under the subject line there is a **⚙ Technical details** button. It opens an offline, display-only panel (no scripts) that surfaces the message plumbing:

- **Metadata** — Message-ID, dates, size, part/attachment counts
- **Structure** — the MIME part tree with content-types, encodings, and sizes; for `.msg`, the MAPI property streams with names, types, and value previews
- **Delivery path** — the `Received:` hop chain, oldest first
- **Authentication** — SPF / DKIM / DMARC results from the headers (shown, not re-validated)
- **All headers** verbatim, plus the raw RFC 822 source

Everything in the panel is HTML-escaped and stays on your machine.

## Command line

```
inlook <file>         Open an .eml / .msg / .oft email file
inlook                Open the welcome screen / file picker
inlook register       Associate .eml/.msg/.oft with InLook   (Windows, elevated)
inlook unregister     Remove the file associations           (Windows, elevated)
inlook --version
inlook --help
```

## Updates

On Windows, **About → Check for updates** does a one-off check against GitHub and tells you if a newer version exists (it never downloads or installs anything). See [Installation](Installation) for how to upgrade, and [Security & privacy](Security-and-Privacy#privacy-offline-by-default) for what the check does and does not do.
