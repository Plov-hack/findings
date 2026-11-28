# Notch Pet Design for an Offline-First AI Agent (cute-but-cool companion, ~20 h build)

Research date: Sat 28 Nov 2026. Firecrawl credits ran out after three searches; the rest used WebSearch/WebFetch. Items marked "(older)" predate 2025. Items marked "(not fetched)" are standard references cited from background knowledge and should be spot-checked.

## 1. Precedents and lessons: what makes desktop/companion pets loved or hated

### Takeaway
Users hate a pet that interrupts without being asked, ignores dismissals, or talks down to them (Clippy). They love one that stays ambient, reacts to real events, can be muted or turned off, and does something useful. By late 2026 the "pet in the MacBook notch that mirrors a coding agent's state and lets you Allow/Deny from the notch" is a crowded, proven pattern (Notchi, Buddi, ClaudeNotch, CodeIsland, Notchy). The team should copy its interaction model and stand out on character and the offline/"borrowed signal" story.

### Cited Findings
**Clippy / Office Assistant (older, 1997–2007)**
- Clippy failed because it "interrupted people who hadn't asked for help". Steven Sinofsky later said deciding when to show the assistant was the hardest part, that the AI approach "proved inadequate at the time", and that triggering on "Dear" was a mistake. — [Aayush Jain, Why Clippy Failed](https://aayushjain.com/graveyard/clippy)
- The Bayesian help underneath came from Microsoft Research's Lumière project (Horvitz). The Office team instead used "a relatively simple rule-based system" to surface tips, and Horvitz's group was "concerned upon hearing this plan." — [Aayush Jain](https://aayushjain.com/graveyard/clippy)
- Luke Swartz's Stanford thesis (2003), "Why People Hate the Paperclip", combined theoretical, qualitative and quantitative methods to explain the negative response. — [Swartz thesis](https://xenon.stanford.edu/~lswartz/paperclip/paperclip.doc)
  - He argued the letter-writing prompt "breaks every relevant etiquette rule", ignored when interrupting is appropriate, and did not learn from dismissals.
  - Interviewed users said it suited beginners, not them.
  - Several other characters rated above Clippy in pre-release tests. — [Aayush Jain summarizing Swartz](https://aayushjain.com/graveyard/clippy)
- Illustrator Kevan Atteberry: people disliked Clippy "not because of what Clippy is, but how Clippy acts." — [Aayush Jain](https://aayushjain.com/graveyard/clippy)
- Timeline:
  - Office 97 shipped with Clippit as default on 16 Jan 1997.
  - Turned off by default in Office XP (announced 11 Apr 2001), as part of a $30M campaign that included a mock layoff notice for Clippy.
  - Office 2007 shipped without it on 30 Jan 2007. — [Aayush Jain](https://aayushjain.com/graveyard/clippy)
- Wikipedia sums up the criticism: interrupting users and advice not adapted to the situation. — [Wikipedia: Office Assistant](https://en.wikipedia.org/wiki/Office_Assistant)

**Tamagotchi (older, 1996)**
- Released 23 Nov 1996 in Japan.
- About 40M units sold in the original run; 98.1M for the brand as of 2025.
- Mechanics: Hunger, Happy and Training meters; droppings; sickness; death from neglect. Better care produces a better adult. — [Wikipedia: Tamagotchi](https://en.wikipedia.org/wiki/Tamagotchi)
- Downsides:
  - Many schools banned it.
  - Early pets could die in under half a day without care.
  - Children grieved dead pets.
  - Engagement came from responsibility, attachment ("connection, caring, and customization", per the Strong Museum) and a tiny three-button form factor. — [Wikipedia: Tamagotchi](https://en.wikipedia.org/wiki/Tamagotchi)

**Desktop Goose**
- Sam Chiet built it to "mildly inconvenience" the user and called it a "power fantasy for timid people".
- Fans call it cute and easy to mod.
- Complaints: it is intrusive, it tripped one user's antivirus, and it shows a "tip the goose" donation window after long use. — [Wired/LaptopMag/itch.io via search](https://laptopmag.com/news/i-let-the-goose-from-untitled-goose-game-rampage-all-over-my-desktop); [GamesRadar](https://gamesradar.com/untitled-goose-game-but-the-goose-wreaks-havoc-on-your-computer); [Comicbook](https://comicbook.com/gaming/news/untitled-goose-game-fan-app-brings-chaos-to-your-desktop)

**Neko/oneko and Shimeji (older)**
- oneko is listed as public domain in Debian's copyright file, but a later fork says no explicit license was stated and relicensed it under Artistic License 1.0, so licensing is inconsistent. — [Debian oneko copyright](https://metadata.ftp-master.debian.org/changelogs/main/o/oneko/stable_copyright); [glreno/oneko](https://github.com/glreno/oneko)
- Shimeji-ee source is New BSD; the original Shimeji (Yuki Yamada, Group Finity) is zlib/libpng; Shimeji Desktop (Windows, no Java) is GPLv3. — [shimeji-ee](https://github.com/gil/shimeji-ee); [shimeji-desktop](https://sourceforge.net/p/shimeji-desktop/)

**Coding-agent pets (2026, directly relevant)**
- **Claude Code "Buddy"** shipped as an April Fools 2026 terminal Tamagotchi. — [claudefa.st](https://claudefa.st/blog/guide/mechanics/claude-buddy); [Nicholas Rhodes](https://nicholasrhodes.substack.com/p/claude-buddy-terminal-tamagotchi-agentic-ai-dev-tools)
  - 18 species, 5 rarity tiers, shinies and stats.
  - Commands: `/buddy pet` (a 2.5 s floating-heart animation), `/buddy mute` (silences speech bubbles), `/buddy off`.
  - Buddi's README says Buddy was later removed and Buddi "replaces Anthropic's removed /buddy feature". — [Buddi via search](https://github.com/talkvalue/Buddi)
- **Notchi** (sk-ruban, about 1.1k stars, GPL-3.0) is a pixel-art mascot in the notch for Claude Code/Codex. — [notchi GitHub](https://github.com/sk-ruban/notchi); [Korben](https://korben.info/en/notchi-pixel-art-mascot-macbook-notch-claude-code.html)
  - Five states: idle, working, sleeping, compacting, waiting.
  - It reacts to thinking, working, permission requests, compaction, errors, completions, and session start/end, with one mascot per session.
  - Event sounds are optional and auto-mute when the terminal is focused.
  - Optional sentiment (happy/elated/sad/neutral/sob) needs your own Anthropic/OpenAI key and makes extra API calls.
  - Hooks send JSON over a Unix socket to an event parser that drives a state machine.
- **Buddi** is an ASCII buddy in the notch and a fork of Claude Island. — [Buddi GitHub](https://github.com/talkvalue/Buddi); [vibeisland roundup](https://vibeisland.app/best-ai-agent-notch-apps/)
  - Its animations follow Claude's activity: working, reading, sleeping, erroring.
  - You can approve or deny tool calls from the notch.
  - It auto-installs hooks and needs macOS 15+.
- **ClaudeNotch** puts Clawd on the left and task time on the right, with Allow/Deny buttons. — [ClaudeNotch](https://github.com/CraftStick/ClaudeNotch); [vibeisland](https://vibeisland.app/best-ai-agent-notch-apps/)
  - The notch "opens for what matters: a new task, a failure, Claude waiting for you, done."
  - The license is source-available and noncommercial.
- **CodeIsland** (MIT) has a pixel-cat companion, Buddy integration, 8-bit sound effects, and smart popup suppression: it only pops up for sessions you are not looking at. — [CodeIsland discussion](https://github.com/manaflow-ai/cmux/discussions/2607); [vibeisland](https://vibeisland.app/best-ai-agent-notch-apps/)
- **Notchy** shows an Allow/Deny island only "when Claude Code or Codex is genuinely blocked on a permission", and you can answer agent questions from the notch. — [notchy.dev](https://notchy.dev/)

**Duolingo**
- Duolingo drives its characters with Rive state machines and syncs mouth shapes to audio timing data. — [Duolingo blog: visemes](https://blog.duolingo.com/world-character-visemes)
- For the Lily video-call character, the state machine blends mouth, expression and camera in real time instead of pre-baking every reaction. — [Rive case study](https://rive.app/blog/duolingo-s-ai-powered-video-call-brings-lily-to-life)

### Inferences
**Love drivers**
1. The pet is opt-in, with mute and off controls (Buddy).
2. It reacts to real work, not random tips (Notchi, Buddi).
3. It does something useful, such as approve/deny or answer from the notch (Notchy, ClaudeNotch).
4. Its mischief stays mild and stays out of the way (Goose).
5. It shows care and attachment without punishment.
6. It is collectible or has a bit of personality.

**Hate drivers**
1. Unprompted interruptions.
2. It does not learn from dismissal.
3. It condescends to experts.
4. Guilt or death mechanics (Tamagotchi distress).
5. Hidden costs, nags or AV flags (Notchi's extra API calls; the Goose donation pop-up and antivirus trips).

**Rules for this product**
- The pet never initiates conversation.
- It expands the notch only for decisions or outcomes the user asked for.
- It never dies or gets sick from neglect.
- Every reaction is caused by a real agent event.
- It has a one-click mute and hide.

**Differentiation**
- Every 2026 notch pet mirrors a cloud coding agent. This one mirrors connectivity: local model vs borrowed signal vs SMS vs queued.
- That "network weather" is a fresh, demo-able story. Lean on it.

### Gaps
- No source was fetched on BonziBuddy. Background knowledge says it was adware/spyware bundled as a purple-gorilla assistant, with an FTC/COPPA settlement around 2004. Verify before citing.
- No sources were fetched on Apple Memoji/Live Activities design rules, recent AI companion devices (Rabbit R1, Friend pendant, Moflin), or Microsoft's 2025 Copilot avatar.
- No source was fetched on the "guilt-tripping Duo" notification meme.
- Buddi's license was not confirmed.

## 2. Character design for "cute but cool" at 24–64 px, and three concepts

### Takeaway
At notch scale, cuteness comes from baby-schema proportions: a big head and body blob, big low-set eyes, a tiny or absent mouth. "Cool" comes from restraint: a dark or monochrome look, one accent color, minimal confident motion, and dry humor. The eyes and one appendage (an antenna, ears, or a glow) should carry every state. Recommended hero: **Plovik**, a rice-grain sprite with a glowing carrot-strand antenna. It is the fastest to build (code-drawn SVG/SwiftUI shapes or 32 px pixel art), reads at 24 px, and its antenna is a natural connectivity indicator.

### Cited Findings
- Lorenz's baby schema (Kindchenschema): a larger forehead, round face, big eyes, chubby cheeks, small nose and mouth, and a large head on a small body. — [Wikipedia: Baby schema](https://en.wikipedia.org/wiki/Baby_schema)
  - Cuteness ratings track caregiving motivation (Glocker 2008).
  - fMRI links stronger baby schema to reward-area activation.
  - Gould showed Mickey Mouse was redrawn over time with a bigger head and eyes and a rounder forehead, making him "inoffensive" and more popular.
- Existing notch pets prove small-scale legibility works with very simple art:
  - Notchi uses Aseprite pixel sprites. — [notchi](https://github.com/sk-ruban/notchi)
  - Buddi uses ASCII. — [Buddi](https://github.com/talkvalue/Buddi)
  - ClaudeNotch uses Clawd. — [ClaudeNotch](https://github.com/CraftStick/ClaudeNotch)
- Rive recommends low vertex counts and avoiding clipping on the main artboard for performance. For swapping skins or icons, data-binding an artboard node "is the most performant way". — [Rive best practices](https://rive.app/docs/getting-started/best-practices)

### Inferences
**Small-size principles (design judgment)**
- **Silhouette first.** Fill the character solid and view it at 24 px. If you cannot tell it from a generic dot, add one unique appendage. Pick only one: an antenna, ears, or a tail glow.
- **Shape language.**
  - Circles and capsules read as friendly.
  - One sharp element reads as "cool", such as an antenna kink, a visor, or angular ears.
  - Avoid thin lines under 2 px at 1x.
  - Draw on an integer grid: 24×24 or 32×32 native, scaled 2x/3x for Retina, nearest-neighbor if pixel art.
- **Eyes do 80% of the emotion.** Two vertical pills give you these states with 1–4 px changes:
  - blink
  - happy squint `^ ^`
  - wide (alert)
  - half-lid (sleepy or thinking)
  - looking sideways (searching, or a neighbor device)
  - spiral or sweat drop (error)
  - Avoid X-eyes: they read as "dead", which breaks the never-dies rule.
- **Mouth optional.** A 1–2 px line or "o" for answering is enough.
- **Palette for a black notch.**
  - The body is light (warm off-white, e.g. #F4EDE0) so it pops on pure black.
  - One brand accent (carrot orange, e.g. #FF8A3D).
  - A small set of state accents: a cool cyan for "borrowed signal", amber for "queued", red-orange only for permission or error.
  - Every state also differs by shape or motion and by text, never by color alone (see section 6).
- **Cool, not cutesy.**
  - No constant bouncing.
  - Idle is near-still.
  - The humor is deadpan (a tiny sunglasses frame on a streak of successes, an eye-roll easter egg).
  - The voice is terse.
  - The notch is a black, terminal-ish space, so lean into a mono, pixel or neon-on-black aesthetic.

**Concept A: Plovik (recommended; nods to the Plov-hack org)**
- **Look.** A chubby, upright rice grain: a capsule body with slight squash, two pill eyes, blush dots. A single wiggly carrot-strand antenna on top with a glowing tip (plov has rice and carrots). An optional tiny cumin-seed freckle.
- **Personality.** A thrifty, unflappable neighborhood kid who "never wastes a grain". Calm and helpful, with deadpan pride when it answers locally ("cooked it at home").
- **Signature move ("borrowing a cup of rice from the neighbor").**
  1. The antenna stretches sideways toward the screen edge where the swarm peer is.
  2. A dotted line or "straw" links to a tiny ghost grain or device glyph.
  3. The antenna tip changes from orange to cyan and pulses as data flows.
  4. When done, Plovik gives a little nod or bow.
- **Fallbacks.**
  - SMS: the antenna curls into a little envelope.
  - Queued: Plovik sits in a tiny kazan (pot) with the lid on, steam ticking like a clock, and the queue count shows on the lid.
- **Build cost.** Lowest. It is a capsule plus ellipses plus a bezier antenna, so it can be fully code-drawn (SVG/CSS or SwiftUI `Shape`) with zero asset pipeline.

**Concept B: Lumo (firefly)**
- **Look.** A round, dark-navy body with oversized white eyes, tiny wings, and an abdomen lantern that is the connectivity light.
- **Personality.** Shy, nocturnal and quietly cool; communicates in blinks.
- **Lantern states.** Steady warm glow means local. Dim means offline. Slow breathing means queued.
- **Signature move.**
  1. A second, smaller firefly appears at the notch edge (the peer device).
  2. Both lanterns blink in sync three times, a nod to synchronous fireflies.
  3. A light trail arcs between them.
  4. Lumo's lantern takes on the borrowed color while searching.
- **Build cost.** Low. Most states are glow intensity and blink timing, which is cheap in CSS and SwiftUI. Risk: on a black notch the dark body vanishes and only the eyes and lantern read. That may be a feature ("eyes in the dark"), but test it.

**Concept C: Fenn (fennec fox with antenna ears)**
- **Look.** A big head and tiny body, with huge triangular ears that are its antennas (inner ear shows signal bars). An optional scarf or visor for "cool".
- **Personality.** A curious, slightly smug scout who hears everything nearby.
- **Ear states.**
  - Swivel-scan: searching for peers.
  - Droop: offline.
  - One ear up and twitching: listening.
- **Signature move.**
  1. Both ears swivel and lock toward the peer's side.
  2. Signal arcs fill the ears.
  3. A quick tail swish confirms the borrowed connection.
- **Build cost.** Medium-high. Animal features need more frames or rigging. It is the best "cool" silhouette at 24 px (ears) but the most art time.

**Pick:** Plovik for the hackathon. It has the best effort-to-charm ratio, a story hook (Plov-hack, "borrowing rice from the neighbor"), and is trivially themable per state. Optionally steal Lumo's lantern for Plovik's antenna tip.

### Gaps
- No sourced pixel dimensions were found for the MacBook notch or menu-bar height, or for Dynamic-Island-style overlays on Windows/Linux. Measure on target hardware.
- No user-testing data exists for any of the three concepts. Run a 5-person hallway test on Saturday evening ("what is it doing?" at 24 px).

## 3. State machine: agent states to pet animations, micro-interactions, annoyance limits

### Takeaway
Use one priority-ordered state machine driven by agent events, using the same hooks-to-parser-to-state-machine pattern as Notchi. Blocking states (permission, choice) override everything and are shown as text plus buttons; the pet only points at them. Ambient states change the pet but not the notch size. Add minimum dwell times and coalescing so the pet never flickers or nags.

### Cited Findings
- Notchi pipeline: hooks send JSON over a Unix socket to an event parser, which drives a state machine. Notchi has five states and reacts to permission requests, errors and completions. — [notchi](https://github.com/sk-ruban/notchi)
- ClaudeNotch opens only for what matters: a new task, a failure, waiting for you, or done. — [ClaudeNotch](https://github.com/CraftStick/ClaudeNotch)
- CodeIsland suppresses popups for sessions the user is already looking at. — [CodeIsland](https://github.com/manaflow-ai/cmux/discussions/2607)
- Notchy shows Allow/Deny only when the agent is "genuinely blocked". — [notchy.dev](https://notchy.dev/)
- Claude Buddy has a petting interaction with a 2.5 s floating heart, plus mute (no speech bubbles) and off. — [claudefa.st](https://claudefa.st/blog/guide/mechanics/claude-buddy)
- Clippy failed by ignoring dismissals and interrupting at the wrong moments. — [Aayush Jain](https://aayushjain.com/graveyard/clippy)
- Rive state machines pause themselves when nothing is looping, so idle states should be static, one-shot poses. — [Rive best practices](https://rive.app/docs/getting-started/best-practices)

### Inferences
**State table (priority 1 = highest; a higher-priority state preempts a lower one)**

| Prio | State | Trigger (event) | Pet animation and expression (Plovik) | Notch behavior and text | Loop? | Sound | Screen-reader label |
|---|---|---|---|---|---|---|---|
| 1 | needs_permission | Agent wants to search, borrow a peer, send SMS, or run a tool | Stands up, wide eyes, antenna forms a "?"; points at the buttons; gentle 1x hop on entry, then still | Expands. Plain-language request + **Allow / Deny** (+ "Always for this peer") + keyboard shortcuts. Stays until answered; never auto-approves | Static after entry | Single soft chime if app not focused | Announce: "Permission needed: use Anna's phone to search the web. Allow or Deny." |
| 1 | ask_choice | Agent asks a multiple-choice question | Holds up N tiny cards or grains; eyes glance between them; when hovering an option, the pet looks at it | Expands with numbered options (1–4 keys) | Static | Same chime | Announce question and options |
| 2 | error | Request failed or peer dropped | Sweat drop, eyes `> <` for 400 ms, then a small shrug; antenna sags | Compact text: "Couldn't reach peer, queued instead" + Retry | One-shot, then falls to the correct ambient state | None (or very soft low tick) | Announce short error |
| 3 | offline_queued | No internet, no peer; request queued | Sits in the kazan, lid on; steam ticks slowly; badge with queue count | Stays compact; badge "2 queued" | Slow loop ≤ 1 cycle / 4 s, or static under Reduce Motion | None | "Offline. 2 requests queued; will send when a signal is found." |
| 3 | offline_idle | No connectivity, nothing queued | Antenna droops, tip grey; eyes calm; occasional slow blink | Tiny "local only" glyph | Blink only | None | "Offline, answering locally" |
| 4 | searching_borrowed | Router chose web, via a swarm peer or SMS | **Signature move:** antenna stretches toward the peer side, cyan pulse travels along the dotted straw; SMS variant: envelope antenna | Compact: peer name ("via Anna's iPhone") | Loop while active | None | "Searching the web via Anna's iPhone" |
| 4 | searching_direct | Router chose web, own connection | Antenna tip cyan, small radar ripples | Compact: "web" glyph | Loop | None | "Searching the web" |
| 5 | answering_local | Router chose the local model; tokens streaming | Mouth "o"; antenna tip warm orange glow; tiny steam puff ("home-cooked") | Compact, optional live text | Light loop synced to token stream (cap 6–8 fps) | None | "Answering on device" |
| 6 | thinking | Router deciding, or model prefill | Eyes half-lid and look up; antenna sways slowly | Compact | Loop, but only shown if > 300 ms | None | "Thinking" |
| 7 | listening | Hotkey or voice active, user typing | One antenna wiggle; eyes widen slightly and face the user | Compact input affordance | Static | Optional mic-on tick | "Listening" |
| 8 | success | Answer delivered or queue drained | Happy squint `^ ^` + a small hop (200–400 ms); first queue-drain of the day gets a bow | Shrinks back after 2–3 s; "Answer ready" only if the app is unfocused | One-shot | Optional soft "pop" only if unfocused | Announce "Answer ready" only if unfocused |
| 9 | idle | Nothing happening | Near-still; blink every 4–8 s (randomized) | Collapsed | Blink only | None | "Plovik, idle, online" |
| 10 | sleeping / low_battery | No activity for 10 min, or battery < 20%, or Low Power Mode | Eyes closed, "z" every ~6 s; on low battery, curls up and stops all loops | Collapsed; low-battery glyph | Static under low battery | None | "Sleeping" / "Low battery: animations paused" |

**Transitions and timing**
- **Dwell and debounce.**
  - Do not show thinking unless it lasts more than 300 ms. Skip flash states.
  - Keep any ambient state for at least 600 ms before switching, to avoid flicker when the router decides quickly.
  - A one-shot reaction (success, error) plays fully (≤ 600 ms), then returns to the correct ambient state for current connectivity.
- **Coalescing.** If 5 queued requests drain at once, play one success, not five. Burst events become one reaction plus a counter.
- **Connectivity overrides the pet's "weather" layer.** Base posture (online, borrowed, offline) is independent from the activity layer (thinking, answering). Implement it as two orthogonal layers: Rive layers or blend, or two CSS classes. That avoids an N×M explosion.

**Micro-interactions**
- **Hover:** eyes track the cursor (2–3 positions are enough at 24 px). After 1 s of hover, show a tooltip with the state text.
- **Click:** expand the panel (history, queue, peers). Clicking the pet itself does a tiny squish, so it feels physical.
- **Petting:** a slow horizontal scrub across the pet (3+ direction changes in about 1.5 s) gives a happy squint and a floating heart for about 2.5 s, as in Buddy. Limit it to once per 30 s so it stays special.
- **Drag (floating-widget mode on Windows/Linux):** the pet dangles or stretches while dragged and lands with a squash. On the Mac notch, dragging a file onto the pet means "ask about this".
- **Easter eggs:**
  - Feed it a grain (drop a .txt) gives a happy munch.
  - Ten local answers in a row gives a sunglasses frame for 3 s.
  - Keep easter eggs rare and never blocking.

**Annoyance guardrails (hard rules)**
1. **No unsolicited speech or tips.** The pet never "suggests" anything that is not tied to a pending agent event. This is the Clippy rule.
2. **The notch expands only for:** permission, choice, error requiring action, or answer ready while unfocused. It never expands for ambient state changes. Suppress expansion when the user is already looking at the main app (as CodeIsland does).
3. **Idle fidgets.** Allow at most one non-blink idle fidget every 60–120 s (randomized), and none at all when on battery under 20% or under Reduce Motion.
4. **Sounds** are off by default except the permission chime, which is a toggle. Never play sounds when the app is focused (as Notchi does).
5. **Learn from dismissal.** If the user dismisses "answer ready" three times, stop showing it. Add an "always allow this peer" option so permission prompts do not repeat.
6. **One-click Mute** (keep the pet, kill sounds and bubbles) and **Hide** (status dot only), as Buddy does.
7. **No guilt.** The pet never gets sad because the user left. Sad or tired only means connectivity or battery, never the user's neglect.
8. **Time-box all loops.** A loop with no state change for 30 s decays to a static pose.

### Gaps
- No empirical data was found on optimal idle-fidget frequency or dwell thresholds. The numbers above are design defaults to tune in a hallway test.

## 4. Animation technology for a ~20-hour build (Rive vs Lottie vs sprites vs SVG/CSS)

### Takeaway
For one person with under 8 hours of asset time, a code-drawn vector pet (SVG + CSS, or SwiftUI shapes) or a small pixel sprite sheet beats Rive and Lottie. Both are cross-platform, almost free on CPU when idle, weigh only kilobytes, and are driven by a trivial `state -> class/animation` map. Choose Rive only if a team member already knows it: its state machine is the best tool for blended, layered character states, but **free-plan exports play a Rive splash screen** (which looks bad in a demo) unless someone pays for a seat. Use Lottie only for one-off flourishes such as success confetti, taken from LottieFiles' free library.

### Cited Findings
**Rive**
- The state machine lets designers build graphics that respond to input or data in real time. — [Rive vs Lottie (Rive blog)](https://rive.app/blog/rive-as-a-lottie-alternative)
- At runtime it "preemptively 'pause[s]' itself" when no looping or blending animation is active. Cache the parsed `.riv` file and reuse instances. You can `pause()` when offscreen. For low-end devices, load a reduced-motion or static artboard. — [Rive best practices](https://rive.app/docs/getting-started/best-practices)
- **Free plan:** "every plan can export for runtime", but on Free "exported files play a Rive splash screen"; paid plans remove it. Free is limited to three collaborative files. Cadet is reportedly $9/seat/month on annual billing (aggregator figure; verify on rive.app/pricing). — [Rive pricing](https://rive.app/pricing); [Rive export docs](https://rive.app/docs/editor/exporting); [frontdeskreview (aggregator)](https://frontdeskreview.com/software/design-tools/rive/)
- **Runtimes:** Web (JS/WASM), React, iOS/macOS (Apple runtime), Android, Flutter, React Native, Unity, Unreal. — [Rive pricing/integrations listing via search](https://rive.app/pricing)
- **Community and Marketplace files** are CC BY (4.0) and can be remixed into your account. Attribution to the original creator is required. — [Rive community docs](https://rive.app/docs/community/community-overview); [Rive marketplace docs](https://www.rive.app/docs/community/marketplace-overview)
- **File size claims are vendor-reported**: CARS24 cut files up to 90% (about 150 KB to about 15 KB) and Intercom halved file sizes after moving from Lottie. — [Rive blog](https://rive.app/blog/rive-as-a-lottie-alternative); [Intercom case](https://rive.app/blog/intercom-s-product-animation-evolution-embracing-rive)
- Rive warns that comparisons using unoptimized Lottie imports are skewed. — [Rive blog](https://rive.app/blog/why-importing-lotties-isn-t-the-workflow-rive-was-built-for)

**Lottie**
- Lottie is JSON; dotLottie (.lottie) zips the JSON and assets to cut size. — [LottieFiles: Lottie or Rive](https://lottiefiles.com/blog/working-with-lottie-animations/lottiefiles-or-rive)
- LottieFiles now offers a native State Machine in its web-based Lottie Creator, which narrows the interactivity gap. — [LottieFiles blog](https://lottiefiles.com/blog/working-with-lottie-animations/lottiefiles-or-rive)
- **Licensing:** free LottieFiles animations are under the Lottie Simple License. Commercial use is allowed and no attribution is required, though credit is encouraged. You may not scrape them to build a competing service. — [LottieFiles help](https://help.lottiefiles.com/hc/en-us/articles/900002438343-Can-I-use-a-free-animation-on-Lottiefiles-for-commercial-business-use); [License page](https://lottiefiles.com/free-animations/licence)
  - Conflict: a third-party blog says attribution is required. — [lilachbullock](https://www.lilachbullock.com/where-to-get-free-lottie-animations/)
  - Some premium or creator files carry other terms, so check each file. — [LottieFiles docs](https://docs.lottiefiles.com/en/integrations/after-effects/02_explore/premium-animations)

**Benchmark (older, Jan 2023, Sony Xperia Z3, React Native)**
- Lottie ran at about 17 FPS and Rive at about 60 FPS.
- Rive used less Java and native memory (12 vs 23 MB; 25 vs 49 MB) but more graphics memory (184 vs 123 MB).
- File size for the same animation: Lottie about 24 KB vs Rive about 2 KB.
- The stated memory totals do not add up, and the device is old. Treat it as directional only. — [Callstack](https://callstack.com/blog/lottie-vs-rive-optimizing-mobile-app-animation)
- No independent 2026 benchmark was found; benchmark your own files. — [search synthesis](https://dev.to/uianimation/rive-vs-lottie-for-saas-products-what-developers-should-know-7lj)

**AI-assisted sprite generation**
- PixelLab (2026) offers text-to-sprite, skeleton-based animation, 4- and 8-direction rotation, and tilesets. It has an Aseprite extension and an MCP connector usable from Claude Code or Cursor. Pricing is reported from about $12/mo, but sources conflict. — [pixellab.ai](https://pixellab.ai/); [knowara review](https://knowara.com/ai-tools/image/pixellab-review/); [cinevva comparison](https://app.cinevva.com/id/guides/ai-pixel-art-generators); [80.lv](https://80.lv/articles/easily-create-pixel-art-based-on-sketch-with-this-ai-tool-for-aseprite)
- Notchi's sprites were made in Aseprite. — [notchi](https://github.com/sk-ruban/notchi)

### Inferences
**Comparison for this product**

| | Code-drawn SVG/CSS (or SwiftUI shapes) | Pixel sprite sheet (PNG) | Rive | Lottie |
|---|---|---|---|---|
| Asset time for 12 states | ~3–5 h (shapes + keyframes) | ~4–7 h (≈40 frames at 32 px; faster with PixelLab + cleanup) | ~5–8 h if experienced; much longer if learning | ~6+ h in After Effects / Lottie Creator; good for flourishes only |
| File size | ~5–15 KB of code | ~20–80 KB PNG | Small `.riv` (KBs) + runtime (WASM ~hundreds of KB on web, unverified) | JSON tens of KB + player |
| Idle CPU/battery | ~0 when no CSS animation runs; transform/opacity animations are cheap | ~0 if the timer stops on static frames; run idle at 4–8 fps | Auto-pauses when nothing loops (docs); fine | Player ticks while playing; stop it when done |
| Driving from code | `data-state` attribute or CSS class / SwiftUI enum | `state -> {row, frames, fps, loop}` table | State machine inputs / data binding (cleanest for layered states) | Play segment by marker; Lottie Creator state machines are newer |
| Cross-platform (Mac notch + Win/Linux) | Excellent in a web view (Tauri/Electron); SwiftUI needs a port | Excellent everywhere (PNG) | Good (web + Apple runtimes) | Good (web + Apple) |
| Reduce Motion | Trivial (`prefers-reduced-motion` / `accessibilityReduceMotion`) | Swap to a single static frame per state | Load a static artboard (docs) | Show the first frame |
| Licensing gotchas | None | AI-tool ToS for outputs; check | Free-plan splash; community files CC BY (credit) | Simple License OK; verify per file |

**Recommended stack**
- **Default plan (8 h of asset work):**
  - Plovik as code-drawn SVG plus CSS keyframes in the widget's web view, with one `data-state` attribute set by the agent's event bus.
  - Two layers: `data-net="online|borrowed|sms|offline|queued"` and `data-activity="idle|listening|thinking|answering|success|error|permission|choice|sleep"`.
  - Eyes, antenna path, glow and badge are separate SVG groups, each with its own animation.
  - On a native SwiftUI Mac notch, the same shapes map to `Capsule`/`Ellipse`/`Path` with `.animation`, and you share the state enum.
- **Alternative if the designer loves pixel art:**
  - A 32×32 pixel sprite sheet (Aseprite/Piskel; optionally PixelLab for drafts), 2–6 frames per state, played with CSS `steps()` or a canvas, or SpriteKit/`TimelineView` on Mac.
  - Keep the antenna glow as a separate overlay so connectivity color is not baked into frames (halves the frame count).
- **Rive only if** someone already knows it and the team pays for one Cadet seat to remove the splash. Otherwise the demo shows Rive branding. Its state machine plus layers maps one-to-one to the two-layer design above.
- **Lottie:** pull one or two free LottieFiles flourishes (confetti on first queue drain, a signal-wave on peer found) under the Simple License, and credit the creators anyway.

**Asset-time budget (Plovik, SVG route)**
1. Base body, eyes and antenna: 1 h.
2. Eye set (blink, squint, wide, half, side, sweat): 1 h.
3. Antenna variants (droop, stretch-to-peer, envelope, "?"): 1.5 h.
4. Kazan/queue prop and badge: 1 h.
5. Hearts, steam, sparkles: 0.5 h.
6. Tuning timings and Reduce Motion static poses: 1.5 h.
7. Buffer: 1.5 h.

Total: 8 h.

**Battery rules**
- Never run a perpetual `requestAnimationFrame` or timer.
- Animate only on state change, with idle limited to blinks.
- Pause everything when the display sleeps, the widget is hidden or occluded, or Low Power Mode is on.
- Cap loops at 30 s (section 3).

### Gaps
- No 2026 independent CPU/battery benchmark was found for Rive, Lottie, CSS or sprites in an always-on macOS/Windows widget. Measure with Activity Monitor or Task Manager during the build.
- The Rive web runtime WASM size was not verified.
- PixelLab's output license/ToS and exact pricing were not verified.
- No sources were fetched on "free Rive community pets" suitable for this concept. Expect to remix and credit (CC BY), not drop in.

## 5. Sound and haptics

### Takeaway
Default to silence. Use one soft chime for permission/choice requests and an optional "answer ready" pop, only when the app is not focused. On Mac, use haptics only as confirmation of the user's own trackpad interaction with the pet, such as dragging or selecting an option. They cannot be used as an alert, because the trackpad gives feedback only while being touched. Windows/Linux get no haptics.

### Cited Findings
- Notchi: event sounds are optional, custom sounds can be imported, and sounds auto-mute when the terminal is focused. — [notchi](https://github.com/sk-ruban/notchi)
- CodeIsland ships 8-bit sound effects for session events. — [CodeIsland](https://github.com/manaflow-ai/cmux/discussions/2607)
- Buddy has a mute command for speech bubbles. — [claudefa.st](https://claudefa.st/blog/guide/mechanics/claude-buddy)
- macOS `NSHapticFeedbackManager` exposes Force Touch trackpad haptics (macOS 10.11+). Its `defaultPerformer` takes into account the input device, accessibility settings and user preferences. — [Apple docs](https://developer.apple.com/documentation/appkit/nshapticfeedbackmanager.md)
  - Patterns: `.generic`, `.alignment`, `.levelChange`. — [node-mac-haptics](https://github.com/martynaskre/node-mac-haptics); [tauri-plugin-macos-haptics](https://lib.rs/crates/tauri-plugin-macos-haptics)
  - Apple's ForceTouchCatalog sample calls `.alignment` when a photo snaps to 0°. — [Apple sample](https://developer.apple.com/library/content/samplecode/ForceTouchCatalog/Listings/ForceTouchCatalog_MasterViewController_swift.html)
- The trackpad gives no feedback unless the user is touching it.
- Apple's HIG on playing haptics warns that reusing one pattern for different meanings confuses people. — [Apple HIG: Playing haptics](https://developer.apple.com/design/human-interface-guidelines/playing-haptics)
- Users can disable "Force Click and haptic feedback". — [Apple support](https://support.apple.com/102309)
- A Tauri plugin exposes macOS haptics, which matters if the widget is built with Tauri. — [lib.rs](https://lib.rs/crates/tauri-plugin-macos-haptics)

### Inferences
**Sound map**
- **Permission/choice:** a 2-note soft chime of 200–300 ms. It plays once, never repeats, and is skipped if the app is focused.
- **Answer ready (unfocused only):** an optional 1-note pop.
- **Peer borrowed:** silent by default. Optionally a tiny "clink" when the cup of rice is borrowed.
- **Error:** silent. The visual and the announcement suffice.
- **Never:** idle sounds, typing sounds, or looping audio.
- Respect system Focus / Do Not Disturb.
- Make all sounds one toggle plus a volume slider.
- Sourcing: generate the sounds yourselves (e.g., in a synth or an SFX tool) to avoid licensing questions.

**Haptic map (Mac only, while the user is interacting)**
- `.alignment` when a dragged file snaps onto the pet ("ask about this").
- `.levelChange` when the cursor moves across choice options in the expanded notch.
- `.generic` on the Allow click.
- Never use haptics for notifications.

### Gaps
- No source was found on whether MacBook haptics fire for clicks on non-focused overlay windows such as the notch. Test on hardware.
- No research was done on sound loudness norms for UI chimes.

## 6. Accessibility and annoyance guardrails

### Takeaway
The pet is decoration plus redundancy, never the only channel. Every state needs a text equivalent. Permission requests and choices must be real, focusable, keyboard-operable controls with plain-language text and screen-reader announcements. Honor the OS Reduce Motion setting by switching to static poses, and give a pause/hide control for the auto-playing idle animation.

### Cited Findings
- **WCAG 2.2.2 Pause, Stop, Hide** applies to animation the page initiates on its own (auto-playing). — [W3C via search](https://w3.org/WAI/WCAG21/Understanding/animation-from-interactions)
  - The full criterion covers moving content that starts automatically, lasts more than 5 s, and runs in parallel with other content; such content needs a pause, stop or hide mechanism. — [WCAG 2.2.2 Understanding (not fetched)](https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide.html)
- **WCAG 2.3.3 Animation from Interactions (AAA)**: non-essential motion triggered by interaction must be disable-able. Sufficient techniques are C39 (CSS `prefers-reduced-motion`) and SCR40 (the same check in JS). Browsers take the value from the OS setting. — [W3C Understanding 2.3.3](https://w3.org/WAI/WCAG21/Understanding/animation-from-interactions); [C39](https://www.w3.org/WAI/WCAG22/Techniques/css/C39.html); [SCR40](https://www.w3.org/WAI/WCAG22/Techniques/client-side-script/SCR40)
- Apple lists Reduced Motion and Sufficient Contrast among the features declared on the App Store's Accessibility Nutrition Labels (announced May 2025). — [Apple Newsroom](https://www.apple.com/newsroom/2025/05/apple-unveils-powerful-accessibility-features-coming-later-this-year/)
- Rive recommends loading a reduced-motion or static artboard where needed. — [Rive best practices](https://rive.app/docs/getting-started/best-practices)
- Standard WCAG references (not fetched this session):
  - 1.4.1 Use of Color: color must not be the only means of conveying information. — [W3C](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html)
  - 1.4.11 Non-text Contrast: UI components and meaningful graphics need ≥ 3:1 contrast against adjacent colors. — [W3C](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html)
  - 4.1.3 Status Messages: status changes must be programmatically exposed to assistive tech without moving focus. — [W3C](https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html)
  - 2.3.1 Three Flashes: nothing flashes more than 3 times per second. — [W3C](https://www.w3.org/WAI/WCAG22/Understanding/three-flashes-or-below-threshold.html)

### Inferences
**Concrete rules**
1. **Text equivalent for every state.**
   - The pet element gets an accessible name plus value, e.g. "Plovik — searching the web via Anna's iPhone". Update the value on state change.
   - Mark purely decorative sub-parts (hearts, steam) as hidden from assistive tech.
2. **Announcements: important changes only.** These are permission needed, choice needed, answer ready (if unfocused), went offline, back online, queue sent, and error. Never announce thinking, answering or idle churn.
   - Web view: an `aria-live="polite"` region for status and an `assertive` one, or `role="alertdialog"`, for permission.
   - macOS native: post an announcement notification via `NSAccessibility` (verify the exact API: `NSAccessibility.post(element:notification: .announcementRequested, userInfo:)`).
   - Windows: UI Automation notification events, which Narrator reads (verify API: `RaiseNotificationEvent`).
3. **Permission and choice are never animation-only.**
   - Show a visible text request naming what, where and through whom ("Use Anna's iPhone to search: 'train strike Berlin today'?").
   - Provide real buttons with keyboard shortcuts (Enter = Allow? Better: no default; use explicit ⌘Y / ⌘N, and 1–4 for choices).
   - Take focus only if the user invoked the agent. Otherwise announce and wait.
   - Never time out to "allow"; a timeout means deny and queue.
4. **Reduce Motion.**
   - On macOS check `NSWorkspace.shared.accessibilityDisplayShouldReduceMotion` or SwiftUI `@Environment(\.accessibilityReduceMotion)`. On the web, use `prefers-reduced-motion`. On Windows, read the "Animation effects" setting.
   - When set: no loops, no hops or squash; switch to a cross-fade between static poses; the signature "borrow" move becomes a static "antenna to peer" pose plus text.
5. **Pause and hide control.** A right-click menu or settings toggle for "Pause animations" and "Hide pet (status dot only)". This satisfies 2.2.2 for the idle loop.
6. **Color and contrast.**
   - Each network state differs by shape (antenna droop, stretch, envelope, pot), not just tint.
   - Check that accent colors on pure black reach ≥ 3:1. Dark-blue or dark-red accents on black will fail, so prefer cyan, amber and orange.
   - Support Increase Contrast with a white outline on the pet.
7. **No flashing.** Pulses must stay under 3 Hz and be soft (no full-on/off strobing of the antenna). Keep borrow pulses at about 1–2 Hz.
8. **Sizing.** The expanded notch's text must scale with the system text size where possible. The compact pet is decorative because its text is in the tooltip and accessible name.
9. **Honesty.** The pet must never imply a state that is not true (e.g., "online" while queued). Trust in an offline agent depends on the network indicator being accurate.

### Gaps
- Apple's HIG Motion and Accessibility pages did not render via fetch (JS-rendered), so no verbatim HIG quotes were captured.
- The exact macOS and Windows announcement API names above come from background knowledge and need a doc check.
- Linux (AT-SPI/Orca) announcement support was not researched.
- No source covered screen-reader behavior for menu-bar or notch overlay windows specifically.
