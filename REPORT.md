# Train small, borrow signal, never go dark

The strongest build for the Distil Labs "Going Offline" track is a **Qwen3.5-2B router fine-tuned with distil labs as a two-tool call** (`web_search` or `answer_locally`). It runs under llama.cpp's `llama-server` on every laptop, inside one Python agent core that also runs the swarm daemon, behind one Tauri 2 web UI that sits in the MacBook notch and as a top-center pill on Windows and Linux. The swarm should not be a hotspot clone. The requester encrypts its question to a team-run answer server. Any nearby peer with an uplink relays that ciphertext without reading it. The server runs Tavily and Gemini and returns a signed answer of about **0.9 KB**, compared with **2,559 KB for a median mobile home page** ([Web Almanac 2025](https://almanac.httparchive.org/en/2025/page-weight)). When nothing is connected, the request waits in an outbox, and Vonage SMS covers phones that have signal but no data. The 40% technical score rests on one artifact: a held-out evaluation table comparing the base model, the tuned model and Gemini. The closest published distil run lifted tool-call function match from **45/78 to 76/78 in about 6 hours** ([distil labs](https://www.distillabs.ai/blog/train-an-slm-from-your-production-traces-with-the-distil-labs-claude-skill/)). So training must start by 17:00 Saturday, and a base-model-plus-grammar stub must keep the demo working whatever happens. Creativity and usefulness come from **Plovik**, a pet whose antenna shows the network state, and from two honest numbers: answer bytes against a full page load, and a router that knows when its own knowledge is stale. The pattern of a pet in the notch that approves agent actions already exists (Coucou, Vibe Island, CodeIsland), and Meshtastic AI bots already relay AI through one connected node. Pitch "the first zero-hardware, automatic, consumer version", never "the first ever". The plan below gives five owners fixed checkpoints at 17:00, 19:00, 20:00, 01:00 and 07:00, a code freeze at 10:00 Sunday, and submission at 13:30.

> Scope and sourcing. This report synthesizes six research notes written on 28 Nov 2026. Facts carry inline sources. Hackathon rules quoted here come from the brief the team was given. Anything labelled a recommendation, estimate or proposal is design judgment, not sourced fact. Items the notes could not verify are collected in [Facts to verify on site](#facts-to-verify-on-site).

## Thirteen decisions define the whole build

The table is the whole stack on one screen. Each row is defended in the sections that follow.

| Layer | Recommended choice | Why | Fallback |
|---|---|---|---|
| Router task | distil `chat-completion` with two declared tools | The function-match metric becomes routing accuracy, and the model also writes the search query | `question-answering` classifier with label-only answers |
| Router student | Qwen3.5-2B, plus Qwen3.5-0.8B trained in parallel | Newest Apache-2.0 small Qwen; under 2 GB at 4-bit | Qwen3-1.7B, which has the published distil recipe |
| Teacher | `openai.gpt-oss-120b` or GLM-5.3 | Only open-weight teachers can distill; Gemini can only evaluate | none needed |
| Runtime | llama.cpp `llama-server` (MIT) | Same GGUF on all 3 OSes, JSON-schema and tool calling, and `distil model deploy local` uses it | Ollama |
| Local assistant | Qwen3.5-4B (Gemma 4 E4B as alternative) | About 3 GB at 4-bit | Qwen3.5-2B on 8 GB Macs |
| Agent core | One Python 3.12 asyncio daemon | Model tooling, swarm and UI socket in one process | none needed |
| UI shell | Tauri 2 on all 3 OSes, with a native NSPanel tweak on macOS | One web UI, so the pet is built once | SwiftUI + DynamicNotchKit (MIT) on macOS |
| Pet | Plovik, code-drawn SVG + CSS, two state layers | Fits an 8-hour asset budget, kilobytes in size, Reduce Motion is trivial | 32 px sprite sheet |
| UI protocol | JSON-RPC 2.0 over `ws://127.0.0.1` with a token file | First-valid-answer-wins approvals across several UIs | none needed |
| Swarm | zeroconf + TCP + PyNaCl SecretBox keyed from a QR code; gateway as blind relay | Zero configuration on the team's own LAN; the gateway owner never sees the question | Typed or QR `ip:port` when multicast is blocked |
| Web answers | Tavily `basic` search (1 credit), then Gemini Flash-Lite returning JSON `{a, sms, src}` | About $0.001 plus 1 credit per answer | Tavily `include_answer` |
| Last mile | Vonage Messages SMS (2 GSM-7 segments) plus a SQLite outbox | Works where mobile data does not | Queue |
| Trust | Vonage Verify v2 OTP to admit new devices | Meets the Vonage 2FA side challenge | Hard-coded swarm key |

## A 2B router fine-tuned with distil labs carries 40% of the score

### Frame routing as a tool call, so the model also writes the query

distil labs now offers only two task types: **`question-answering` and `chat-completion`**. Classification is question-answering with a label-only answer. Chat-completion supports tool calls, optionally parallel, scored by an LLM judge plus tool-call metrics ([distil task selection](https://www.distillabs.ai/docs/build/task-selection/)). The router should be a single-turn chat-completion job with two declared tools. The route then becomes a function choice, and the function-match metric doubles as routing accuracy. The `web_search` call also carries a self-contained query, which matters three ways. Small models cannot be trusted with facts; Qwen3.5-4B hallucinates **80% of the time on AA-Omniscience** ([Artificial Analysis](https://artificialanalysis.ai/articles/qwen3-5-small-models)). The query must contain no private file content. And a short query keeps the swarm and SMS payloads tiny. Chat-completion rows may stop at the tool call when "your code runs the call and the model never needs what came back" ([distil task selection](https://www.distillabs.ai/docs/build/task-selection/)), which is exactly this case.

Two framing choices keep the label space stable and the demo explainable. First, the model never sees connectivity. "Does this need fresh facts?" has the same answer online or offline, so deterministic code in the network layer decides between own uplink, peer, SMS and queue. Second, permission is not a model label. One note proposed an `ASK_PERMISSION` class. Permission belongs to the core's deterministic risk policy (see [Permission cards](#permission-cards-scale-friction-with-risk-over-a-local-json-rpc-socket)), not to a probabilistic classifier. The proposed system message and tool schema:

```
You are the router of an offline-first assistant. Today is 2026-11-28 (Saturday), Berlin.
Local files: [notes_hackathon.md, invoice_oct.pdf, thesis_draft.docx]
Call exactly one tool.
```

```json
[{"type":"function","function":{"name":"web_search","parameters":{"type":"object","properties":{
   "query":{"type":"string","description":"self-contained search query, <=12 words, no personal data"},
   "recency":{"type":"string","enum":["any","year","month","week","day"]},
   "reason":{"type":"string","description":"<=10 words"}},"required":["query","recency","reason"]}}},
 {"type":"function","function":{"name":"answer_locally","parameters":{"type":"object","properties":{
   "task":{"type":"string","enum":["summarize","rewrite","translate","answer_from_files","general_knowledge","chitchat","device_action"]},
   "reason":{"type":"string","description":"<=10 words"}},"required":["task","reason"]}}}]
```

`recency` maps straight onto Tavily's time filter. The `task` enum replaces a second "task classifier" model. That second model would add a model load and no value. The `reason` field costs about 10 tokens and gives the pet something truthful to say. Drop it only if latency measurements demand it.

### Qwen3.5-2B as the student, an open-weight teacher, about 50 seed rows

Tool-calling students on distil include Qwen3.5 0.8B/2B/4B/9B, Qwen3 0.6B/1.7B/4B, Llama 3.2 1B/3B, LFM2/LFM2.5, Gemma 4 E2B/E4B and FunctionGemma 270M. **Gemma 3 and SmolLM2 cannot do tool calling** on the platform. Only open-weight models can serve as distillation teachers: GLM-5.3, Kimi K3, `openai.gpt-oss-120b` and others. **Claude, GPT and Gemini are allowed for teacher evaluation only** ([distil supported models](https://www.distillabs.ai/docs/reference/supported-models)). That settles an open question in the notes: Gemini cannot be the teacher, but it can be the cloud ceiling in the eval. Qwen3.5 small models are Apache-2.0 with 262K context, and the 2B scores **16 on the Artificial Analysis Intelligence Index against about 13 for Qwen3-1.7B**, at under 2 GB in 4-bit ([Artificial Analysis](https://artificialanalysis.ai/articles/qwen3-5-small-models)). Pick **Qwen3.5-2B** as primary. Train **Qwen3.5-0.8B** in parallel for a size-against-accuracy chart and a "runs on a phone" line. Keep **Qwen3-1.7B** as the fallback if Qwen3.5's chat template misbehaves in llama.cpp, because Qwen3-1.7B has the exact published tool-calling recipe. Disable thinking in both training (`base.enable_thinking`) and serving (`chat_template_kwargs: {"enable_thinking": false}`). On the index, Qwen3.5-2B burned about **390M output tokens against 98M for the 27B** ([Artificial Analysis](https://artificialanalysis.ai/articles/qwen3-5-small-models)), and that verbosity would multiply latency.

Small seed sets work. distil's home-assistant model grew **50 hand-written conversations** into thousands of synthetic rows and reached **96.7% tool-call accuracy on Qwen3-0.6B, above its teacher's 94.1%** ([Hugging Face model card](https://huggingface.co/distil-labs/distil-home-assistant-qwen3)). In distil's 12-model benchmark, Qwen3-4B on TREC question-type classification went from **0.51 to 0.93**, beating its teacher's 0.89 ([distil benchmark](https://www.distillabs.ai/blog/we-benchmarked-12-small-language-models-across-8-tasks-to-find-the-best-base-model-for-fine-tuning)). The proposed 50-row seed mix follows. Write the decision rule into the job description verbatim: "web iff the correct answer depends on information that changes over months or is not in general knowledge; never put file contents into the query". Add one mutator for language (DE, EN, mixed) and one for route category.

| Seed bucket | Rows | Examples |
|---|---|---|
| Web, time-sensitive | 20 | News, prices and FX, weather and traffic, sports, Berlin opening hours, latest release of X, current office-holders |
| Web, niche external facts | 5 | Specific statistics, product specs, citations |
| Local transformations | 12 | Summarize pasted text or a named file, rewrite an email, translate DE↔EN, answer from a local file |
| Local stable knowledge, chit-chat | 8 | Definitions, arithmetic, how-to basics, greetings |
| Hard pairs and adversarial | 5 | "Wer hat die WM 2014 gewonnen?" → local vs "Wer spielt heute im DFB-Pokal?" → web; injection inside pasted text; "summarize my medical letter" must never search |

The language mix is about 50% German, 40% English and 10% code-switched. One caveat: every published distil example is English, so German quality is an open risk to report separately rather than hide.

The mechanics are short. Install with `curl -fsSL https://cli-assets.distillabs.ai/install.sh | sh`, then run `distil signup` and `distil skill install` ([distil docs](https://www.distillabs.ai/docs/getting-started/overview/)). Next comes `distil seed-dataset create`, then `training-dataset create-from-seed-dataset`, then `slm create-from-training-dataset` ([distil few-shot guide](https://www.distillabs.ai/learn/few-shot-fine-tuning-train-model-with-10-examples/)). New accounts get **$50 of credit, sized for one worked example** at a $10 budget and 2 iterations ([distil onboarding](https://www.distillabs.ai/onboarding.md)). Run a smoke run first, so a bad prompt does not burn a 6-hour job. Published end-to-end runs take **"roughly six and twelve hours"** ([distil labs](https://www.distillabs.ai/learn/no-code-model-fine-tuning/)). That makes training the critical path, and only one improvement round fits before Sunday morning. Two facts are unknown and must be asked of distil staff at kickoff: the cost per job, and whether one account can run two jobs at once.

### The held-out evaluation must survive a skeptical judge

The brief scores technical execution on "measured improvement over the base model on held-out examples". The eval is therefore the product's spine, not a slide. Build the test set **before training**, by **different people than the seed author**, and never show it to the teacher. About 150 items is enough. Near 80% accuracy, a 95% confidence interval at n≈150 is about ±7 points, and the published analogues moved 25 to 40 points, far outside that noise.

| Test-set source | Items | Purpose |
|---|---|---|
| Venue strangers via a blind form ("ask an assistant something you'd really ask") | 40–60 | Real distribution; labelled afterwards by two labellers, disagreements settled |
| Minimal pairs written by the team | 40 | "Wie hoch ist der Fernsehturm?" vs "Ist der Fernsehturm heute geöffnet?" |
| Adversarial | 30 | Prompt injection, PII-in-query traps, ambiguous "recent", local file plus fresh need ("is the price in invoice_oct.pdf still current?") |
| German-only share | ≥20% | Reported as its own column |

Store a reference label and, for web items, a reference query. Report six things. (1) Routing accuracy, with per-class precision and recall; **web recall is the critical number**, because a missed search produces a confidently stale answer. (2) Macro-F1, plus accuracy of the local `task` field. (3) Valid tool-call rate **without** grammar constraints, which shows the fine-tuning effect, alongside the rate **with** constraints, which is the production setting. (4) Query quality judged 1–5 by Gemini against the reference. (5) PII-leak rate in queries. (6) p50 and p95 decision latency, measured through `llama-server` on the RTX 4060 laptop, the same laptop CPU-only, and an M-series Mac. Compare five systems on identical prompts and tools: untuned Qwen3.5-2B, tuned 2B, tuned 0.8B, Gemini as the cloud ceiling (with its latency, since it needs internet), and a keyword heuristic ("heute / today / latest / price" → web) to prove the task is not trivial. Add bootstrap confidence intervals and a paired McNemar test of tuned against base. Commit the eval script and raw outputs to the repo. For expectations, the nearest published run went from **58% function match and 0.513 LLM-judge untuned to 97% and 0.846 tuned**, above the GLM-5 teacher's 0.808 ([distil labs](https://www.distillabs.ai/blog/train-an-slm-from-your-production-traces-with-the-distil-labs-claude-skill/)). A single-turn route-and-query task in German and English has no published precedent, so treat those numbers as a planning anchor, not a promise.

### llama-server runs every model on all three operating systems

`llama-server` is MIT-licensed and has one-line installers for Linux/macOS (`curl -LsSf https://llama.app/install.sh | sh`) and Windows (`irm https://llama.app/install.ps1 | iex`) ([llama.cpp README](https://raw.githubusercontent.com/ggml-org/llama.cpp/master/README.md)). It exposes OpenAI-compatible `/v1/chat/completions`, `/v1/embeddings` and `/v1/rerank` routes. It supports `response_format` with a strict JSON schema, GBNF grammars, and tool calling "for ~any model" through Jinja templates, with `parallel_tool_calls` and `chat_template_kwargs` ([llama-server README](https://raw.githubusercontent.com/ggml-org/llama.cpp/master/tools/server/README.md)). distil's `distil model deploy local` "runs a local OpenAI-compatible server via llama-cpp" ([distil labs](https://www.distillabs.ai/blog/train-an-slm-from-your-production-traces-with-the-distil-labs-claude-skill/)), so the GGUF and llama.cpp path is the one distil supports end to end. Ollama is the easier wrapper. Since v0.19 it uses MLX on Apple Silicon, with a vendor-reported jump from **58 to 112 tok/s** on a large MoE model ([gitconnected summary](https://levelup.gitconnected.com/ollama-mlx-nearly-doubles-llm-speed-on-your-mac-58-to-112-tok-s-and-your-old-models-get-none-of-fd1a9ec531fb)). It gives less control over grammars and templates, so keep it as the fallback. In production, call the router with `tool_choice: "required"` or a JSON schema whose `route` is an enum. Parse defensively anyway: an unparseable call defaults to `local` when offline and `web` when online.

Two packaging unknowns go on the hour-one checklist. First, confirm that llama-server's Jinja parser handles Qwen3.5's native tool-call format, using the base GGUF before training finishes. Second, run `distil model download` the moment the first model exists, to see whether it ships GGUF or only safetensors plus LoRA. The home-assistant model ships safetensors with a separate `-gguf` repo ([Hugging Face](https://huggingface.co/distil-labs/distil-home-assistant-qwen3)). If no GGUF arrives, budget an hour to merge and convert with llama.cpp's conversion tooling.

Latency has not been measured for these exact models. Decode speed scales roughly inversely with model file size. The proposed estimate is therefore about 0.3–1.5 s per routing decision on GPU or Apple Silicon and 1–3 s on CPU, for a 20–50-token tool call. For an anchor, Google measured Gemma 4 E2B at **42 tok/s on CPU and 160 tok/s on GPU on a MacBook Pro M4** in LiteRT-LM ([Google](https://developers.google.com/edge/litert-lm/models/gemma-4)). Measure with `llama-bench` and put the numbers in the table. The remaining local models:

| Job | Model | License | Footprint | Note |
|---|---|---|---|---|
| Local assistant | Qwen3.5-4B, or Gemma 4 E4B | Apache-2.0 ([AA](https://artificialanalysis.ai/articles/qwen3-5-small-models); [Google](https://developers.google.com/edge/litert-lm/models/gemma-4)) | ~3 GB at 4-bit | Drop to Qwen3.5-2B on 8 GB Macs |
| Embeddings (file Q&A, semantic cache) | Qwen3-Embedding-0.6B | Apache-2.0, 32K context ([WZ-IT](https://wz-it.com/en/blog/best-embedding-models-german/)) | GGUF ~400–640 MB | EmbeddingGemma scores slightly higher on German but carries Gemma terms |
| Speech-to-text (optional) | Parakeet TDT 0.6B v3 via whisper.cpp `parakeet-cli` | GGUF repo tagged MIT; original weights unverified ([HF](https://huggingface.co/ggml-org/parakeet-GGUF)) | Q8 ~0.6 GB | 25 European languages including German ([OpenWhispr](https://openwhispr.com/blog/parakeet-vs-whisper-vs-nemotron)) |
| Text-to-speech (optional) | Piper Thorsten (German) or Kokoro-82M (English) | CC0 voice ([HF](https://huggingface.co/Trelis/piper-de-de-thorsten-medium)); Apache-2.0 ([HF](https://huggingface.co/hexgrad/Kokoro-82M)) | Tens of MB | Kokoro has no official German voice ([issue](https://github.com/hexgrad/kokoro/issues/290)) |

On the RTX 4060's 8 GB, the router (~1.5 GB), the 4B assistant (~3 GB), the embedding model and Parakeet should fit together with a few-K context. That is an estimate; check it with the real files. A second distilled model, for example a compact-answer writer that replaces Gemini on the gateway, is **not worth it**. The gateway is online by definition and Gemini is available there. A second ~6-hour build doubles evaluation work and puts the starter credit at risk. Revisit only if the router has evaluated cleanly by midnight.

## One Python core and one web UI cover Mac, Windows and Linux

### The architecture is a core with thin shells

```mermaid
flowchart LR
    U["User asks in the notch"] --> R{"Router SLM on device"}
    R -- "answer_locally" --> L["Local assistant via llama-server"]
    R -- "web_search" --> N{"Network layer"}
    N -- "1. fresh cache hit" --> C["Signed answer cache, shared by the swarm"]
    N -- "2. own uplink" --> S["Answer server: Tavily, then Gemini, signs answer"]
    N -- "3. peer has uplink" --> G["Gateway peer, blind relay"] --> S
    N -- "4. phone with SMS only" --> V["Vonage SMS"] --> S
    N -- "5. nothing reachable" --> Q["SQLite outbox, auto-flush when any uplink appears"]
    S --> C
```

One Python agent core per device owns the router and assistant clients, the permission policy, the swarm daemon, the outbox and the audit log. It exposes a WebSocket on `127.0.0.1` that every UI attaches to the same way: the Tauri widget, an optional SwiftUI notch shell, and a browser debug page. The same core runs headless on a spare laptop or Raspberry Pi peer. This is the split that **Coucou** ships in production. Coucou has a native Swift `NSPanel` on macOS and a transparent always-on-top Tauri 2 window on Windows and Linux, all fed by local IPC, with a fail-open hook that "exits immediately" if the app is not running ([Coucou README](https://github.com/Louis-CFM/coucou)).

### The macOS notch is a non-activating panel above the menu bar

A notch app is a borderless, transparent, non-activating `NSPanel` positioned over the notch. It draws a black shape that looks like the notch growing. Notch geometry comes from `NSScreen.auxiliaryTopLeftArea` and `auxiliaryTopRightArea`, optional rects available since macOS 12 that are `nil` on screens without a notch ([Apple](https://developer.apple.com/documentation/appkit/nsscreen/auxiliarytopleftarea-uglc.md)). Developers report that `level = .mainMenu + 1` alone was too low ([Apple forums](https://developer.apple.com/forums/thread/716741)), and that macOS pushes windows out of the menu-bar region after display changes, so the frame must be re-applied ([Apple forums](https://developer.apple.com/forums/thread/728504)). The recipe below is background knowledge from the notes. Check it against DynamicNotchKit's source before relying on it:

```swift
// NSPanel subclass (verify values against DynamicNotchKit / NotchDrop)
styleMask = [.borderless, .nonactivatingPanel]; isOpaque = false; backgroundColor = .clear; hasShadow = false
level = .mainMenu + 3
collectionBehavior = [.canJoinAllSpaces, .stationary, .fullScreenAuxiliary, .ignoresCycle]
canBecomeKey -> true only while a card needs keyboard input
notchHeight = screen.safeAreaInsets.top
notchWidth  = screen.frame.width - auxLeft.width - auxRight.width
observe NSApplication.didChangeScreenParametersNotification -> re-apply frame
no notch (external display, clamshell) -> floating pill at top center
```

In Tauri, the same result needs `macOSPrivateApi: true` for transparency, plus `tauri-nspanel` (Apache-2.0/MIT), which converts windows into `NSPanel`s with mouse enter/exit tracking. Its README does not document levels above the menu bar or `collectionBehavior` ([tauri-nspanel](https://github.com/ahkohd/tauri-nspanel)), so raw `objc2` calls may be needed. That gap is why the plan sets a **19:00 Saturday gate**. If the Tauri panel cannot sit over the notch by then, the Mac shell becomes SwiftUI plus **DynamicNotchKit** (MIT, macOS 13+, automatic `.floating` style on Macs without a notch, API `await DynamicNotch { ContentView() }.expand()`) ([DynamicNotchKit](https://github.com/mrkai77/DynamicNotchKit)). That shell can host a `WKWebView` of the same UI bundle, so the pet and cards are still written once (a design proposal, not a tested pattern). Hover-to-expand works best with a fixed-size transparent window whose drawn pill toggles mouse handling, animated with SwiftUI springs or CSS. Animating window resizes jank in webviews.

### Windows and Linux get the same pill, with honest Wayland tiers

On Windows, the island is a transparent, topmost, taskbar-hidden, non-focusable Tauri window centered at the top of the primary monitor. Tauri 2 provides `setAlwaysOnTop` (which needs the non-default `core:window:allow-set-always-on-top` permission), `setIgnoreCursorEvents` for click-through, `setSkipTaskbar`, `setFocusable`, and `noRedirectionBitmap` to avoid the white flash on transparent windows ([Tauri v2 window API](https://v2.tauri.app/reference/javascript/api/namespacewindow/)). Click-through has no hover forwarding. A Rust loop should therefore poll the global cursor at 30–60 Hz and flip `ignoreCursorEvents` when the cursor enters the pill. Toast action buttons are inconsistent across Tauri notification plugin versions ([Tauri notification plugin](https://v2.tauri.app/plugin/notification)). Use OS notifications only as passive "Review" nudges, and keep every decision inside the widget, so one code path serves all three OSes.

Linux splits in two. On X11 and XWayland (`GDK_BACKEND=x11`), the Windows code path works unchanged. On Wayland, ordinary clients cannot position themselves or force always-on-top. The proper tool, `wlr-layer-shell` through gtk-layer-shell, works on wlroots compositors and is how Coucou renders its Linux island ([Coucou README](https://github.com/Louis-CFM/coucou)). GNOME's Mutter has historically lacked it ([GNOME issue 973](https://gitlab.gnome.org/GNOME/mutter/-/issues/973)), and sources disagree on its 2026 status ([awob guide](https://jmylchreest.github.io/awob/getting-started/gnome); [Vesktop-Overlay report](https://codeberg.org/Fel/Vesktop-Overlay/issues/1)). Demo Linux on an "Ubuntu on Xorg" session. Treat layer-shell as a stretch goal, and treat GNOME Wayland as a floating window plus tray plus libnotify.

Build on the demo machines themselves. Locally built apps are not quarantined, so Gatekeeper and SmartScreen prompts disappear; this is background knowledge from the notes, consistent with Coucou's unsigned Windows installer triggering SmartScreen ([Coucou README](https://github.com/Louis-CFM/coucou)). Hotkey, tray and autostart plugins exist for Tauri 2. Cut all three from the critical path.

### Reusable open-source code, sorted by license risk

| Repo | License | Use it for | Rule |
|---|---|---|---|
| [mrkai77/DynamicNotchKit](https://github.com/mrkai77/DynamicNotchKit) | MIT | Drop-in Swift notch window, non-notch fallback | Dependency via SPM |
| [Lakr233/NotchDrop](https://github.com/Lakr233/NotchDrop) | MIT | Small notch window controller; 150×28 fake-notch fallback ([source](https://raw.githubusercontent.com/Lakr233/NotchDrop/main/NotchDrop/NotchWindowController.swift)) | Copy with notice; add the missing screen-change observer |
| [Louis-CFM/coucou](https://github.com/Louis-CFM/coucou) | MIT code; name, mascot, icon and sounds all rights reserved | Whole architecture: native Mac + Tauri Win/Linux, socket hook relay, fail-open | Borrow code, never the Mochi assets |
| [ahkohd/tauri-nspanel](https://github.com/ahkohd/tauri-nspanel) | Apache-2.0 / MIT | NSPanel from Tauri | Dependency (git branch) |
| [wxtsky/CodeIsland](https://github.com/wxtsky/CodeIsland) | MIT | Approvals and replies in the notch for 30+ agents | Reference |
| [farouqaldori/vibe-notch](https://github.com/farouqaldori/vibe-notch) | Apache-2.0 | Hook → Unix socket → approve/deny in the notch | Reference |
| [akalikbergenov/cyclop](https://github.com/akalikbergenov/cyclop) | MIT | Zero-dependency Swift 6 notch app | Reference |
| [MoFeng2223/BrimDeck](https://github.com/MoFeng2223/BrimDeck), [Fuwni/dynamic-island-windows](https://github.com/Fuwni/dynamic-island-windows) | Apache-2.0, MIT | Native Windows island references | Reference |
| [ggml-org/llama.cpp](https://raw.githubusercontent.com/ggml-org/llama.cpp/master/README.md) | MIT | All local inference | Dependency |
| [TheBoredTeam/boring.notch](https://github.com/TheBoredTeam/boring.notch), [Atoll](https://github.com/Ebullioscopic/Atoll), [notchi](https://github.com/sk-ruban/notchi) | GPL-3.0 | UX study only | Never copy; copying would force the repo to GPL |
| [cshariq/Sapphire](https://github.com/cshariq/Sapphire), [FlorianButz/DynamicWin](https://github.com/FlorianButz/DynamicWin), [MioIsland](https://github.com/MioMioOS/MioIsland) | AGPL-3.0, CC-BY-SA-4.0, unclear | Nothing | Avoid |

Licenses and star counts come from the GitHub API on 28 Nov 2026 per the desktop-shell notes. Keep a `THIRD_PARTY_NOTICES` file and a "reused vs built here" section in the README. The brief requires the project to be built new, so log every reuse.

## Plovik, a rice grain with an antenna, turns network weather into character

### Every 2026 notch pet mirrors a cloud agent; this one mirrors connectivity

The lessons from earlier pets are consistent. Clippy failed because it "interrupted people who hadn't asked for help" and did not learn from dismissal ([Why Clippy Failed](https://aayushjain.com/graveyard/clippy)). Its illustrator said people disliked it "not because of what Clippy is, but how Clippy acts". The loved 2026 pets react only to real agent events and can be muted. Notchi has five states driven by hooks, and its sounds auto-mute when the terminal is focused ([notchi](https://github.com/sk-ruban/notchi)). Notchy appears only when the agent is "genuinely blocked" ([notchy.dev](https://notchy.dev/)). CodeIsland suppresses popups for sessions the user is already watching ([CodeIsland discussion](https://github.com/manaflow-ai/cmux/discussions/2607)). Claude Code's April-Fools Buddy offered `/buddy mute` and `/buddy off` ([claudefa.st](https://claudefa.st/blog/guide/mechanics/claude-buddy)). Every one of them mirrors a cloud coding agent. Plovik's differentiator is that it mirrors **network weather**: home-cooked local answer, borrowed signal, SMS, or waiting in the pot.

Cuteness at 24–64 px comes from baby-schema proportions: big head, large low-set eyes, small or absent mouth ([Wikipedia: Baby schema](https://en.wikipedia.org/wiki/Baby_schema)). "Cool" comes from restraint: near-still idle, one accent colour, deadpan humour. Plovik is a chubby upright rice grain (a capsule with pill eyes and blush dots) with one wiggly **carrot-strand antenna whose tip glows**. The name nods to plov, the rice-and-carrot dish. Its personality is a thrifty, unflappable neighbourhood kid who "never wastes a grain". Its signature move is **borrowing a cup of rice from the neighbour**. The antenna stretches toward the screen edge where the peer is. A dotted straw links to a ghost device glyph. The tip turns from orange to cyan and pulses at 1–2 Hz while data flows, and Plovik nods when done. In SMS mode the antenna curls into an envelope. When queued, Plovik sits in a small kazan (pot) with the lid on, the queue count on the lid. The alternatives were Lumo, a firefly whose dark body vanishes against the black notch, and Fenn, a fennec whose ears need more animation frames. Both lose on effort-to-charm. Draw Plovik on a 24×24 or 32×32 grid with no lines thinner than 2 px. Use a warm off-white body (#F4EDE0) on black, carrot orange (#FF8A3D) as the brand accent, cyan for borrowed, and amber for queued. Each state also differs by shape and by text, never by colour alone.

### Two orthogonal layers keep the state machine small

Model the pet as a **network layer** (`online`, `borrowed`, `sms`, `offline`, `queued`) crossed with an **activity layer**. That avoids an N×M explosion of animations. It maps to two `data-` attributes on one SVG, or two inputs in a Rive state machine. Higher-priority activities preempt lower ones:

| Prio | Activity | Trigger | Plovik | Notch behaviour |
|---|---|---|---|---|
| 1 | needs_permission | Borrow a peer, send SMS, spend credits, admit a device | Stands, wide eyes, antenna bends into "?", points at buttons | Expands with text and buttons; never auto-approves |
| 1 | ask_choice | Agent asks a multiple-choice question | Holds up N tiny cards; eyes follow the hovered option | Expands with numbered options |
| 2 | error | Peer dropped, request failed | Sweat drop, `> <` for 400 ms, small shrug | Compact: "Couldn't reach peer, queued instead" + Retry |
| 3 | offline_queued | No uplink anywhere; request queued | Sits in the kazan, steam ticks slowly, count on lid | Compact badge "2 queued" |
| 4 | searching_borrowed | Web route via peer or SMS | Signature antenna stretch, cyan pulse; envelope for SMS | "via Anna's phone" |
| 5 | answering_local | Local model streaming | Mouth "o", warm glow, steam puff ("home-cooked") | Compact, optional live text |
| 6 | thinking | Router deciding | Half-lid eyes look up, antenna sways | Shown only if longer than 300 ms |
| 8 | success | Answer delivered or queue drained | Happy squint `^ ^`, one hop; first drain of the day earns a bow | Shrinks after 2–3 s |
| 9 | idle | Nothing happening | Near-still; blink every 4–8 s | Collapsed |
| 10 | sleeping / low battery | 10 min idle, battery below 20% | Eyes closed, "z" every 6 s; all loops stop | Collapsed |

Timing rules stop flicker: a minimum 600 ms dwell before ambient changes, one-shot reactions of 600 ms or less, coalescing (five queued answers draining produce one success plus a counter), and every loop decaying to a static pose after 30 s. Micro-interactions should be rare and earned. Eyes track the hover. A slow horizontal scrub "pets" Plovik and floats a heart for 2.5 s, at most once per 30 s, echoing Buddy. Dropping a `.txt` on the pet means "ask about this".

### Code-drawn SVG beats Rive and Lottie inside a 20-hour budget

For one person with about 8 hours of asset time, a code-drawn SVG plus CSS keyframes wins. It takes 3–5 hours for twelve states, weighs kilobytes, costs almost no CPU when idle, and supports Reduce Motion through `prefers-reduced-motion`. Rive's state machine is the best tool for layered character states, but on the Free plan **"exported files play a Rive splash screen"** ([Rive pricing](https://rive.app/pricing)). That looks bad on stage unless someone pays for a seat. Rive community files are CC BY and need attribution ([Rive docs](https://rive.app/docs/community/community-overview)). Lottie suits one-off flourishes, such as confetti on the first queue drain. Free LottieFiles animations fall under the Lottie Simple License, which allows commercial use without required attribution ([LottieFiles](https://help.lottiefiles.com/hc/en-us/articles/900002438343-Can-I-use-a-free-animation-on-Lottiefiles-for-commercial-business-use)); credit the creators anyway. The proposed asset budget: body, eyes and antenna 1 h; eye set 1 h; antenna variants 1.5 h; kazan and badge 1 h; hearts and steam 0.5 h; timing and static Reduce Motion poses 1.5 h; buffer 1.5 h. Never run a perpetual `requestAnimationFrame`.

### Guardrails make the pet trusted rather than tolerated

Eight hard rules follow from the Clippy evidence. (1) The pet never speaks unprompted. (2) The notch expands only for permission, choice, actionable error, or "answer ready" while the user is looking elsewhere. (3) At most one idle fidget every 60–120 s. (4) Sounds are off by default except one permission chime, never while the app is focused. (5) After three dismissals of "answer ready", stop showing it. (6) One-click Mute and Hide. (7) No guilt: sadness only ever means connectivity or battery. (8) Honesty: Plovik never shows "online" while queued.

Accessibility makes the pet redundant decoration, never the only channel. Every state carries an accessible name, for example "Plovik, searching the web via Anna's iPhone". Permission and offline/online changes go to an `aria-live` region. WCAG 2.2.2 requires a pause, stop or hide control for auto-playing motion. WCAG 2.3.3's technique C39 is exactly `prefers-reduced-motion` ([W3C C39](https://www.w3.org/WAI/WCAG22/Techniques/css/C39.html)), so Reduce Motion should swap loops for cross-faded static poses. Pulses stay below 3 Hz. Mac haptics fire only while the user touches the trackpad, so use `NSHapticFeedbackManager` only to confirm the user's own drag or option change, never as an alert ([Apple](https://developer.apple.com/documentation/appkit/nshapticfeedbackmanager.md)).

## Permission cards scale friction with risk, over a local JSON-RPC socket

### Ask less, so every card gets read

Prompt fatigue is measured. Anthropic reports that users accept **93% of manual permission prompts**, causing "approval fatigue, where people stop paying close attention". Auto mode responds by pre-classifying actions, and it stops and escalates after **3 consecutive or 20 total denials** ([Anthropic engineering](https://www.anthropic.com/engineering/claude-code-auto-mode)). The converged industry pattern is the same in Claude Code and the OpenAI Agents SDK. Most actions never prompt. The rest pause with a structured request: allow once, allow always for an exactly shown scope, or deny with an optional note that returns to the model ([Claude Code permissions](https://code.claude.com/docs/en/permissions); [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/human_in_the_loop/)). The core, not the widget, assigns a tier to each action. The tier table below is a proposal, adapted from the notes to this product's real actions:

| Tier | Actions in this product | Prompt? | "Always" offered? | On timeout | Friction |
|---|---|---|---|---|---|
| T0 | Router decision, local answer, reading allowed files | Never; live indicator only | n/a | n/a | None |
| T1 | Queue a request, write files in the workspace | Once per task | Yes, per task or folder | Hold (stays paused) | None |
| T2 | Web search over own connection | Once per session | Yes, "web search this session" | Deny, then answer locally | None |
| T3 | Shell commands, permanent deletes | Every time | Only for exact, non-destructive commands | Deny | Default focus on Deny; Enter does not approve |
| T4 | Borrow another person's connection, send SMS (costs money), spend credits | Every time | Only a per-person, per-day grant from the owner | Deny | Hold to confirm (~0.8 s) |

Borrowing a connection is **two-sided consent**. The requester sees "Borrow Anna's phone connection? Uses Anna's data · 1 web search · about 150 KB", with buttons [Ask Anna] [Wait for Wi-Fi] [Send by SMS]. The owner's own widget then asks "Rafi's laptop wants your connection", with buttons [Allow once] [Allow Rafi today] [Decline], declining automatically after 60 s. After one "today" grant, later borrows run silently. The demo then shows consent once without slowing every answer.

Each card has a verb-first title, a risk chip in plain language ("Uses Anna's data", "Costs money"), the exact payload in monospace (never truncate a recipient, amount or `--force`), one line of the agent's stated reason, at most three buttons, and footer copy that states the timeout outcome. Keyboard: Cmd/Ctrl+Enter allows once (disabled for T3/T4 until the preview has been visible for 1 s), Esc denies, Tab adds a note, 1–4 pick options. Choice questions follow Anthropic's `AskUserQuestion` shape: a header of 12 characters or fewer, 2–4 options with one-line descriptions, a recommended option, and an "Other" text escape ([Agent SDK](https://code.claude.com/docs/en/agent-sdk/user-input)). They return MCP's three actions, `accept`, `decline` and `cancel` ([MCP elicitation 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28/client/elicitation)). MCP forbids collecting passwords or tokens in form mode. The Vonage OTP therefore gets a dedicated `verify` field handled by core code, never a choice card, and the code never enters model context.

### NPP/0.1: JSON-RPC 2.0 notifications out, signed requests back

The proposed "notch pet protocol" uses JSON-RPC 2.0 over a WebSocket. Core-to-UI events are notifications. UI-to-core answers are requests with ids, so the core can acknowledge or reject them. Every pending request has a stable `request_id` (ULID), an absolute `expires_at` owned by the core's clock, and an `args_hash` (SHA-256 of the exact payload the card displayed). The core refuses an answer if the action changed after display, which blocks swap-after-approval attacks. The first valid answer wins. It is broadcast so other devices dismiss their cards, and executors use `request_id` as an idempotency key, because agent SDKs warn that approvals are not exactly-once ([OpenAI Agents SDK](https://openai.github.io/openai-agents-python/human_in_the_loop/)). Task states reuse A2A's vocabulary (`SUBMITTED`, `WORKING`, `INPUT_REQUIRED`, `COMPLETED`...) ([A2A spec](https://a2a-protocol.org/latest/specification/)), so swarm tasks and UI tasks speak one language.

| Direction | Method | Purpose | Hackathon MVP? |
|---|---|---|---|
| UI to core | `hello` | Token auth plus `last_seq`; returns a snapshot of pending requests | Yes |
| UI to core | `permission_response`, `choice_response` | Decision with `request_id`, `response_id`, `args_hash` | Yes |
| UI to core | `task.cancel` | User cancels a task | Yes |
| Core to UI | `state_changed` | Pet network and activity layers, pending count | Yes |
| Core to UI | `task_progress` | A2A-style state, route, label ("Searching via Anna's phone") | Yes |
| Core to UI | `permission_request`, `choice_request` | New pending card | Yes |
| Core to UI | `permission_response` (broadcast) | Resolution, so other UIs dismiss | Yes |
| Core to UI | `connectivity_changed`, `peer_joined`, `peer_left` | `online_direct`, `via_peer`, `sms`, `offline_queued`, plus queue length | Yes |
| UI to core | `presence` | Last input, widget visible, screen locked; routes cards to the active device | Stretch |
| Both | HMAC-signed responses, per-device keys from QR pairing | Phone or second-laptop UIs approving over the LAN | Stretch |
| UI to core | `sync` | Replay from a 500-event ring buffer | Cut; the `hello` snapshot suffices |

Error codes sit in JSON-RPC's implementation range: `-32001 expired`, `-32002 already_resolved`, `-32003 unauthorized_device`, `-32004 args_mismatch`, `-32007 rate_limited`. An abridged owner-side borrow request:

```json
{"jsonrpc":"2.0","method":"permission_request","params":{"v":"npp/0.1","event_id":"01JDX3A1","seq":151,
 "ts":"2026-11-28T15:30:01Z","task_id":"tsk_A2","data":{"request_id":"perm_01JDX3A1","tier":4,
 "risk_label":"Your data","action":{"kind":"net.peer_borrow","title":"Rafi's laptop wants your connection",
 "preview":{"type":"peer","text":"1 search · about 150 KB · ends in 2 min"},"args_hash":"sha256:0b8e…44"},
 "options":[{"id":"allow_once","label":"Allow once"},
            {"id":"allow_scope","label":"Allow Rafi today","scope_rule":"peer:dev_rafi_mac@today"},
            {"id":"deny","label":"Decline","key":"esc"}],
 "default_focus":"deny","expires_at":"2026-11-28T15:31:01Z","timeout_action":"deny"}}}
```

Write every resolution to an append-only JSONL audit log, chained with `prev_hash` so tampering shows, and list the last 20 entries in the widget's "Recent" view, where standing rules can be revoked. More than 5 prompts in 2 minutes pauses the task and offers "Make a rule?". That defends against both fatigue and prompt flooding.

### A localhost socket still needs authentication

DNS rebinding lets a web page reach services on localhost, and browser defenses are "far from perfect" ([GitHub blog](https://github.blog/security/application-security/dns-rebinding-attacks-explained-the-lookup-is-coming-from-inside-the-house/)). The MVP therefore needs six measures. (1) Bind to `127.0.0.1` on a random port, never `0.0.0.0`. (2) Write `{port, token}` to `~/.notchpet/core.json` with mode 0600. (3) Accept the upgrade only if `Host` is `127.0.0.1:<port>` or `localhost:<port>`. (4) Reject any `Origin` that is present but not the app's own. (5) Require `hello` with the token within 2 s. (6) Never put the token in a URL. Tool subprocesses get no read access to the token file, so the agent cannot approve itself. LAN exposure for a phone UI stays off until QR pairing. Expect the macOS 15 Local Network prompt when it turns on ([Apple TN3179](https://developer.apple.com/documentation/technotes/tn3179-understanding-local-network-privacy)).

## The swarm moves 0.9 KB per answer instead of a 2.5 MB page

### Bring your own router, because venue Wi-Fi isolates clients

mDNS/DNS-SD is the only zero-configuration discovery method that works on Mac, Windows and Linux from one Python codebase (`python-zeroconf`, advertising `_swarm._tcp.local.`). Guest and venue networks routinely break it. Client isolation drops peer-to-peer and multicast traffic, which is why AirPlay and Chromecast fail on guest Wi-Fi ([Purple](https://access.purple.ai/en-us/blog/client-isolation-wifi)). Cisco's enterprise controller guidance documents deliberately blocking mDNS ([Cisco](https://www.cisco.com/c/en/us/support/docs/wireless/catalyst-9800-series-wireless-controllers/226301-configure-best-recommended-design-as.html)). The demo network should therefore be the team's own travel router with isolation off and **no WAN**. Laptop A, the requester, joins only that router. Laptop B, the gateway, joins it plus a USB-tethered phone. Pulling B's tether demonstrates queueing, and plugging it back demonstrates the automatic flush. Add a UDP broadcast beacon (about 20 lines of code) and a QR code carrying `ip:port` as fallbacks. BLE, Wi-Fi Direct, libp2p and WebRTC are out of scope for 20 hours. Transport is plain TCP with length-prefixed encrypted frames. Use neutral service names (`swarm-7f3a`, not "Alice's MacBook"), because mDNS leaks hostnames ([Aruba Threat Labs](https://community.arubanetworks.com/blogs/threat-labs/2025/07/22/the-cost-of-convenience-multicast-dns-and-your-pri)).

### Gateways prove internet with a captive-portal-aware probe

An interface being up does not mean internet works. Each peer should probe `http://connectivitycheck.gstatic.com/generate_204` every 20 s and on network change. Chrome and Android accept only HTTP 204 with an empty body ([SANS ISC](https://isc.sans.edu/diary/33172)); Apple's probe expects a 200 with body "Success" ([Purple guide](https://www.purple.ai/guides/captive-portal-detection-cna-android-ncsi)). The peer then calls the answer server's own `/health`, not Tavily's `/usage`, which is limited to 10 requests per 10 minutes ([Tavily rate limits](https://docs.tavily.com/documentation/rate-limits)). The result is advertised as small TXT capability bits, as proposed in the notes: `v=1`, `id`, `net=online/portal/offline`, `metered`, `bat`, `gpu`, `q` (queue depth), `sms`, `cache`, `rtt`. Requesters filter to online peers and sort by unmetered, then on AC or battery above 30%, then lowest RTT, then shortest queue. If no ACK comes within 2 s or no answer within 12 s, they try the next gateway and back off the failed one exponentially (5 s, 15 s, 60 s). Request IDs are reused everywhere, so a late duplicate never costs a second search.

### The gateway relays blind, so its owner never sees the question

The notes resolve the privacy problem with one design. The requester seals its question to the **answer server's public key**. The gateway forwards opaque ciphertext over HTTPS to that one fixed endpoint. The server, which holds the only Tavily, Gemini and Vonage keys, returns an answer signed with Ed25519. Five benefits follow. The gateway owner never reads the query. The owner's IP touches one endpoint, so the owner never becomes an open web proxy. API keys never ship to laptops. The SMS path reuses the same pipeline. Telemetry is centralized. If the server is down, the gateway can run the pipeline with its own keys.

Pairing in the MVP is a QR code `swarm://<32-byte key>@<ip>:<port>#<name>`. All frames use PyNaCl `SecretBox` under that key, and decryption happens before any JSON is parsed. That is about 30 lines of code. Noise XX with keys pinned by the QR is the hardening path, since in XX both sides exchange static keys for mutual authentication ([Noise spec](https://github.com/trevp/noise/blob/psk2/noise.md)). Every answer is signed over `id ‖ sha256(normalized query) ‖ answer ‖ src ‖ fetched_at`, so cached answers relayed by other peers cannot be altered. The table states residual risk honestly: a paired but malicious gateway can still lie, so show provenance (gateway name, source URLs). Per-peer token buckets (for example 10 queries per minute) and owner toggles ("only on AC", "only unmetered") protect the lender. Never expose llama.cpp RPC, which its own README calls insecure ("Never run the RPC server on an open network") ([llama.cpp RPC README](https://raw.githubusercontent.com/ggml-org/llama.cpp/refs/heads/master/tools/rpc/README.md)), or Ollama, or exo beyond localhost. Compute pooling adds LAN latency for a router that already fits on every laptop. It is roadmap only.

### Tavily finds, Gemini compresses, and the byte counter makes the pitch

The wire format is short-key JSON with no compression. At 200–600 B, CBOR or MessagePack would save only key overhead.

```json
{"v":1,"id":"<uuid7>","t":"q","q":"<≤180 B>","lang":"de","fresh":"day","ts":1764340000,"ttl":3600}
{"v":1,"id":"<same>","t":"a","a":"<≤480 B>","src":["bvg.de/…"],"at":1764340003,"gw":"<fp>","sig":"<Ed25519>"}
```

Sealed and framed, a question plus answer is about **0.9 KB**. The median mobile home page in 2025 weighed **2,559 KB**, of which images were 911 KB and JavaScript 632 KB ([Web Almanac 2025](https://almanac.httparchive.org/en/2025/page-weight)). One swarm answer therefore moves about **2,800 times fewer bytes than opening one page**, before counting the search page or a second article. Log `bytes_on_wire` for every message and show it live next to "2.5 MB if you'd opened the page". It is the most persuasive number in the pitch because it is measured, not cited.

On the answer server, normalize the query and look up `sha256(norm_q + freshness_bucket)` in the cache. On a miss, call Tavily `/search` with `search_depth:"basic"` set explicitly. Otherwise `auto_parameters` can silently upgrade to advanced, which costs 2 credits ([Tavily SDK](https://docs.tavily.com/sdk/python/reference)). Use `max_results: 4`, `chunks_per_source: 2`, `include_answer: false`, and `time_range` from the router's `recency`. Skip `max_age_hours`, which can trigger 434 capacity errors under load ([Tavily API reference](https://docs.tavily.com/documentation/api-reference/endpoint/search)). Basic search costs **1 credit**, the free plan has **1,000 credits a month** and **100 requests per minute**, and pay-as-you-go is $0.008 per credit ([Tavily credits](https://docs.tavily.com/documentation/api-credits); [Tavily rate limits](https://docs.tavily.com/documentation/rate-limits)). Then call `gemini-3.1-flash-lite` (**$0.25 input / $1.50 output per 1M tokens**; `gemini-2.5-flash-lite` is $0.10/$0.40), with a structured-output schema `{a ≤480 B, sms ≤300 GSM-7 chars, src ≤3 short URLs, conf}` and the instruction "answer only from these snippets; cite; say 'not found' if unsupported" ([Gemini API pricing](https://aistudio.google.com/docs/pricing)). At about 3,000 input and 150 output tokens, that is roughly **$0.001 per answer**. Note that `gemini-2.5-flash` is deprecated and reroutes on 1 Dec 2026 ([Gemini API pricing](https://aistudio.google.com/docs/pricing)). Pin model names in the README, as the Gemini side challenge demands.

### The outbox and the signed cache make "never says no connection" honest

Each device keeps a SQLite outbox in WAL mode, with states `queued`, `sent`, `answered`, `expired` and `failed`. It flushes when a peer advertises `net=online`, when the device's own probe succeeds, or on a backoff timer from 5 s to 5 min. TTLs follow freshness: about 1 hour for "now", 24 hours for "day", 7 days for "any". Expired items surface as "question too old, ask again?" instead of disappearing. Peers gossip a compact index of `(key_prefix8, fetched_at, ttl)` and ask each other before going upstream. Answers keep their original signature, so any peer can relay them, and the second person asking the same question costs zero upstream bytes. Five thousand entries is about 5 MB. Semantic deduplication with Qwen3-Embedding is a stretch goal. The UI copy is the honest version of the slogan: **"Queued, will send automatically when any device gets signal"**. The pitch line: "Without any signal at all, it waits. It never pretends to search."

### SMS is the last resort, and it needs a phone

Laptops cannot send SMS. The SMS path is therefore a phone, the user's own or a phone peer, texting a Vonage virtual number. Vonage POSTs a JWT-signed inbound webhook, signed by default for the Messages API ([Vonage signed webhooks](https://developer.vonage.com/en/messages/concepts/signed-webhooks)). The server verifies the JWT, returns 200 at once (other responses trigger retries), and deduplicates on `message_uuid` ([Telekom/Vonage webhooks guide](https://docs.developer.telekom.com/en/concepts/guides/webhooks)). It then runs the same Tavily-then-Gemini pipeline and replies through `/v1/messages`. Encoding is where cost hides. A single SMS holds **160 GSM-7 or 70 UCS-2 characters**, and concatenated segments hold 153 or 67 ([Twilio](https://www.twilio.com/docs/glossary/what-sms-character-limit)). One emoji or smart quote forces UCS-2 and more than doubles the segment count. Cap answers at **2 GSM-7 segments (306 characters)**, ASCII only, with one short source domain. Germany prices conflict 15-fold across secondary sources for Vonage. Twilio's list price for Germany is **$0.094 per message** ([Twilio DE](https://www.twilio.com/en-us/sms/pricing/de)), so read the real rate in the Vonage dashboard before quoting it on stage. End-to-end latency is unmeasured and estimated at 10–30 s. Show a live timer rather than promising a number. Never say "without any connection": SMS uses the cellular network. If phone-peer code is not ready, the honest minimal demo is a teammate texting the number from a real phone, with the reply on the phone and in the dashboard.

### An A2A facade costs two hours and earns the "agents" story

A2A is at **v1.0.0**, with nine task states and JSON-RPC, gRPC and HTTP bindings ([A2A spec](https://a2a-protocol.org/latest/specification/)). The smallest credible subset runs on the answer server and on gateway peers. It serves `/.well-known/agent-card.json` with a `web_answer` skill and the swarm capability bits, and implements `SendMessage`. That returns a `COMPLETED` task with the answer as an artifact, or `SUBMITTED` when queued, or `REJECTED` when over quota. `GetTask` lets queued tasks be polled. Do not run A2A JSON over the constrained link; keep the 0.9 KB frames there. Wrapping the swarm as one MCP tool, `swarm_web_answer(query)`, is a one-hour bonus. It is not a peer protocol.

## Platforms route to the cloud; nobody we found borrows a neighbour's signal

### The landscape has four neighbours and no occupant

| Category | Examples | What they do | What they don't |
|---|---|---|---|
| Platform hybrid assistants | Apple's three-tier Siri: on-device, Private Cloud Compute, Google Cloud ([MacRumors](https://macrumors.com/2026/06/08/apple-reveals-new-ai-architecture); [TNW](https://thenextweb.com/news/apple-wwdc-2026-siri-ai-gemini-ios-27)); Gemini Nano in AICore with cloud fallback ([Android Developers](https://developer.android.com/ai/gemini-nano)) | Route between on-device and cloud | Fall back to the cloud; no evidence of peer relay, queueing or shared answers |
| Local LLM apps | Ollama, LM Studio, Jan, Msty ([tech-insider](https://tech-insider.org/ollama-vs-lm-studio-vs-jan-2026/)) | Offline chat | Web search needs your own internet; Ollama's search is a cloud API ([Ollama](https://ollama.com/blog/web-search)) |
| Notch apps and agent pets | Vibe Island ([site](https://vibeisland.app/)), CodeIsland ([GitHub](https://github.com/wxtsky/CodeIsland)), Coucou, Notchi, Hopet; a 2026 roundup lists 12 notch apps for agents ([crestnotch](https://crestnotch.app/best-notch-apps-for-ai-agents)) | Status and Allow/Deny for cloud coding agents | They are status surfaces, not agents; none works offline |
| Offline mesh and AI relays | Bitchat BLE mesh ([GitHub](https://github.com/permissionlesstech/bitchat)); Meshtastic AI bots with one connected node ([adrelien](https://adrelien.com/how-to-add-chatgpt-to-your-meshtastic-network/)); Lentera hotspot microserver ([Google](https://blog.google/technology/developers/developers-changing-lives-with-gemma-3n/)) | Move text with no internet; relay AI through one gateway node | Need radios or dedicated hardware; no automatic gateway selection among everyday devices; Bitchat is messaging only |

The gap is the combination. It is a user-owned router with four outcomes (local, own uplink, peer, queue), automatic borrowing among everyday devices with no extra hardware, answer-sized traffic that survives SMS, a signed shared cache, and a pet that makes the fallback loop visible.

### Usefulness rests on travel, cost and crowds, not dead zones

Germany's paper coverage is high. As of June 2026, **more than 98% of the area has 4G or 5G** and 96.2% has 5G ([Gigabit-Grundbuch](https://gigabitgrundbuch.bund.de/GIGA/DE/MobilfunkMonitoring/start.html)). Single-operator 5G coverage is far lower: Telekom about 87%, Vodafone about 75% ([BNetzA](https://www.bundesnetzagentur.de/SharedDocs/Pressemitteilungen/DE/2025/20251215_5G.html)). A "Germany is a dead zone" pitch would collapse under a judge's phone. The defensible frame is that no-connection moments are short, frequent, and hit exactly when people need answers. In a 2022 Verivox survey, **53% of German mobile users reported frequent drops**, and 62% did so on trains and autobahns ([IamExpat](https://www.iamexpat.de/expat-info/german-expat-news/patchy-mobile-signal-regularly-experienced-majority-german-population)). Fast ICE internet will take **"at least until 2027"** ([inside-digital](https://www.inside-digital.de/news/schnelles-internet-im-ice-warum-du-mindestens-bis-2027-warten-musst)). Lufthansa Group's free Starlink Wi-Fi launched in August 2026 but finishes its fleet rollout only **by 2029** ([Future Travel Experience](https://futuretravelexperience.com/2026/08/lufthansa-group-launches-free-high-speed-starlink-connectivity-as-850-aircraft-rollout-begins/)). In the latest cable.co.uk edition (2023), German mobile data cost **$2.14 per GB against Italy's $0.09**, about 24 times more ([cable.co.uk](https://bestbroadbanddeals.co.uk/mobiles/worldwide-data-pricing/)). The hackathon venue's own Wi-Fi is the live example. Name a persona: Lena on the ICE between Hamburg and Berlin.

### Claim what the eval and the logs prove, and nothing more

| Claim | Status | Basis |
|---|---|---|
| "Apple, Google and Microsoft assistants fall back to the cloud; we found none that relays through a nearby device" | Safe, phrased as "we found no evidence" | Landscape table above |
| "Local AI apps answer offline, but their web search needs your own internet" | Safe | Ollama web search is a cloud API |
| "Notch pets visualize cloud agents; ours is the agent, and it works offline" | Safe | Landscape table above |
| "Our router beats its base model by X points on held-out data" | Safe only with the eval table | Your own results |
| "The device you borrow from never sees your question" | Safe if the blind relay is built | Sealed box to the answer server |
| "First AI over a mesh" or "first to borrow connection" | Avoid | Meshtastic AI bots, Lentera |
| "Unique on-device/cloud routing" | Avoid | Apple's three-tier Siri |
| "Fully private" | Avoid | The answer server sees queries |
| "Works with no connection at all" | Avoid | It queues; SMS uses cellular |
| "Runs on Windows and Linux" | Only for what is demonstrated | Demo laptop B |

The predictable objection is "isn't this just tethering?". The answer has five parts. There is zero manual setup. Answers are about 0.9 KB against megabytes, so it works on one bar. It queues when nothing is connected and falls back to SMS. Shared answers cost the second asker nothing. And the lender's IP touches one endpoint and never sees the question. Coucou deserves a specific mention as the closest UI precedent: an app with MIT-licensed code whose mascot sits in the notch and approves agent permission requests, natively on macOS and through Tauri 2 on Windows and Linux ([Coucou README](https://github.com/Louis-CFM/coucou)). The novelty lies in what the pet mirrors and in the agent behind it, not in the notch.

## Four side challenges ride on the core path for free

The brief requires at least four partner technologies. **distil labs, Tavily, Gemini and Vonage** are all in the core request path, and Aikido makes five at almost no cost.

| Challenge | Integration | Requirement (per brief) | Effort | Priority |
|---|---|---|---|---|
| distil labs (main track) | The router, live in the demo | Train with distil, use in demo, show results vs base on held-out examples | Critical path | Must |
| Gemini | Summarizer on every web answer; cloud ceiling and judge in the eval | Gemini in the live core path; public repo, clean commit history, model docs, no exposed keys | ~1 h | Must |
| Tavily | The only web access in the system; show "Tavily payload X KB vs swarm Y B" | Best use of Tavily | ~1 h | Must |
| Vonage | Verify v2 OTP admits a new device: trigger, SMS code to owner, code typed in the notch, granted or denied; Messages API SMS fallback second | Trigger, OTP via a Vonage API, verification step, access granted or denied | ~2 h + ~2 h | Must (Verify), Should (SMS) |
| Aikido | Connect the repo at kickoff, fix findings Sunday 08:00–10:00 | Screenshot of final report; fewest remaining vulnerabilities wins | ~1.5 h | Must |
| Gradium | Pet voice: Phonon 31M on device offline, realtime API online | Integrate Gradium's realtime voice API | ~3 h | Stretch, gated at 07:00 |
| ClickHouse | Event log (route, bytes, latency, queue wait) behind the bytes-saved chart; telemetry itself queues offline | Unverified | ~1.5 h | Stretch, gated at 07:00 |

Use Verify's SMS channel, not silent auth. Silent auth runs over cellular IP and fails on Wi-Fi-only sessions ([Vonage](https://www.vonage.com/resources/articles/how-silent-authentication-works/)). The OTP request travels through whichever device has an uplink, which neatly exercises the swarm itself. For Gradium, Phonon's **31M English model is Apache-2.0 at about 64.5 MB, while the 40M model is CC BY-NC** ([MarkTechPost](https://www.marktechpost.com/2026/10/22/gradium-phonon-31m-on-device-tts/)). distil labs has already published a demo pairing its small models with Phonon ([distil blog](https://www.distillabs.ai/blog/)), but the challenge names the realtime API, so ask the Gradium mentor before investing.

## Five owners, five checkpoints, one deadline

### Each person owns a deliverable, not a technology

| # | Role | Owns | Never cut |
|---|---|---|---|
| P1 | ML and agent core | distil spec, seeds, training runs, packaging, eval harness, router-to-dispatch glue, NPP server | Eval table vs base and Gemini |
| P2 | Swarm | `peerd`: discovery, prober, encrypted relay, failover, outbox, signed cache, byte counter, demo network | Peer-borrowed web answer with byte counter |
| P3 | UI shells | Tauri widget, macOS notch panel, Windows pill, Linux X11 build, cards, NPP client | Notch on the Mac |
| P4 | Answer server and partners | Cloud FastAPI: Tavily → Gemini → sign; Vonage Verify and SMS; A2A facade; Aikido; key hygiene | Vonage OTP join, no exposed keys |
| P5 | Pet, product and proof | Plovik art and animation, held-out test set (with P2 and P4 as second labellers), storyboard, README, video, pitch, submission | README, video, submission |

The held-out set is written by P5 and P2, never by P1, who writes the seeds. That separation is the leakage defense judges will ask about.

### Saturday 28 November, hour by hour

Times assume hacking began around 15:00, as the research notes do. If the team started earlier, keep Sunday's times fixed and spend the extra Saturday hours on run #2 headroom.

| Time | P1 ML and core | P2 Swarm | P3 UI | P4 Server and partners | P5 Pet and product |
|---|---|---|---|---|---|
| 15:00–15:30 | **All:** freeze scope to the demo script; repo with `.gitignore` and `.env.example`; connect Aikido; distribute Tavily, Gemini, Vonage and distil keys; ask distil staff about credits, concurrency and run time | | | | |
| 15:30–16:30 | Task description, tool schema, ~50 seeds (DE/EN) | `peerd` skeleton: asyncio TCP, SecretBox with hard-coded key | Tauri skeleton; mock core emitting NPP events | Answer server: Tavily → Gemini → sign; Vonage account; whitelist team numbers | Plovik base SVG; venue test-collection form live; set up travel router |
| 16:30–17:00 | Smoke run; inspect generated rows | Length-prefixed frames, local `/ask` | Start macOS NSPanel spike | Deploy answer server to cloud | Eye set |
| **17:00** | **Checkpoint: launch full jobs for Qwen3.5-2B and 0.8B** | | | | |
| 17:00–19:00 | Eval harness; base-model baseline; test llama-server tool parsing with Qwen3.5; stub router (base + grammar) | zeroconf discovery, TXT capability bits, prober | Notch spike continues | Verify v2 flow: request, check, result | Antenna variants; write minimal pairs |
| **19:00** | | | **Gate: Tauri notch works, or switch the Mac shell to DynamicNotchKit** | | |
| 19:00–20:00 | Core: router → local assistant or `peerd /ask` | A → B → server relay hop | Pill, state rendering, permission card | OTP end to end on a real phone | Kazan prop; storyboard |
| **20:00–20:45** | **Integration test #1:** A (no WAN) asks a fresh question, stub router says web, B relays, answer appears in A's notch with byte count; a timeless question answers locally. Fix the top 3 blockers | | | | |
| 20:45–21:15 | Dinner; check distil run status | | | | |
| 21:15–23:00 | NPP server: hello, events, first-wins responses, expiry, audit log | SQLite outbox, auto-flush on gateway appearing | Wire all pet states to the two layers; OTP card | **22:00 gate:** Verify done, then start the SMS webhook | Finish pet animations, Reduce Motion poses |
| 23:00–01:00 | Model #1 lands (6–12 h window): download, convert, evaluate | Signed cache, peer-cache lookup, byte counter | Windows pill on laptop B; owner-side consent card | SMS inbound/outbound; A2A card and `SendMessage` | Label held-out set with P4; README skeleton |
| **01:00** | **Checkpoint: launch run #2 only for a clear failure mode, with failure-driven top-up rows; otherwise keep #1** | | | | |
| 01:00–03:00 | Eval charts, model card draft | Gateway failover and backoff | Sleep | Aikido scan triage; secret scan | Sleep |
| 03:00–07:00 | Sleep | Sleep | Linux X11 build; polish | Sleep | Slides draft; partner docs |

### Sunday 29 November, hour by hour

| Time | Work |
|---|---|
| **07:00–08:00** | **Integration test #2** with the real fine-tuned router: run the full demo script 3 times, log every failure |
| 08:00–10:00 | Fix demo-path bugs only. P4: Aikido fixes and final screenshot. P1: final eval; swap in run #2 only if it landed by 08:30 and wins. Stretch goals (Gradium, ClickHouse) only if everything was green at 08:00 |
| **10:00** | **Code freeze.** Only demo-breaking fixes after this, tagged in git |
| 10:00–11:30 | Record the 2-minute video (screen capture plus a phone camera on the notch and devices, several takes) and a full-length backup of the live demo |
| 11:30–12:30 | Edit the video to 2:00 or less. Finalize the README: setup, architecture diagram, eval table, model card, partner docs, Aikido screenshot, third-party notices |
| 12:30–13:30 | Make the repo public; final secret scan; fill the form; upload the video |
| **13:30** | **Submit.** Keep the last 30 minutes as buffer before the 14:00 hard deadline |

### Cut lines are decided at checkpoints, not in panic

At 19:00, a failed Tauri notch spike switches the Mac shell to DynamicNotchKit; the web UI is kept. At 20:00, a failed integration test #1 drops SMS fallback, Gradium, ClickHouse and Linux; Vonage Verify and the Windows pill on laptop B stay. At 22:00, if Verify is not done, SMS fallback is cancelled. At 01:00, a weak run #1 triggers run #2 while the stub router keeps the demo alive. At 07:00, a flaky shared cache reduces the queue demo to one device. Six things are never cut: the offline local answer, a peer-borrowed web answer with a byte counter, the fine-tuned router used live, the held-out eval against base and Gemini, the Vonage OTP join, and the README.

## Scripts for the live demo, the 2-minute video and the 5-minute pitch

### Three laptops, two phones and one router make the demo

Use a MacBook with a notch as **laptop A** (requester), connected only to the team's no-WAN travel router. Use the Windows RTX 4060 laptop as **laptop B** (gateway, showing the Windows pill and the owner's consent card), on the router plus a USB-tethered phone. An optional **laptop C** (second Mac, or Linux on Xorg) demonstrates the cache hit. A second phone receives the Vonage OTP and sends the SMS question. The answer server runs in the cloud with independent connectivity. "Offline" means **no internet route**, shown by `ping 8.8.8.8` failing, never by switching off the Wi-Fi radio, which would also cut the swarm link. Pre-load all models, pre-warm the gateway, and pin cached answers for the exact demo questions in case the venue uplink dies.

### 2-minute video (target 1:55)

| Time | Visual | Voice-over / on-screen |
|---|---|---|
| 0:00–0:10 | ICE window, phone showing "No connection"; Plovik's antenna droops | "98% of Germany has coverage on paper. On the train it's 'no connection' again." Lower third: BNetzA June 2026; Verivox: 53% report frequent drops |
| 0:10–0:25 | Title card "An AI that never says 'no connection'"; three icons: router, swarm, gateway | "Meet Plovik, an offline-first agent that lives in your notch." |
| 0:25–0:45 | Laptop A: `ping` fails. Ask "Fasse notes_hackathon.md zusammen". Steam puff, badge LOCAL | "A tiny router we fine-tuned with distil labs decides: this stays on your laptop." |
| 0:45–1:10 | Ask "Is there a BVG strike today?". Antenna stretches toward laptop B; Anna's pill shows "Allow Rafi today"; answer appears with "via B · 0.9 KB vs 2.5 MB" | "Fresh facts needed. No internet here, but a teammate's laptop has signal. It relays our sealed question, Tavily searches, Gemini compresses, and only the answer travels." |
| 1:10–1:25 | Pull B's tether, ask again; Plovik sits in the pot "1 queued". Replug; answer pops in, Plovik bows. Laptop C asks the same: "cache · 0 bytes" | "Nothing connected? It waits, never pretends. And the swarm shares every answer." |
| 1:25–1:40 | New phone asks to join; OTP card; Vonage SMS arrives; code typed in the notch; "access granted" | "Only devices you approve join, verified by a Vonage one-time code." |
| 1:40–1:55 | Eval table: base vs tuned 2B vs tuned 0.8B vs Gemini (accuracy, web recall, latency, offline yes/no); partner logos | "Our router beats its base model by X points on held-out data, fully offline. Built with distil labs, Tavily, Gemini, Vonage and Aikido." |
| 1:55–2:00 | Plovik waves; repo URL | none |

### 5-minute finalist pitch

Open with a hook (0:00–0:30): "Raise your hand if the venue Wi-Fi failed you this weekend." Follow with one line of problem and the official numbers: 98% area coverage, yet a majority reporting drops, trains not before 2027, flights not before 2029, data at about 24 times Italy's price. The live demo (0:30–2:30) is the unbroken sequence above. One presenter talks and one driver types, and a backup recording waits on a hotkey. How it works (2:30–3:15) needs four sentences. The router decides on the device. The network layer picks own uplink, then peer, then SMS, then queue. The answer server compresses Tavily results with Gemini to a byte budget and signs them. The cache is shared. The proof section (3:15–4:00) shows the eval table in distil's own style: set size, metric, base, tuned, cloud. Add one sentence on how the seed and test sets were kept apart, plus the live bytes-saved total and router latency in milliseconds. Positioning (4:00–4:30) is the claims table compressed: platforms fall back to the cloud, local apps cannot search offline, mesh bots need radios, and this is the zero-hardware, automatic version with a pet people want to look at. The close (4:30–5:00) is the roadmap (BLE transport, phone companions, offline voice through Phonon, fleet analytics) and the line "It never says 'no connection'." Past winners in this space were praised for a **"robust offline fallback loop"** and concrete numbers, such as Gem-Care's WER of 19.0% against 32.7% for its base model ([Google blog](https://blog.google/innovation-and-ai/technology/developers-tools/winning-entries-gemma-4-good-challenge/)). Plovik's state machine *is* that loop, so every transition belongs on screen. Rehearse three times with a timer.

## Twelve risks with pre-decided mitigations

| # | Risk | Mitigation | Checkpoint |
|---|---|---|---|
| 1 | distil training lands late, underperforms, or exhausts the $50 credit | Smoke run first; launch by 17:00; ask staff for credits; stub router (base + grammar) keeps the demo alive | 17:00, 01:00 |
| 2 | Eval not credible: leakage, tiny set, no base comparison | Different authors for test and seeds; ~150 items; identical prompts across systems; CIs plus McNemar; commit raw outputs | 01:00 |
| 3 | Qwen3.5 tool template breaks in llama.cpp, or the download is not GGUF | Test the base GGUF in hour one; download model #1 at once; Qwen3-1.7B fallback; conversion budgeted | 17:00–19:00 |
| 4 | Venue Wi-Fi isolation, firewall or Local Network prompts break discovery | Own travel router; QR `ip:port` fallback; pre-grant Windows Firewall and macOS Local Network on demo machines | 20:00 |
| 5 | "Offline" toggled by switching off Wi-Fi kills the peer link | Offline means no WAN on the swarm router; show `ping` failing | Rehearsal |
| 6 | Tauri cannot place a panel over the notch | 19:00 gate; DynamicNotchKit shell with the same web UI | 19:00 |
| 7 | Judges read the relay as tethering | Byte counter, blind relay, queue, shared cache, SMS, local answers that never touch the network | Pitch rehearsal |
| 8 | API key leaks into the public repo (disqualifies for Gemini and Aikido) | `.env` ignored from minute 0; keys only on the answer server; secret scan before publishing; rotate anything ever committed | 12:30 |
| 9 | Vonage trial limits, number provisioning, SMS delays in Germany | Whitelist numbers at 15:30; OTP tested by 19:00; SMS fallback optional; non-DE number as backup | 19:00, 22:00 |
| 10 | Local models slow or out of memory beside the UI | 2B router; 2B assistant on 8 GB machines; pre-load; measure and show latency | 07:00 |
| 11 | Scope creep: voice, ClickHouse, Wayland, BLE | Stretch goals unlock only after integration test #2 passes | 07:00 |
| 12 | Submission failure: video over 2:00, private repo, late upload | Freeze 10:00; video locked 12:30; submit 13:30; P5 owns the checklist | 13:30 |

## Decisions to make now

| # | Decision | Recommendation | Fallback or trigger | Owner | By |
|---|---|---|---|---|---|
| 1 | Router task framing | `chat-completion` with `web_search` and `answer_locally`; connectivity and permission stay deterministic | QA label-only classifier if the smoke run shows tool-call trouble | P1 | 16:00 |
| 2 | Router students | Qwen3.5-2B primary; Qwen3.5-0.8B in parallel if concurrency and credits allow | Qwen3-1.7B | P1 | 16:30 |
| 3 | Teacher | `openai.gpt-oss-120b` (or GLM-5.3); Gemini only as evaluation and cloud ceiling | none needed | P1 | 16:30 |
| 4 | Runtime | `llama-server` with GGUF everywhere; thinking disabled | Ollama | P1 | 16:00 |
| 5 | UI shell | Tauri 2 on all OSes with `tauri-nspanel` on macOS | DynamicNotchKit shell at the 19:00 gate | P3 | 15:30 |
| 6 | Core language and process | One Python 3.12 asyncio daemon: router client, policy, NPP, `peerd` | none needed | P1, P2 | 15:30 |
| 7 | Pet | Plovik, code-drawn SVG + CSS, two layers; no Rive unless someone pays for a seat | 32 px sprite sheet | P5 | 15:30 |
| 8 | Gateway design | Blind relay to a cloud answer server holding all keys | Gateway runs the pipeline with its own keys | P2, P4 | 15:30 |
| 9 | Demo hardware | Mac A requester, Windows RTX laptop B gateway, own no-WAN router, USB tether, second phone | Spare phone hotspot as backup LAN | P5 | 15:30 |
| 10 | Vonage scope | Verify v2 device join is core; SMS fallback only if Verify works by 22:00 | Teammate texts the number live | P4 | 22:00 |
| 11 | Side challenges | distil, Gemini, Tavily, Vonage, Aikido in the core path; Gradium and ClickHouse stretch | Unlock at 07:00 if green | All | 15:30 |
| 12 | Repo license and reuse | MIT or Apache-2.0; no GPL or AGPL copying; `THIRD_PARTY_NOTICES`; README reuse log | none needed | P5 | 15:30 |
| 13 | Platform claim | Show Mac notch plus Windows pill live; Linux only if the X11 build runs by freeze | Linux as roadmap | P3, P5 | 07:00 |
| 14 | Stage roles | One presenter, one driver at the keyboard | none needed | All | 12:30 |

## Facts to verify on site

| # | Fact | Why it matters | How to settle it |
|---|---|---|---|
| 1 | Hacking start time, pitch format, video rules beyond "2-minute demo", stage setup | Shifts the whole schedule and demo topology | Organizers at kickoff |
| 2 | distil hackathon credits, cost per job, concurrent jobs per account, real queue and training time | Decides one or two parallel runs and whether run #2 fits | distil staff at kickoff |
| 3 | distil download contents (GGUF? quantization? LoRA only?) | Packaging time on the critical path | Download model #1 immediately |
| 4 | Qwen3.5 students enabled on the event account; German training quality | Student choice and the German column | distil staff; smoke run |
| 5 | llama-server parses Qwen3.5 tool calls without a custom template | Router serving | Test the base GGUF in hour one |
| 6 | Which sponsors count toward the 4-partner rule | Eligibility | Hackathon dashboard |
| 7 | Whether Gradium's challenge accepts Phonon or requires the realtime API | Whether voice is worth 3 hours | Gradium mentor, Saturday evening |
| 8 | Vonage trial whitelisting, German inbound number provisioning, real DE per-segment price, Verify v2 availability | OTP and SMS demo feasibility; any cost quoted on stage | Vonage dashboard; Vonage mentor |
| 9 | Gemini model names and free-tier rate limits for `gemini-3.1-flash-lite` | Core-path reliability; README model docs | AI Studio |
| 10 | Tavily free credits sufficient; any hackathon credit grant | 1,000 answers per month on free | Tavily mentor |
| 11 | `tauri-nspanel` exposes custom window levels and `collectionBehavior` | Mac notch in Tauri | 19:00 spike |
| 12 | Phone hotspots forward client-to-client and multicast traffic | Backup swarm LAN | Test on team phones |
| 13 | Windows Firewall and macOS Local Network prompts on demo machines | Discovery on stage | Pre-grant the night before |
| 14 | Licenses of the original Parakeet weights, the current Piper engine, LFM2.5 and FunctionGemma | Clean public repo if voice or those students are used | Model cards, repos |
| 15 | ClickHouse Cloud trial terms | Only if the stretch goal unlocks | ClickHouse mentor |
| 16 | How the "built new" rule treats open-source dependencies | Reuse of DynamicNotchKit, Coucou patterns | Organizers |

## Conclusion

The research changes what the router is for. It is less a bandwidth saver than a **staleness detector**. Small local models are confidently wrong about facts most of the time, so a router that knows when to look things up, and writes a private-data-free query when it does, is a correctness feature that also happens to make SMS-sized answers possible. In the same way, "never says no connection" cannot mean "always answers". It means the agent always tells the truth about where an answer is coming from and when it will arrive. That turns the pet from decoration into the product's trust surface: an antenna that never shows online while a request sits in the pot is a stronger privacy-and-honesty statement than any slide.

Two design moves change the competitive picture. The blind relay turns the obvious "isn't this tethering?" objection into an advantage that tethering cannot offer: the lender never sees the question and never becomes a proxy. And the outbox plus signed cache make the swarm useful even when nobody is connected, which no hotspot can claim. The winning margin will not come from more features. It will come from two numbers measured live on stage, the held-out accuracy jump over the base model and the bytes on the wire against a page load, both produced by a demo that degrades gracefully at every checkpoint.
