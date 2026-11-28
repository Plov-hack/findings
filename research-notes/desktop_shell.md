# Desktop Shell: Notch "Dynamic Island" Widget on macOS, plus Windows and Linux Equivalents

Research date: Sat 28 Nov 2026. GitHub numbers (stars, license, last push) come from the GitHub search API on 28 Nov 2026. Items marked "background knowledge" were not re-verified this session; the team should check them in code or docs before relying on them.

## 1. How do macOS notch / Dynamic Island apps work technically?

### Takeaway
A notch app is a borderless, transparent, non-activating window (usually an `NSPanel`) that sits above the menu bar, centered on the notch. It draws a black shape that looks like the notch growing, and SwiftUI springs animate the expand and collapse. Notch geometry comes from `NSScreen` (`safeAreaInsets` and `auxiliaryTopLeftArea`/`auxiliaryTopRightArea`, macOS 12+). Macs without a notch and external displays need a fallback: a fake notch, a floating pill, or a top bar.

### Cited Findings
- `NSScreen.auxiliaryTopLeftArea` is a read-only `NSRect?` (optional) on `NSScreen`, available since macOS 12.0. It gives the unobscured area to the left of the notch. `auxiliaryTopRightArea` is the mirror. — [Apple: auxiliaryTopLeftArea](https://developer.apple.com/documentation/appkit/nsscreen/auxiliarytopleftarea-uglc.md)
- Window levels stack from lowest to highest, and `mainMenu` is reserved for the app's main menu. Level stacking takes precedence over window order inside a level. — [Apple: NSWindow.Level](https://developer.apple.com/documentation/appkit/nswindow/level-swift.struct.md)
- Developers report that `level = .mainMenu + 1` alone did not work for full-screen content under the notch, and that Apple's docs on drawing next to the notch are unclear. — [Apple Dev Forums 716741](https://developer.apple.com/forums/thread/716741)
- macOS can push windows out of the menu-bar/notch region after a screen reconfiguration. Apps must re-apply their frame. — [Apple Dev Forums 728504](https://developer.apple.com/forums/thread/728504); [Apple Dev Forums 698313](https://developer.apple.com/forums/thread/698313)
- An old (2005) Cocoa thread notes that Activity Monitor's floater used level 25 (`NSMainMenuWindowLevel + 1`). This is old information. — [cocoa-dev 2005](https://lists.apple.com/archives/cocoa-dev/2005/May/msg01431.html)
- NotchDrop (MIT) creates a `NotchWindow` with `styleMask: [.borderless, .fullSizeContentView]`. Its frame is a 200 pt tall strip across the full screen width at the top. The notch rect is centered: `x = screen.frame.origin.x + (screen.frame.width - notchSize.width) / 2`. On screens without a notch (`notchSize == .zero`) it falls back to a fake 150×28 notch. It does not observe display changes. Level and collection behavior live in the `NotchWindow` subclass, which was not fetched. — [NotchDrop NotchWindowController.swift](https://raw.githubusercontent.com/Lakr233/NotchDrop/main/NotchDrop/NotchWindowController.swift)
- Coucou (MIT) uses "a borderless `NSPanel` hugging the notch," driven by a state machine `hidden → petit → home`. On Macs without a notch, the mascot sits in a bar at the top of the screen. The mascot is drawn procedurally in SwiftUI `Canvas` + `TimelineView` at 60 fps with spring animations. It does not use Rive or Lottie. — [Coucou README](https://github.com/Louis-CFM/coucou)
- DynamicNotchKit (MIT, macOS 13+) draws a custom window over the notch and handles insets and safe areas. A `.floating` style is applied automatically on Macs without a notch. API: `let notch = DynamicNotch { ContentView() }; await notch.expand()`. There is also a `DynamicNotchInfo(icon:title:description:)` preset. — [DynamicNotchKit README](https://github.com/mrkai77/DynamicNotchKit)

### Inferences
- Standard recipe (background knowledge; check it against the boring.notch or DynamicNotchKit source before copying):
  - `NSPanel` subclass with `styleMask = [.borderless, .nonactivatingPanel]`, plus `isOpaque = false`, `backgroundColor = .clear`, `hasShadow = false`, `isMovable = false`.
  - `level` above the menu bar, for example `.mainMenu + 3` or `.statusBar + n`. The forum reports show `+1` can be too low.
  - `collectionBehavior = [.canJoinAllSpaces, .stationary, .fullScreenAuxiliary, .ignoresCycle]`. This makes the panel show on every Space and over full-screen apps, and keeps it out of Cmd-Tab and Mission Control cycling.
  - Override `canBecomeKey` to return `true` only while a question card needs keyboard input. Otherwise the panel never steals focus from the user's app.
- Notch geometry (background knowledge):
  - notch height = `screen.safeAreaInsets.top`.
  - notch width = `screen.frame.width - auxiliaryTopLeftArea!.width - auxiliaryTopRightArea!.width`.
  - Both auxiliary rects are `nil` on displays without a notch. That includes external monitors and the built-in screen in clamshell mode. The optional type in Apple's docs is consistent with this.
- Pick the screen with `NSScreen.screens.first { $0.safeAreaInsets.top > 0 }`. Fall back to `NSScreen.main` with a floating pill, as DynamicNotchKit's `.floating` style and Coucou's top bar do.
- Re-run the layout on `NSApplication.didChangeScreenParametersNotification`, because of the repositioning reports above. NotchDrop skips this, which is a known weakness.
- Hover-to-expand (background knowledge):
  - Keep the window at the expanded size. Make only the drawn pill hit-testable, or toggle `ignoresMouseEvents` by checking `NSEvent.mouseLocation` against the notch rect with a timer or a global `mouseMoved` monitor.
  - Animate with `withAnimation(.spring(response: 0.35, dampingFraction: 0.8))` on a `@State` expanded flag.
  - Shape the pill as a `RoundedRectangle` or a custom `Shape` with concave top corners, so it reads as the notch growing.
  - Use `matchedGeometryEffect` to morph the compact pet into the expanded card.
- Full-screen apps: with `.fullScreenAuxiliary` the panel can show over a full-screen app. The menu bar is hidden there, so the notch area is plain black and the pill blends in. Without that flag the panel disappears when the user enters full screen.

### Gaps
- I did not fetch boring.notch's window class. Its exact `level` and `collectionBehavior` values are unverified (GPL code, so study it but do not copy it).
- No authoritative Apple doc explains how stage manager, or "Displays have separate Spaces" turned off, interacts with notch panels.

## 2. Which open-source projects can be reused or studied?

### Takeaway
The best template for this exact product is **Coucou** (MIT code, 7.5k stars, pushed today). It already ships a cute mascot in the notch that approves agent permission requests on macOS, with a Tauri 2 version for Windows and Linux. However, its mascot art, name and sounds are all-rights-reserved, so borrow the architecture and code, not the assets. For a reusable Swift notch window, use **DynamicNotchKit** (MIT) or **NotchDrop** (MIT). Use **boring.notch**, **Atoll** and **notchi** (all GPL-3.0) only for reading, never for copying, unless the whole repo goes GPL.

### Cited Findings
Mac notch apps and libraries (stars and last push as of 28 Nov 2026):

| Repo | License | Stars | Last push | Lang | What to borrow |
|---|---|---|---|---|---|
| [Louis-CFM/coucou](https://github.com/Louis-CFM/coucou) | MIT code; assets © all rights reserved | 7,491 | 2026-11-28 | Swift + Tauri 2 (Rust/TS) | Whole architecture: native NSPanel on Mac, Tauri 2 on Win/Linux, hook relay over Unix socket / named pipe, fail-open approvals, procedural pet |
| [TheBoredTeam/boring.notch](https://github.com/TheBoredTeam/boring.notch) | **GPL-3.0** | 11,490 | 2026-11-28 | Swift | Study the hover/expand UX and the notch shape. Do not copy (GPL). |
| [Ebullioscopic/Atoll](https://github.com/Ebullioscopic/Atoll) | **GPL-3.0** | 5,370 | 2026-11-28 | Swift | "Dynamic Island for macOS"; study only |
| [wxtsky/CodeIsland](https://github.com/wxtsky/CodeIsland) | MIT | 2,602 | 2026-10-28 | Swift | Status, approvals and replies for 30+ coding agents in the notch |
| [farouqaldori/vibe-notch](https://github.com/farouqaldori/vibe-notch) (formerly **Claude Island**) | Apache-2.0 | 2,533 | 2026-04-20 | Swift | Hooks in `~/.claude/hooks/` send state over a Unix socket; the notch expands with approve/deny buttons; macOS 15.6+ |
| [Lakr233/NotchDrop](https://github.com/Lakr233/NotchDrop) | MIT | 2,133 | 2026-05-18 | Swift | Small, readable notch window + view model; fake-notch fallback |
| [saif0200/notchprompt](https://github.com/saif0200/notchprompt) | MIT | 1,405 | 2026-03-25 | Swift | Simple notch overlay (teleprompter) |
| [sk-ruban/notchi](https://github.com/sk-ruban/notchi) | **GPL-3.0** | 1,052 | 2026-11-27 | Swift | Notch app for Claude Code/Codex; study only |
| [adamlyttleapps/notchy](https://github.com/adamlyttleapps/notchy) | MIT | 721 | 2026-03-29 | Swift | Small reference |
| [MioMioOS/MioIsland](https://github.com/MioMioOS/MioIsland) | "Other" (NOASSERTION) | 547 | 2026-10-13 | Swift | Agent approvals from the notch; license unclear, avoid copying |
| [mrkai77/DynamicNotchKit](https://github.com/mrkai77/DynamicNotchKit) | MIT | 486 | 2026-11-21 | Swift (SPM) | Drop-in notch window library, macOS 13+, auto `.floating` on non-notch Macs |
| [cshariq/Sapphire](https://github.com/cshariq/Sapphire) | **AGPL-3.0** | 432 | 2026-11-27 | Swift | Avoid |
| [akalikbergenov/cyclop](https://github.com/akalikbergenov/cyclop) | MIT | 395 | 2026-10-28 | Swift 6/SwiftUI | "Zero dependencies, no permissions" notch app; clean modern reference |
| [ericjypark/codex-island](https://github.com/ericjypark/codex-island) | MIT | 369 | 2026-10-23 | Swift | Usage limits in the notch |
| [realfishsam/agent-notch](https://github.com/realfishsam/agent-notch) | MIT | 314 | 2026-07-21 | Swift | "Open-source alternative to vibe-island" |
| [michalstrnadel/AgentBar](https://github.com/michalstrnadel/AgentBar) | MIT | 16 | 2026-11-23 | Swift | Approve agent permission prompts from the menu bar or an island under the notch |
| [aarvnd/notchbuddy](https://github.com/aarvnd/notchbuddy) | MIT | 3 | 2026-10-19 | Swift + Tauri | Notch on Mac, "top of the screen on Windows" via Tauri |

(Sources: GitHub search API results for each linked repo, 28 Nov 2026.)

Coucou technical details:
- **Stacks:** native Swift 6/SwiftUI/AppKit on macOS with "zero third-party dependencies." Windows and Linux use a Tauri 2 app (Rust + TypeScript); the Windows mascot is drawn with Canvas 2D. — [Coucou README](https://github.com/Louis-CFM/coucou)
- **Hook transport:** on macOS, an `nb-hook` script forwards hook events to the app over a Unix socket and waits for the user's click for approvals. Windows uses `coucou-hook.exe` over a named pipe. Linux uses a Unix socket in `$XDG_RUNTIME_DIR`. The design is fail-open: "If Coucou isn't running, the hook exits immediately." — [Coucou README](https://github.com/Louis-CFM/coucou)
- **Builds:** macOS needs macOS 15+, Xcode 16+ and XcodeGen. Windows needs Rust, Node 20+ and MSVC (`npm install && npm run pack`). Linux adds WebKitGTK, gtk-layer-shell and appindicator dev packages. — [Coucou README](https://github.com/Louis-CFM/coucou)
- **License split:** code is MIT, but the name, Mochi character, icon and sounds are "© Louis Raillé, all rights reserved" (`LICENSE-ASSETS.md`). — [Coucou README](https://github.com/Louis-CFM/coucou)

### Inferences
- GPL contamination applies only if code is copied or linked. Reading boring.notch to learn its UX is fine. Copying its Swift files would force the team's public repo to GPL-3.0, which may conflict with whatever license the distil labs model or other dependencies use.
- The fastest legal path on Mac is one of two:
  - Add DynamicNotchKit (MIT) via SPM and write your own SwiftUI views.
  - Lift NotchDrop's (MIT) window and controller pattern, and add a screen-change observer.
- Keep the MIT/Apache notices in a `THIRD_PARTY_NOTICES` file.
- Coucou's "hook waits for the click, then answers" pattern maps directly onto this project. The agent core blocks on an `ask` event until the widget replies, with a timeout and a default answer (fail-open or fail-safe, depending on the action).

### Gaps
- No repo literally named "claude-island" turned up. The well-known one was renamed to vibe-notch, which still uses `ClaudeIsland` folders.
- I did not inspect the vibe-notch or CodeIsland source to confirm their socket protocol formats.

## 3. Windows: top-center always-on-top overlay and toasts with buttons

### Takeaway
A Windows "island" is a borderless, transparent, topmost, taskbar-hidden, non-focusable window centered at the top of the primary monitor. It is click-through outside the pill. Tauri 2 covers all of this from the shared web UI. Native C# options (WPF/WinUI 3) exist as references. Toast buttons from Tauri are only partly supported, so put interactive questions in the widget and use toasts as passive alerts.

### Cited Findings
- Tauri 2 window API:
  - `setAlwaysOnTop(bool)` needs the `core:window:allow-set-always-on-top` permission, which is not in the default set.
  - `setIgnoreCursorEvents(bool)` turns cursor events off or on (click-through).
  - `setSkipTaskbar(bool)` is unsupported on macOS.
  - `setFocusable(bool)` exists (macOS caveat: a window that is already focused can't be unfocused this way).
  - `setVisibleOnAllWorkspaces(bool)` is unsupported on Windows.
  - `setShadow(false)` has no effect on decorated windows on Windows, and `true` adds a 1px border plus rounded corners on undecorated windows on Win11.
  - `WindowOptions.transparent` makes the window transparent; on Windows, `noRedirectionBitmap` helps avoid a white flash.
  - `backgroundColor` alpha is ignored on Windows.
  — [Tauri v2 Window API](https://v2.tauri.app/reference/javascript/api/namespacewindow/)
- Coucou's Windows/Linux build is a transparent, always-on-top Tauri 2 window that "never steals focus." Its Windows installer "isn't code-signed yet," so SmartScreen warns on first run. — [Coucou README](https://github.com/Louis-CFM/coucou)
- Native Windows island projects (28 Nov 2026):
  - [MoFeng2223/BrimDeck](https://github.com/MoFeng2223/BrimDeck): Apache-2.0, 1,026 stars, C#, pushed 2026-11-28.
  - [FlorianButz/DynamicWin](https://github.com/FlorianButz/DynamicWin): CC-BY-SA-4.0 (share-alike, so avoid copying), 667 stars, last push 2025-10-22 (older).
  - [Fuwni/dynamic-island-windows](https://github.com/Fuwni/dynamic-island-windows): MIT, WPF, 138 stars.
  - [maximilian467/Developer-Island](https://github.com/maximilian467/Developer-Island): MIT, WinUI 3, Claude Code/Codex usage, 61 stars.
  - [rishii-hub/crest](https://github.com/rishii-hub/crest): MIT, WPF, 44 stars.
  - [JudeKwong/WinIslands](https://github.com/JudeKwong/WinIslands): MIT, 79 stars.
  - [luolangaga/WinLand](https://github.com/luolangaga/WinLand): WinUI 3/.NET 10, no license, so do not copy.
  — (GitHub search API, 28 Nov 2026)
- Toast action buttons:
  - The official Tauri v2 notification plugin documents action types and `onAction`. A changelog entry reports desktop action clicks via `onAction`/`RustNotification::on_action`, but desktop button support is inconsistent across sources and versions. — [Tauri notification plugin](https://v2.tauri.app/plugin/notification); [changelog](https://v2.tauri.app/release/notification/all-versions/)
  - The community crate `tauri-plugin-notifications` (Choochmeque) claims native Windows toasts with actions and hero images when the default `notify-rust` backend is disabled. — [tauri-plugin-notifications](https://github.com/Choochmeque/tauri-plugin-notifications)
  - The low-level `tauri-winrt-notification` crate has a toast builder with buttons. — [tauri-winrt-notification docs](https://docs.rs/crate/tauri-winrt-notification/0.7.2/source/src/lib.rs)
  - In Electron, Windows toast buttons only support the "protocol" activation type (2022 article, older). — [sipgate blog](https://sipgate.de/blog/how-to-create-native-notifications-with-action-buttons-on-windows-for-your-electron-app)

### Inferences
- Windows layout: put the pill at `x = (monitor.width - w) / 2`, `y = 0` (or 4–8 px down) on the primary monitor. Read the monitor with Tauri's `primaryMonitor()` and account for `scaleFactor`.
- Click-through: a fixed-size transparent window with `setIgnoreCursorEvents(true)` while collapsed. A Rust-side loop polls the global cursor position (~30–60 Hz) and, when the cursor enters the pill rect, calls `set_ignore_cursor_events(false)` and expands. Reverse it on leave. This avoids animating window resizes, which jank in webviews. (Inference; the polling helper is not verified in Tauri docs.)
- Topmost windows sit under exclusive-fullscreen games and some UAC/secure-desktop prompts. This is fine for a demo (background knowledge).
- Toasts need an AppUserModelID / Start-menu shortcut to show reliably. Running unpackaged during dev may show nothing or a generic title. Install via the Tauri NSIS/MSI bundle for the demo. (Background knowledge, consistent with the search summary's note on installer registration.)
- Recommendation: use toasts only for "agent finished / went offline / queued N requests," with no buttons. All permission and multiple-choice answers go through the widget, so a single code path works on all 3 OSes.

### Gaps
- I did not confirm which exact Tauri notification plugin version makes action buttons work on Windows desktop. A 15-minute spike would settle it.
- No measured memory figures for Tauri vs Electron overlays on Windows were found this session.

## 4. Linux: X11 vs Wayland and a realistic fallback

### Takeaway
On X11 (and XWayland) a top-center, always-on-top, click-through window works like on Windows. On Wayland, regular `xdg-shell` clients can't position themselves or force always-on-top. The proper tool is `wlr-layer-shell` (via gtk-layer-shell), which works on wlroots compositors (Sway, Hyprland) but is missing or experimental on GNOME. For a 20-hour build, the safe options are: run under X11/XWayland (`GDK_BACKEND=x11`), or degrade to a normal floating window plus tray plus notifications.

### Cited Findings
- Coucou on Linux/Wayland renders the island as a gtk-layer-shell overlay anchored to the top edge, with click-through done through the input region. The Linux build needs gtk-layer-shell and appindicator dev packages. — [Coucou README](https://github.com/Louis-CFM/coucou)
- GNOME's Mutter has historically not implemented `wlr-layer-shell`; there is an open request to implement it. — [GNOME mutter issue 973](https://gitlab.gnome.org/GNOME/mutter/-/issues/973)
- Sources conflict on current status:
  - One guide says Mutter 47 added experimental layer-shell and GNOME 49 moved it closer to mainline. — [awob GNOME guide](https://jmylchreest.github.io/awob/getting-started/gnome)
  - A report from a GNOME 50.1 system says GNOME and KDE lack wlr-layer-shell and the app fell back to a normal floating window. — [Vesktop-Overlay issue](https://codeberg.org/Fel/Vesktop-Overlay/issues/1)
  - Rofi 2.0 crashes on GNOME Shell 48 Wayland due to missing layer shell. — [Rofi discussion 2230](https://github-users.yhajoa.workers.dev/davatorium/rofi/discussions/2230)
- Tauri 2 limitations on Linux: `setShadow`, `setEffects` and `windowEffects` are unsupported. — [Tauri v2 Window API](https://v2.tauri.app/reference/javascript/api/namespacewindow/)
- gtk4-layer-shell exists for GTK4 apps. — [gtk4-layer-shell](https://github.com/ainola/gtk4-layer-shell)

### Inferences
- The KDE claim in the Vesktop report conflicts with background knowledge that KWin has supported layer-shell for several Plasma releases. Treat KDE as "probably works, test it."
- Tauri 2 on Linux uses GTK3 + WebKitGTK, so the Coucou route is the `gtk-layer-shell` (GTK3) crate on the Tauri window's `gtk::ApplicationWindow`. That is nontrivial Rust; budget 3–4 hours or skip it.
- Recommended tiers for Linux:
  1. X11 session, or launch with `GDK_BACKEND=x11` under XWayland: the same code path as Windows (always-on-top + position + click-through).
  2. Wayland on wlroots/KDE: optional gtk-layer-shell (stretch goal).
  3. GNOME Wayland: a normal undecorated floating window, a tray icon (needs the AppIndicator GNOME extension, background knowledge), and libnotify notifications via Tauri's notification plugin (`notify-rust` backend).
- Demo on Ubuntu using an "Ubuntu on Xorg" login, or run the app with `GDK_BACKEND=x11`, so the Linux story shows the same pill.

### Gaps
- No primary-source confirmation of Mutter's exact layer-shell status in GNOME 49/50 (sources disagree).
- A GNOME Shell extension (GJS) could draw a true top-center island on GNOME, but no cost or feasibility data was found this session. Writing one is likely out of scope for 20 hours.

## 5. Cross-platform framework choice and recommended architecture

### Takeaway
Use a **local agent-core process** (owns the router model, swarm, SMS fallback and queue) that exposes a small JSON event protocol on `127.0.0.1` (WebSocket). Put thin UI shells on top. The default plan for a web-tech team is **one Tauri 2 app on all 3 OSes**. On macOS it gets a small native tweak (via `tauri-nspanel` or a few lines of objc2) to become a non-activating panel above the menu bar, centered on the notch. If someone on the team writes Swift, swap the Mac shell for a native SwiftUI + DynamicNotchKit app on the same protocol, which is Coucou's proven split. Electron and Flutter add cost without adding notch capability.

### Cited Findings
- Coucou proves the split approach in production: native Swift/AppKit `NSPanel` on Mac, a Tauri 2 transparent always-on-top window on Windows/Linux, and gtk-layer-shell on Wayland, all fed by local IPC (Unix socket / named pipe). — [Coucou README](https://github.com/Louis-CFM/coucou)
- `tauri-nspanel` lets Tauri v2 apps create or convert windows into macOS `NSPanel`s (`PanelBuilder`, `PanelLevel::Floating`, `show_and_make_key()`, mouse enter/exit tracking). It is dual-licensed Apache-2.0/MIT on the v2.1 branch, and the branch install tracks the latest commit rather than a crates.io release. The README does not document levels above the menu bar or `collectionBehavior`. — [tauri-nspanel](https://github.com/ahkohd/tauri-nspanel)
- Tauri 2 window primitives needed (transparent, always-on-top, ignore cursor events, focusable, skip taskbar, visible on all workspaces except on Windows) are documented. — [Tauri v2 Window API](https://v2.tauri.app/reference/javascript/api/namespacewindow/)
- aarvnd/notchbuddy (MIT) uses the same Swift-on-Mac, Tauri-on-Windows split. — [notchbuddy](https://github.com/aarvnd/notchbuddy)

### Inferences
Framework comparison for this use case (mostly background knowledge plus the findings above):

| | Tauri 2 | Electron | Flutter desktop | Native Swift + shared core |
|---|---|---|---|---|
| Transparency | Yes; on macOS needs `macOSPrivateApi: true` in config (background knowledge) | Yes (`transparent: true`) | Needs plugins (`window_manager`, `flutter_acrylic`); rougher | Best |
| Always-on-top above menu bar (Mac) | Needs native tweak (nspanel/objc2) | `setAlwaysOnTop(true, 'screen-saver')` + `setVisibleOnAllWorkspaces(true, {visibleOnFullScreen: true})` (background knowledge) | Plugin, limited | Full control |
| Click-through | `setIgnoreCursorEvents` (no hover forwarding; poll the cursor) | `setIgnoreMouseEvents(true, {forward: true})` forwards mouse-move (background knowledge) | Plugin-dependent | `ignoresMouseEvents` / hit-testing |
| Bundle / RAM | Small (system webview), typically a few MB | ~100 MB+ bundle, high RAM (ships Chromium) | Medium | Smallest |
| Native API access | Rust plugins, `objc2`, `windows` crate | Node native addons, harder | Platform channels | Direct |
| Dev speed for a web team | High (same web UI everywhere) | Highest for JS-only teams | Low unless the team knows Dart | Low unless someone knows SwiftUI |
| Linux Wayland overlay | gtk-layer-shell possible (Coucou does it) | Poor | Poor | n/a |

Recommended architecture (ship all 3 OSes in ~20 h with 1–2 UI people):

```
agent-core (Python or Rust; owns the distilled router + llama.cpp/Ollama, swarm, SMS, queue)
   └─ ws://127.0.0.1:<port>/ui  (JSON events; token in a local file for auth)
        ├─ Tauri 2 widget (Win/Linux/macOS): React/Svelte + Canvas/CSS sprite pet
        │     macOS-only Rust: NSPanel, level above menu bar, canJoinAllSpaces|fullScreenAuxiliary,
        │                      frame = notch rect from NSScreen; cursor-poll hover
        └─ (optional) SwiftUI + DynamicNotchKit shell on macOS, same protocol
```

Minimal protocol (one schema for every shell):
- core → UI: `{"t":"state","pet":"idle|thinking|searching|borrowing|offline|queued|error","detail":"..."}`
- core → UI: `{"t":"notify","id":"n1","title":"...","body":"...","level":"info|warn"}`
- core → UI: `{"t":"ask","id":"q1","kind":"permission|choice","title":"Use Lena's phone hotspot?","options":["Allow once","Always","Deny"],"timeout_s":60,"default":"Deny"}`
- UI → core: `{"t":"answer","id":"q1","choice":"Allow once"}`
- Fail-open/fail-safe like Coucou: if no UI is connected or the timeout hits, the core applies `default` and queues a notification.

Why a WebSocket server instead of only Tauri sidecar IPC:
- The core is likely Python (model tooling) and must also serve swarm peers.
- A WebSocket lets the SwiftUI shell, the Tauri shell and a browser debug page (`http://127.0.0.1:<port>`) all attach the same way.
- It also lets the core run headless on a phone or Raspberry Pi swarm node.

Mac notch in Tauri, concretely (background knowledge; verify while building):
- In `setup`, get the `NSWindow` pointer (`window.ns_window()`).
- Via `tauri-nspanel` or `objc2-app-kit`: set `level` to `NSMainMenuWindowLevel + 3`, set `collectionBehavior = canJoinAllSpaces | stationary | fullScreenAuxiliary | ignoresCycle`, and add the `nonactivatingPanel` style.
- Compute the notch rect from `NSScreen` (see Q1) and set the frame. Remember Cocoa uses bottom-left origin, while Tauri positions are top-left.
- Draw the black pill in CSS with `border-radius` and concave top corners via an SVG mask.
- Animate width/height with CSS spring-like transitions or Framer Motion inside a fixed transparent window.

Pet animation:
- Use a sprite sheet with CSS `steps()`, or a small Rive/Lottie file, keyed by `pet` state.
- Coucou shows procedural Canvas drawing also works and avoids asset licensing.
- Do not reuse Coucou's Mochi (all rights reserved).

Known pitfalls:
- macOS transparent Tauri windows need `macOSPrivateApi` (not App Store safe; irrelevant for a hackathon).
- `setFocusable(false)` can't unfocus an already-focused window on macOS (Tauri docs).
- Retina scaling: mixing physical and logical coordinates in Tauri.
- Multiple monitors: pick the screen that has a notch, not `main`.
- macOS shoves windows out of the menu bar after display changes, so re-apply the frame (Apple forums).
- Windows white flash on transparent windows: use `noRedirectionBitmap` (Tauri docs).
- Wayland: no positioning (Q4).
- The widget must never steal focus while the user types elsewhere. Make it key only while a choice card with text input is open.

Suggested UI hour budget (inference):
- 0–2 h: protocol + mock core emitting fake events.
- 2–6 h: Tauri widget on Win/Linux (transparent pill, states, ask cards).
- 6–10 h: macOS notch placement + hover expand.
- 10–14 h: pet sprites/animations + notifications.
- 14–17 h: tray, hotkey, autostart.
- 17–20 h: demo builds on the actual demo laptops, buffer.
- Optional SwiftUI shell only if a Swift dev is idle after hour 10.

### Gaps
- No benchmark numbers this session for Tauri vs Electron RAM or bundle size in late 2026 (the table uses background knowledge).
- Whether `tauri-nspanel` exposes `collectionBehavior` and custom levels directly was not confirmed from its README. The fallback is raw `objc2` calls.
- Whether Tauri 2 offers a built-in global cursor-position API (for hover with click-through) was not verified. Crates like `device_query` or `mouse_position` can stand in.

## 6. Global hotkeys, menu-bar/tray, launch at login, signing/notarization for a demo

### Takeaway
Tauri 2 covers hotkeys, tray and autostart with official plugins on all 3 OSes. For the demo, avoid signing problems by **building on the demo machines**: locally built apps are not quarantined, so Gatekeeper does not block them. Otherwise expect Gatekeeper's "Open Anyway" flow on Mac and the SmartScreen "Run anyway" flow on Windows.

### Cited Findings
- Coucou's macOS releases are signed and notarized (the Homebrew cask installs the same build), but its Windows installer "isn't code-signed yet," so SmartScreen warns on first run. Linux releases ship `SHA256SUMS`. — [Coucou README](https://github.com/Louis-CFM/coucou)
- vibe-notch documents only `xcodebuild -scheme ClaudeIsland -configuration Release build` and does not mention signing or Gatekeeper. — [vibe-notch README](https://github.com/farouqaldori/vibe-notch)

### Inferences
Background knowledge, not re-verified this session.
- **Hotkeys:** `tauri-plugin-global-shortcut` (e.g. `CmdOrCtrl+Shift+Space` toggles the expanded island). Native Swift options are the `KeyboardShortcuts` package or `NSEvent.addGlobalMonitorForEvents`. A global key monitor that reads keystrokes needs Accessibility permission on macOS. Registered hotkeys via Carbon `RegisterEventHotKey` (which the shortcut libraries use) do not.
- **Tray / menu bar:**
  - Tauri 2 has a built-in tray icon API (`tray-icon` feature) with a menu (Show/Hide, Pause agent, Quit).
  - On macOS, set `LSUIElement`/`ActivationPolicy::Accessory` so there is no Dock icon.
  - On GNOME, tray icons need the AppIndicator extension.
- **Launch at login:** `tauri-plugin-autostart` (LaunchAgent on macOS, registry Run key on Windows, `.desktop` in `~/.config/autostart` on Linux). The native Swift option is `SMAppService.mainApp.register()` (macOS 13+). Skip it for the demo; mention it in the pitch.
- **macOS signing:**
  - Apple Silicon requires at least ad-hoc signing, which Xcode and `cargo`/Tauri builds apply automatically.
  - An app downloaded from GitHub gets the quarantine attribute. Since macOS 15 the Control-click "Open" bypass is gone, so the user must go to System Settings → Privacy & Security → "Open Anyway", or run `xattr -dr com.apple.quarantine /Applications/App.app`.
  - Building locally on the demo Mac avoids quarantine entirely. Notarization needs a paid Apple Developer account plus `notarytool`; skip it unless someone already has an account.
- **Windows:** unsigned `.exe`/`.msi` triggers SmartScreen ("More info → Run anyway"). Building on the demo PC, or running `npm run tauri dev`, avoids it. Install via the bundle at least once so toasts register.
- **Linux:** ship an AppImage (`chmod +x`) or `.deb`. No signing friction.
- **Demo hygiene:** on each demo laptop, pre-grant any macOS permissions (Accessibility, if used) the night before. Disable Focus/Do Not Disturb so notifications show. Have a fallback screen recording.

### Gaps
- I did not fetch the current Tauri plugin pages for global-shortcut and autostart, or Apple's Gatekeeper documentation, to confirm 2026-era details. The points above are background knowledge and should be checked quickly during setup.
