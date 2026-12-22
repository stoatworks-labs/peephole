# Peephole

> **AI-assisted project.** This codebase was created with [Claude](https://claude.com/claude-code)
> (Anthropic), directed and reviewed by a human author.
> The design decisions, the testing and the verdicts below are mine.

A camera or capture card, full screen, in a browser tab or as a desktop app
that runs completely offline.

**<https://peephole.stoatworks-labs.com>** · [Desktop app](#desktop-app)

You've got a camera or an HDMI capture card plugged in and you want to *look at
it*: on a second screen, at the back of the room, on the laptop next to the desk.
OBS will do it, after a scene, a source, a preview, a projector output and a
window to hide. This is the same job with nothing in the way: open the page,
press Start, press Full screen.

Nothing's recorded or uploaded, and there's no account. The picture goes from the
device to the screen and stops there. No server is involved, and there's nothing
in this app that could send it anywhere. The desktop build goes further and
can't open a network connection at all.

The [project page](https://stoatworks-labs.com/software/peephole/) has the downloads and the user guide, and the hosted copy has a [page of its own](https://stoatworks-labs.com/web-tools/peephole/) on Stoatworks Labs.

<!-- downloads:start -->

## Download

**[v0.2.1](https://github.com/stoatworks-labs/peephole/releases/tag/v0.2.1)** — prebuilt for macOS, Windows and Linux. Pick your platform:

<details>
<summary><b>macOS</b> — Universal (Apple Silicon + Intel), Apple Silicon</summary>

| Build | Download | Size |
| --- | --- | --- |
| Universal (Apple Silicon + Intel) · .dmg disk image | [`peephole-0.2.1-macos-universal.dmg`](https://github.com/stoatworks-labs/peephole/releases/download/v0.2.1/peephole-0.2.1-macos-universal.dmg) | 224 MB |
| Apple Silicon · .dmg disk image | [`peephole-0.2.1-macos-arm64.dmg`](https://github.com/stoatworks-labs/peephole/releases/download/v0.2.1/peephole-0.2.1-macos-arm64.dmg) | 120 MB |
| Universal (Apple Silicon + Intel) · .zip archive | [`peephole-0.2.1-macos-universal.zip`](https://github.com/stoatworks-labs/peephole/releases/download/v0.2.1/peephole-0.2.1-macos-universal.zip) | 225 MB |
| Apple Silicon · .zip archive | [`peephole-0.2.1-macos-arm64.zip`](https://github.com/stoatworks-labs/peephole/releases/download/v0.2.1/peephole-0.2.1-macos-arm64.zip) | 120 MB |

</details>

<details>
<summary><b>Windows</b> — x64 & ARM64, x64, ARM64</summary>

| Build | Download | Size |
| --- | --- | --- |
| x64 & ARM64 · .exe installer | [`peephole-0.2.1-windows-setup.exe`](https://github.com/stoatworks-labs/peephole/releases/download/v0.2.1/peephole-0.2.1-windows-setup.exe) | 237 MB |
| x64 · .exe installer | [`peephole-0.2.1-windows-x64-setup.exe`](https://github.com/stoatworks-labs/peephole/releases/download/v0.2.1/peephole-0.2.1-windows-x64-setup.exe) | 122 MB |
| ARM64 · .exe installer | [`peephole-0.2.1-windows-arm64-setup.exe`](https://github.com/stoatworks-labs/peephole/releases/download/v0.2.1/peephole-0.2.1-windows-arm64-setup.exe) | 116 MB |
| x64 & ARM64 · portable .exe | [`peephole-0.2.1-windows-portable.exe`](https://github.com/stoatworks-labs/peephole/releases/download/v0.2.1/peephole-0.2.1-windows-portable.exe) | 216 MB |
| x64 · portable .exe | [`peephole-0.2.1-windows-x64-portable.exe`](https://github.com/stoatworks-labs/peephole/releases/download/v0.2.1/peephole-0.2.1-windows-x64-portable.exe) | 111 MB |
| ARM64 · portable .exe | [`peephole-0.2.1-windows-arm64-portable.exe`](https://github.com/stoatworks-labs/peephole/releases/download/v0.2.1/peephole-0.2.1-windows-arm64-portable.exe) | 106 MB |

</details>

<details>
<summary><b>Linux</b> — x64, ARM64</summary>

| Build | Download | Size |
| --- | --- | --- |
| x64 · .deb package (Debian/Ubuntu) | [`peephole-0.2.1-linux-amd64.deb`](https://github.com/stoatworks-labs/peephole/releases/download/v0.2.1/peephole-0.2.1-linux-amd64.deb) | 102 MB |
| ARM64 · .deb package (Debian/Ubuntu) | [`peephole-0.2.1-linux-arm64.deb`](https://github.com/stoatworks-labs/peephole/releases/download/v0.2.1/peephole-0.2.1-linux-arm64.deb) | 97 MB |
| x64 · .rpm package (Fedora/RHEL) | [`peephole-0.2.1-linux-x86_64.rpm`](https://github.com/stoatworks-labs/peephole/releases/download/v0.2.1/peephole-0.2.1-linux-x86_64.rpm) | 91 MB |
| ARM64 · .rpm package (Fedora/RHEL) | [`peephole-0.2.1-linux-aarch64.rpm`](https://github.com/stoatworks-labs/peephole/releases/download/v0.2.1/peephole-0.2.1-linux-aarch64.rpm) | 86 MB |
| x64 · AppImage | [`peephole-0.2.1-linux-x86_64.AppImage`](https://github.com/stoatworks-labs/peephole/releases/download/v0.2.1/peephole-0.2.1-linux-x86_64.AppImage) | 126 MB |
| ARM64 · AppImage | [`peephole-0.2.1-linux-arm64.AppImage`](https://github.com/stoatworks-labs/peephole/releases/download/v0.2.1/peephole-0.2.1-linux-arm64.AppImage) | 128 MB |

</details>

All builds, checksums and release notes: [github.com/stoatworks-labs/peephole/releases](https://github.com/stoatworks-labs/peephole/releases).

macOS builds are signed and notarised and open normally. The Windows builds are unsigned, so SmartScreen warns once.

<!-- downloads:end -->

## What it does that a bare `getUserMedia` page does not

- **Gives a capture card its real resolution.** A UVC card advertises a list of
  modes, and browsers pick a conservative default from it. Plug in a 1080p HDMI
  card and you get 640 × 480, with nothing on screen to say so. Peephole asks the
  device what it can do, offers those modes, and shows what the stream actually
  settled on. If you asked for 1080p and got VGA, it says so in the readout
  rather than leaving you to wonder why the picture is soft.
- **Keeps the screen awake.** A confidence monitor that dims after ten minutes
  doesn't inspire much confidence. Where the browser has the Screen Wake Lock
  API, the lock is held while a picture is up and re-taken when you come back to
  the tab (browsers drop it whenever the tab is hidden). Where it doesn't
  (Firefox, older Safari), the readout says the screen may still sleep rather
  than pretending otherwise.
- **Comes back to the same device.** The device and mode are remembered. Ids are
  rotated whenever you reset the site's camera permission, so the name is
  remembered too and used to find the same device again; if neither matches, it
  falls back to any camera and tells you which one rather than showing an error.
- **Says what went wrong in words.** "Something else usually has it: OBS, Teams,
  Zoom, or another tab of this page" beats `NotReadableError`.
- **Gets out of the way.** The bar docks to any edge of the screen (drag its
  handle, or pick under **Bar**). It auto-hides with the cursor after a couple
  of seconds of stillness, in full screen by default or always if you prefer,
  and **Hide** puts it away until you click the picture, press **H** or push the
  pointer against its edge. A knocked mouse doesn't bring a hidden bar back.

Mirror, rotate in quarter turns, and fit or fill. Keyboard: **F** full screen,
**M** mirror, **R** rotate, **C** fit/fill, **H** hide or show the bar.

## Desktop app

The same application, packaged with Electron for macOS, Windows and Linux. It
needs no network at all, not to install, not to run, not ever, which is what you
want on a machine on a show network with no route out, or one that just
shouldn't be talking to anything.

It isn't a wrapper around the website. There's no `localhost` server and no
hosted page being loaded; the bundle is served to the window over a registered
`app://` scheme from inside the application itself.

**Why Electron and not something lighter.** The mode picker is the reason this
tool exists, and it's built from `getCapabilities()`, which only Chromium
implements. A shell that used the system webview would give the real mode list
on Windows and a guessed ladder on macOS and Linux, so the same tool would
behave differently on each desk. Electron brings its own Chromium, so all three
platforms get the device's actual capabilities. Yes, that's a hundred-odd
megabytes to show you a camera. The mode list is worth it.

What the app has that the tab doesn't:

- **Full screen is the window**, not an element inside it, so nothing of the
  application is left around the picture. **Esc** leaves it.
- **The screen stays awake properly.** A power-save blocker held by the
  process, rather than the Screen Wake Lock API, which Firefox doesn't have at
  all and every browser drops the moment the window is hidden.
- **No permission theatre.** No https requirement, no padlock, and when access
  is refused the message names the operating system's own setting rather than
  an address bar the app doesn't have.
- **It keeps painting when it's behind something.** Chromium throttles an
  occluded window, and a confidence monitor is usually the window you're *not*
  looking at, so the app turns that off.

And what it leaves out on purpose: no updater, no telemetry, no analytics, no
crash reporting. The page is served a Content-Security-Policy with
`connect-src 'none'`, and the main process cancels every http/https/ws request
on top of that. Both halves are verified in the test run below.

### Installing

Downloads are on the [releases page](https://github.com/stoatworks-labs/peephole/releases).

Every platform gets a build that runs anywhere and a smaller single-architecture
one. If you'd rather not think about it, take the first column. The sizes are
in the [download list](#download) above.

| | Runs on anything | Smaller |
| --- | --- | --- |
| macOS | `macos-universal.dmg` | `macos-arm64.dmg`, Apple Silicon only |
| Windows | `windows-setup.exe` | `windows-x64-setup.exe` or `windows-arm64-setup.exe` |
| Linux | `linux-x86_64.AppImage` — nothing to install | `.deb` and `.rpm`, x64 and arm64 |

The Windows `-portable.exe` files are the same builds with no installer, for
running from a USB stick.

**The published macOS builds are Developer ID signed and notarised**, so they
open normally, with no quarantine step and no right-click-Open. A build you make
yourself with `npm run dist` is ad-hoc signed instead (that's what
`identity: '-'` in `electron-builder.yml` is for), and Gatekeeper refuses those
on first launch unless you strip the quarantine flag:

```bash
xattr -dr com.apple.quarantine /Applications/Peephole.app
```

Windows installers are unsigned, so SmartScreen will warn on first run.

macOS asks for camera access the first time the app opens, and Windows the first
time you press Start. If you say no, the app can't ask again. The setting then
lives in **System Settings ▸ Privacy & Security ▸ Camera** or **Settings ▸
Privacy & security ▸ Camera**, and the app says so when it's refused. On macOS
it also reminds you at launch until you turn it on or tell it not to.

## What it does not do

No recording, no snapshots, no streaming out, no audio. Those are all reasonable
things to want and all reasons to use something bigger: [OBS](https://obsproject.com)
for production, or [frame-ferret](https://github.com/stoatworks-labs/frame-ferret)
if what you actually want is a capture device on the network. This page is for
looking.

## Browser support

Any browser with `getUserMedia` on a secure page: Chrome, Edge, Safari and
Firefox, desktop or mobile. Two differences worth knowing:

| | Chromium | Safari | Firefox |
| --- | --- | --- | --- |
| Mode list from the device | ✅ real capabilities | ladder | ladder |
| Screen wake lock | ✅ | ✅ 16.4+ | ❌ — says so in the readout |

Where the device's own capabilities aren't available, the page offers a
standard ladder (2160p down to 480p) and asks for the mode you pick, and the
readout still reports what you actually got.

The page has to be served over **https** or from **localhost**, because browsers
won't give a camera to an insecure origin.

The [desktop app](#desktop-app) is the Chromium column on all three platforms,
and has no secure-origin question to answer.

## Verification status

Read this as the authority on what has actually been checked.

| | |
| --- | --- |
| Unit tests | ✅ 48, covering constraint shape, capability filtering, the remembered-device fallback, rotation maths, the wake-lock lifecycle and the desktop bridge |
| Driven end to end in a browser | ✅ against an injected `MediaStream` — device switch, mode change, mirror, rotate, fit/fill, keyboard, stop, settings surviving a restart, and the bar on all four edges (menu, handle drag, arrow keys), Hide and each way back, and auto-hide (*Always* windowed; *In full screen* and *Never* against a simulated full screen, since the pane refuses a real one) |
| Driven end to end in the **desktop app** | ✅ against Chromium's fake capture device — Start, the device picker built from real labels, a mode change to 1920 × 1080 confirmed at the `<video>` element, the readout, window full screen through the shell, and settings persisting on the `app://` origin |
| The app cannot reach the network | ✅ `fetch` and an `<img>` to an https origin both refused from inside the page; a navigation away from `app://` refused by the main process |
| Against a **real camera** | ⚠️ **not yet, in either shape** — the automated browser this was built in blocks camera access by policy |
| Against a **real capture card** | ⚠️ **not yet, in either shape** |
| Full screen | ✅ in the desktop app (real window full screen) · ⚠️ in a browser, exercised only in a windowed pane |
| Packaging | ✅ all 16 artefacts cross-built from one Mac — macOS universal + arm64, Windows x64/arm64/combined, Linux AppImage + deb + rpm on both arches. The universal gate walks all 13 Mach-O files in the bundle; the `.dmg` mounts, verifies and carries the camera usage string |
| The Windows and Linux builds **running** | ⚠️ **not yet** — they package cleanly and the macOS one has been driven end to end, but nobody has launched the Windows or Linux artefacts on Windows or Linux |

The capture-card behaviour is what the tool is for, and it's the part that
hasn't met hardware. Chromium's fake device proves the code path (it does report
capabilities, it does renegotiate to 1080p, and the readout does follow), but a
fake device always gives you what you ask for, which is just what a real capture
card doesn't do. If you run it against a card, watch the readout: it should name
the card's real mode, and the warning should appear when you're handed something
smaller than you asked for. Do let me know how it goes.

## Building

```
npm ci
npm test          # vitest
npm run dev       # vite, on localhost
npm run build     # tsc -b && vite build, into dist/
```

`dist/` is a static bundle, so any web server will do, and `base` is relative so
it also works from a subdirectory or a folder on a show laptop.

### The desktop app

```
npm run electron:run     # build the shell and launch it
npm run dist             # installers for this platform, into dist-desktop/
npm run dist:win         # or :mac / :linux — electron-builder cross-builds
```

There's no dev server for the desktop shell, on purpose. The UI gets worked on
in a browser with `npm run dev`, and the app has one code path (built assets
over `app://`, with the network blocked), so it can't behave one way in
development and another way in the build that ships.

Four output directories, which is three more than is comfortable, so:

| | |
| --- | --- |
| `dist/` | the hosted site. **This is what wrangler uploads to Cloudflare.** |
| `out/` | the compiled main, preload and renderer |
| `dist-desktop/` | installers from `npm run dist` |
| `dist-release/` | installers from `scripts/release-local.sh`, which signs and notarises |

`scripts/release-local.sh` cuts a signed, notarised release from a Mac that has
a Developer ID; `.github/workflows/release.yml` does the same on a `v*` tag,
ad-hoc signed. Both leave `dist/` alone.

`build/icon.png` is generated: `npm run icon` draws it, and `npm run icon:check`
fails if the committed file is no longer what the code draws.

<!-- attributions:start -->
This project is built on other people's work — see [ATTRIBUTIONS.md](ATTRIBUTIONS.md).
<!-- attributions:end -->

## Licence

MIT. See [LICENSE](LICENSE).
