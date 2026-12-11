# Sid releases

Sid is a web browser with an agent built in. This repository holds its releases only: the app archives, their checksums and
the signature the app checks. The source is kept elsewhere.

**Sid updates itself from here.** Settings > About > **Check** looks at the [latest release](../../releases/latest) of this
repository, and nowhere else.

## Install

Open the [latest release](../../releases/latest) and download the file for your system:

| System | File |
| --- | --- |
| macOS, Apple silicon, macOS 13 or later | `SID-macos-arm64.dmg` |
| Windows, 64-bit | `SID-windows-x86_64.zip` |
| Linux, 64-bit | `SID-linux-x86_64.tar.gz` |

macOS on Apple silicon is the platform that is built and checked end to end. A release may hold the other archives too, and
the notes of each release say what it holds.

### macOS

Open the disk image and drag **SID** onto **Applications**.

Sid is signed with an Apple Developer ID and notarized by Apple, so it opens like any app.

Releases before the first notarized one (their notes say they are not notarized) are blocked on the first open ("Apple could
not verify…" or "is damaged"). Do one of these, once; afterwards Sid opens like any app:

- **macOS 15 or later:** open Sid, let it be blocked, then System Settings > Privacy & Security > Security > **Open Anyway**
  next to Sid, and confirm.
- **macOS 14 or earlier:** Control-click (right-click) Sid in Applications > **Open** > Open.
- **Any macOS, in Terminal:** `xattr -dr com.apple.quarantine /Applications/SID.app`

## Check your download

Each release lists a `SHA256SUMS` file. The line for your file must match:

```sh
shasum -a 256 SID-macos-arm64.dmg
```

Releases also carry `SHA256SUMS.sig`, an Ed25519 signature of `SHA256SUMS` made with Sid's release key. You do not need it to
install by hand. The app checks it before it installs an update, and refuses a release whose signature does not match the key
built into it.

## Updating and going back

- **Settings > About > Check** looks for a newer release and, after you confirm, downloads it, checks it against the signed
  checksums, and swaps it in when Sid quits. It starts again by itself.
- **Check for updates automatically** (off by default) looks at most once a day and only records what it found; it never
  downloads or installs anything.
- The copy an update replaces is kept beside the new one (`SID.app.previous`). **Go back to the previous version** in
  Settings > About restarts into it.

## Removing

Quit Sid and delete `SID.app`. Your profiles and history stay in `~/Library/Application Support/SID` on macOS until you
delete that folder too.
