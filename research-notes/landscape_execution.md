# Landscape and Execution Plan: Offline-First Notch Pet AI Agent (Big Berlin Hack, 28-29 Nov 2026)

Research date: Sat 28 Nov 2026. Sources dated before 2026 are marked "(older)". Several pages could not be opened (tagesschau, Spiegel, and Opensignal returned errors or blocks). Facts from those pages come from search-result excerpts or search summaries and are marked "(excerpt only)". Firecrawl credits ran out partway through the session, so the remaining pages were read with WebSearch and WebFetch.

## Q1. Competitive landscape (late 2026): who exists, what they do not do, which differentiation claims are defensible

### Takeaway
Big-platform assistants (Apple, Google, Microsoft) already route between on-device and cloud models. Their fallback when the local model is not enough is "go to the cloud", and we found no evidence that any of them borrows a nearby device's connection, queues requests for later, or shares answers across devices. Local LLM apps (Ollama, LM Studio, Jan, Msty) work offline for chat, but their web search needs internet. Mac notch apps and desktop pets are status surfaces for cloud agents, not agents themselves. The closest prior art for "borrow a peer's connection for AI" is hobbyist Meshtastic LoRa bots, which use one internet-connected gateway node. So the team should say "first zero-hardware, automatic, consumer version", not "nobody has done this".

### Cited Findings
**Platform hybrid assistants**
- Apple Siri AI (WWDC, June 2026) is a three-tier system. Simple tasks stay on device with Apple's own models. Moderately complex requests go to Private Cloud Compute. The heaviest reasoning goes to Google Cloud. — [The Next Web](https://thenextweb.com/news/apple-wwdc-2026-siri-ai-gemini-ios-27); [MacRumors, 8 Jun 2026](https://macrumors.com/2026/06/08/apple-reveals-new-ai-architecture)
- The rebuilt Siri reportedly runs on a custom model of about 1.2 trillion parameters based on Gemini, hosted on Google Cloud with Nvidia B200 GPUs. Reports conflict on whether it runs on PCC or on Google Cloud. — [The Next Web](https://thenextweb.com/news/apple-wwdc-2026-siri-ai-gemini-ios-27)
- Some Siri AI features use the Spotlight index and App Toolbox entirely on device. The highest-tier on-device capabilities are limited to newer machines with more RAM. — [The Next Web](https://thenextweb.com/news/apple-wwdc-2026-siri-ai-gemini-ios-27); [Let's Data Science](https://letsdatascience.com/news/apple-restricts-on-device-ai-to-select-hardware-subscription-28228522)
- (older, June 2024) Apple introduced Private Cloud Compute as the server-side extension of on-device Apple Intelligence. — [Apple Security Research](https://security.apple.com/blog/private-cloud-compute/)
- Gemini Nano runs inside Android's AICore system service. The ML Kit GenAI APIs are built on it and support offline use. Google's docs list on-device limits (token, hardware, and capability limits) and suggest falling back to cloud models when on-device is unavailable. — [Android Developers: Gemini Nano](https://developer.android.com/ai/gemini-nano); [ML Kit GenAI](https://developers.google.com/ml-kit/genai)
- Gemini Nano 4 is described as built on the Gemma 4 architecture (Android Developers Blog, July 2026). — [Android Developers Blog](https://android-developers.googleblog.com/2026/07/android-on-device-inference.html)
- Chrome's built-in Prompt API reportedly became stable in Chrome 148 after Google I/O 2026. It can run without internet. Desktop requirements are high (about 16 GB RAM or more). — [Impress Watch](https://forest.watch.impress.co.jp/docs/news/2112093.html) (secondary source)
- (older, May 2024) Microsoft introduced Copilot+ PCs with NPUs for on-device AI. — [Microsoft Blog](https://blogs.microsoft.com/blog/2024/05/20/introducing-copilot-pcs/)

**Local AI desktop apps**
- Ollama, LM Studio, and Jan dominate local and offline AI desktop use. Licenses: Ollama MIT, Jan AGPL-3.0, LM Studio proprietary but free. All three support MCP. — [tech-insider](https://tech-insider.org/ollama-vs-lm-studio-vs-jan-2026/) (self-published comparison)
- Msty is a front end over Ollama, llama.cpp, and MLX that can also plug in cloud providers. Its free tier reportedly includes web search. — [LocalAIMaster](https://localaimaster.com/blog/msty-vs-ollama-vs-lm-studio)
- Ollama launched a web search API on 24 Sep 2025. It needs an API key from a free Ollama account and is served from Ollama's cloud (`POST https://ollama.com/api/web_search`, default 5 results, max 10). — [Ollama blog](https://ollama.com/blog/web-search); [Ollama docs](https://docs.ollama.com/capabilities/web-search)
- GPT4All and AnythingLLM: not researched this session (see Gaps).

**Mac notch and companion apps for AI agents**
- Vibe Island turns the MacBook notch into a control center for Claude Code, Codex, Cursor, and 27 other agents. It shows their status, lets you approve permission requests (Allow/Deny), and answers agent questions from the notch. — [vibeisland.app](https://vibeisland.app/)
- CodeIsland is open source and shows real-time status, approvals, and replies for more than 30 AI coding tools. Architecture: an agent hook calls a native Swift bridge, which talks over a Unix socket to the notch UI. It has iPhone, Watch, and ESP32 companions. — [GitHub wxtsky/CodeIsland](https://github.com/wxtsky/CodeIsland)
- A different CodeIsland fork includes a "pixel cat companion" and 8-bit sound effects. — [cmux discussion #2607, Apr 2026](https://github.com/manaflow-ai/cmux/discussions/2607)
- Both were inspired by the original claude-island. — [GitHub wxtsky/CodeIsland](https://github.com/wxtsky/CodeIsland)
- A 2026 roundup lists 12 notch apps for AI agents, including CodeIsland, Pushary Isle, Coucou, NotchIA, ClaudeNotch, and Crest. — [crestnotch.app](https://crestnotch.app/best-notch-apps-for-ai-agents)
- NotchDodo puts AI usage, calendar, files, and notes in the notch. — [codehype.ai](https://www.codehype.ai/blog/notchdodo-macbook-dynamic-island)

**AI desktop pets**
- Hopet (MIT, 2026) shows live Claude Code and Codex CLI state through animations and speech bubbles via CLI hooks. — [Hopet README](https://raw.githubusercontent.com/BinaryFroggy/Hopet/main/README.en.md)
- AgentPet shows a pixel pet that reacts to agent activity, with tamagotchi-style progression. — [GitHub ntd4996/agentpet](https://github.com/ntd4996/agentpet)
- OpenPets is a pet platform that coding agents can drive through MCP. — [OpenPets README](https://raw.githubusercontent.com/alvinunreal/openpets/main/README.md)
- DeskPet (an AI otter) needs an Anthropic API key. — [Product Hunt](https://www.producthunt.com/products/deskpet-ai-otter-desktop-companion)
- PawPal uses OpenAI, Claude, or a compatible LLM. — [SourceForge](https://sourceforge.net/p/pawpal/)
- Dinoki is a SwiftUI companion of under 5 MB with no backend server. — [AlternativeTo](https://alternativeto.net/software/dinoki/about)

**Offline mesh and connection-borrowing prior art**
- Bitchat is a Bluetooth LE mesh messenger with no internet. Messages can hop up to 7 times and are stored and forwarded when a recipient is offline. It falls back to the Nostr protocol over the internet when connectivity exists. It is a messaging app, not AI. — [GitHub permissionlesstech/bitchat](https://github.com/permissionlesstech/bitchat); [Cointelegraph](https://cointelegraph.com/explained/how-jack-dorseys-new-app-lets-you-chat-without-the-internet-and-why-it-matters)
- Meshtastic AI bots use a hub-and-spoke design: one internet-connected node serves AI answers to the whole LoRa mesh. If that node loses internet, AI replies stop. — [adrelien guide](https://adrelien.com/how-to-add-chatgpt-to-your-meshtastic-network/)
- MESH-AI (beta) bridges Meshtastic to LM Studio, Ollama, or OpenAI and adds SMS and Discord routing. — [awesome.ecosyste.ms](https://awesome.ecosyste.ms/projects/github.com%2Fmr-tbot%2Fmesh-ai)
- Meshtastic messages are limited to about 230 bytes, which forces short replies. — [Habr](https://habr.com/en/articles/990588)
- Fully offline variants exist: Radio LLM runs a local LLM over 868 MHz LoRa. — [Product Hunt](https://www.producthunt.com/products/off-grid-llm-over-radio/launches); [CNX Software (older, Feb 2025)](https://www.cnx-software.com/2025/02/20/solar-powered-llm-over-meshtastic-solution-may-provide-live-saving-instructions-during-disasters/)
- Lentera (Gemma 3n Impact Challenge winner, Dec 2025) turned cheap hardware into an offline microserver. It broadcasts a local Wi-Fi hotspot to an education hub running Gemma 3n via Ollama. — [Google Blog](https://blog.google/technology/developers/developers-changing-lives-with-gemma-3n/)

### Inferences
- **Gap the project fills:** combining five things in one product.
  1. A tiny user-owned router that runs fully offline and has four outcomes, not two: local answer, web via own connection, web via a peer, or queue.
  2. Automatic borrowing of a nearby device's connection with no extra hardware: no LoRa radios, no manual tethering.
  3. Only a compact answer crosses the link, so low-bandwidth links (BLE, SMS) are viable.
  4. Answers are cached and shared across the swarm.
  5. A delightful status and permission surface: the notch pet.
- **Claims that are true and defensible:**
  - "Apple, Google and Microsoft assistants fall back to the cloud; none we found relays through a nearby peer." Phrase it as "we found no evidence".
  - "Local LLM apps answer offline, but their web search needs your own internet" (for example, Ollama's cloud web search).
  - "Notch and pet apps visualize cloud agents; ours *is* the agent and works offline."
  - "Our router is fine-tuned and beats its base model on held-out data." This claim must be backed by the eval table.
- **Claims to avoid:**
  - "First AI that works over a mesh / borrows connection": Meshtastic AI bots and Lentera-style hubs exist.
  - "Unique on-device/cloud routing": Apple's three-tier Siri is a router too.
  - "Private": the peer that runs the search sees the query.
  - Instead, say the swarm is your own or trusted devices, admitted by Vonage OTP.
- **Likely judge objection: "isn't this just tethering?"** Pre-empt it with four points:
  1. Zero manual setup.
  2. Only about 1 KB crosses the link versus a full browsing session (show a live byte counter).
  3. It works over SMS, where tethering cannot.
  4. Queue plus shared cache.
- **Reuse:** CodeIsland (Swift, notch window, hook bridge) is a reference implementation for the notch UI. Check its license before copying code, and log any reuse in the README. The hackathon requires the project to be "built new".

### Gaps
- GPT4All and AnythingLLM 2026 features were not researched.
- Copilot+ 2026 updates (Windows AI Foundry, offline Copilot features) were not verified this session. The Microsoft link is from 2024.
- We found no authoritative list of which Siri AI features work with zero connectivity.
- We did not check whether Apple's or Google's 2026 OS releases added any peer-relay feature. Absence of evidence is not proof.
- CodeIsland's license was not checked.

## Q2. Real-world usefulness evidence (Germany/EU focus): how often people lack good connectivity, and data costs

### Takeaway
Official German area coverage now looks high: more than 98% of the area has 4G or 5G and 96.2% has 5G (June 2026). Fully dead zones are a fraction of a percent, and white spots are about 1-2.3% depending on method and date. The usefulness pitch should therefore not rest on "Germany has no signal". It should rest on four things:
1. Lived experience: a majority of users report frequent drops, and commuters report it most (older survey).
2. Trains: politicians themselves say gigabit-on-train is years away.
3. Flights: free Wi-Fi is only now rolling out, through 2029.
4. Cost: Germany's mobile data was about 24x pricier per GB than Italy's in the latest cable.co.uk edition (2023).

### Cited Findings
**Official German coverage (Bundesnetzagentur / Gigabit-Grundbuch)**
- As of June 2026, about 97.8% of Germany's area has 4G from at least one operator, 96.2% has 5G (all variants), and more than 98% has 4G or 5G. — [Gigabit-Grundbuch Mobilfunk-Monitoring](https://gigabitgrundbuch.bund.de/GIGA/DE/MobilfunkMonitoring/start.html)
- As of Oct 2025, about 95% of the area had 5G, up from about 93% in 2024. By operator: Telekom about 87%, Vodafone about 75%, Telefónica about 76% (press release 15 Dec 2025). Single-operator coverage is far lower than the "any operator" figure. — [BNetzA press release](https://www.bundesnetzagentur.de/SharedDocs/Pressemitteilungen/DE/2025/20251215_5G.html)
- Regulatory target: at least 99.5% of Germany's area with at least 50 Mbit/s from 2030. — [BNetzA Mobilfunkversorgung](https://www.bundesnetzagentur.de/DE/Vportal/TK/InternetTelefon/Mobilfunkversorgung/start.html) (excerpt only)
- Pure dead zones (no operator, not even 2G) cover 0.22% of the area, and 2.21% of the area has no 4G (BNetzA data, Dec 2025). — reported via [inside-digital](https://www.inside-digital.de/news/unfassbar-so-gross-ist-das-funkloch-problem-in-deutschland-wirklich) / [teltarif](https://www.teltarif.de/arch/2026/kw28/s104636.html) (search summary; pages not opened)
- White spots (no 4G/5G from anyone) cover about 2.3% of the area (May 2025). — [Bundestag Drucksache 21/5490](https://dserver.bundestag.de/btd/21/054/2105490.pdf) (search summary)
- The digital ministry's 2025 white-spot study puts uncovered area at about 2%. The 106 white spots larger than 10 km² total 2,461 km², about one third of the uncovered area. — [BMDS Studie weiße Flecken 2025](https://bmds.bund.de/fileadmin/BMDS/Dokumente/Publikationen/251020_Studie_wei%C3%9Fe_Flecken_2025_barrierefrei-final.pdf) (search summary)
- Conflicting press figures:
  - tagesschau (25 Jun 2026): a share fell from 2.2% to 1.87% last year; BNetzA ran a nationwide mobile measurement week. — [tagesschau](https://www.tagesschau.de/wirtschaft/verbraucher/funkloecher-mobilfunk-messwoche-100.html) (excerpt only)
  - WDR (22 Apr 2026): "only 1.2% of area are white spots". — [WDR](https://www1.wdr.de/wirtschaft/handynetz-breitbandmessung-bundesnetzagentur-app-100.html) (excerpt only)
  - Spiegel headline: "3.8% of Germany is a dead zone" (3.8% Funkloch/white spots, 7.2% another category). Its date is ambiguous; the excerpt shows 30.08.2026, but the figures resemble older reports. — [Spiegel](https://www.spiegel.de/netzwelt/netzpolitik/3-8-prozent-von-deutschland-sind-ein-funkloch-a-a168f6e8-1ef0-4cc4-bfa8-e7e01e0266c4) (excerpt only)
  - These conflict. Use the official Gigabit-Grundbuch and BNetzA numbers on slides.
- BNetzA operates a crowdsourced dead-zone app and map (Breitbandmessung Funkloch-App / Netzcheck). — [breitbandmessung.de map](https://www.breitbandmessung.de/kartenansicht-funkloch)

**Experienced connectivity (users, trains)**
- (older, April 2022, Verivox representative survey) 53% of German mobile users often or very often have network problems or dropped connections, and 62% report frequent issues on trains and autobahns. — [IamExpat](https://www.iamexpat.de/expat-info/german-expat-news/patchy-mobile-signal-regularly-experienced-majority-german-population)
- The same survey per t3n: 62% among commuters; public transport and car trips tie at 39% as top dead-zone situations. — [t3n](https://t3n.de/news/?p=1466837) (search summary)
- (older, April 2025) Opensignal: users near motorways spend 0.5% of time with no signal, near railways 0.6%, and nationally 0.9%. Consistent quality was 79.3% on motorways, 77.5% on railways, and about 76% nationally. — [Opensignal](https://insights.opensignal.com/2025/04/02/the-german-mobile-experience-on-motorways-and-railways-more-bars-on-the-autobahn/dt) (search summary; page returned 403)
- Opensignal's Nov 2026 Germany report (data from 1 Jul to 28 Sep 2026) names Telekom best network on every metric. No no-signal figure was retrieved. — [Opensignal Nov 2026](https://insights.opensignal.com/reports/2026/11/germany/mobile-network-experience)
- Telekom and DB say 97% of main rail routes have LTE with 200 Mbit/s. That is an operator claim, not independent. — [CIO](https://www.cio.de/article/3696252/mobilfunk-an-bahnstrecken-verbessert-sich.html) (search summary)
- Independent outlet: fast internet on ICE trains will take "at least until 2027". — [inside-digital](https://www.inside-digital.de/news/schnelles-internet-im-ice-warum-du-mindestens-bis-2027-warten-musst)
- The federal "5G am Gleis" programme promises trains "without dead zones" in future. — [BMDS 5GamGleis](https://bmds.bund.de/themen/digitale-infrastrukturen/frequenzen-und-mobilfunk/5gamgleis)
- The Hamburg–Berlin line is planned as a gigabit test route. — [Telefónica, Oct 2024 (older)](https://www.telefonica.de/news/corporate/2024/10/bund-deutsche-bahn-und-mobilfunkanbieter-wollen-hamburgberlin-zur-innovationsstrecke-fuer-mobilfunkausbau-machen.html)
- Bild reports that DB and the mobile operators disagree on rollout and that the joint project risks failing. — [Bild](https://www.bild.de/geld/wirtschaft/deutsche-bahn-streit-um-schnelles-internet-in-den-zuegen-6a27cc409ee21b0393c8ee42) (excerpt only)
- Bitkom survey (1,006 people aged 16+): 7 in 10 train travellers use online services to check changes and delays, so connectivity matters exactly when travelling. — [Bitkom](https://www.bitkom.org/Presse/Presseinformation/Zugreisen-Online-Infos-Papiertickets) (search summary)

**Flights**
- Lufthansa Group launched free Starlink Wi-Fi on 19 Aug 2026 (FRA–FCO), free with a Miles & More account or Travel ID. The rollout covers about 850 aircraft across Lufthansa, SWISS, Austrian, Brussels, Eurowings, Discover, and Air Dolomiti, and finishes by 2029. For now it is on selected aircraft only. — [Future Travel Experience, Aug 2026](https://futuretravelexperience.com/2026/08/lufthansa-group-launches-free-high-speed-starlink-connectivity-as-850-aircraft-rollout-begins/); [One Mile at a Time](https://onemileatatime.com/news/lufthansa-group-free-starlink-wi-fi/)
- Brussels Airlines offered no Wi-Fi at all when the rollout was announced. — [One Mile at a Time](https://onemileatatime.com/news/lufthansa-group-free-starlink-wi-fi/)

**EU picture**
- 2026 5G Observatory: basic 5G reaches 96.8% of EU households, but only 87.9% of rural households. Mid-band (3.4–3.8 GHz) reaches 74.8%. — [EC Digital Decade 2026 5G Observatory](https://digital-strategy.ec.europa.eu/en/library/digital-decade-2026-5g-observatory-report) (search summary)
- Germany's 2026 country report says Germany is below the EU average in mid-band coverage. — [Council doc ST-10476-2026 ADD 12](https://data.consilium.europa.eu/doc/document/ST-10476-2026-ADD-12/en/pdf) (search summary)
- The State of the Digital Decade 2026 report says "progress made, gaps remain" (17 Jun 2026). — [European Commission](https://commission.europa.eu/news-and-media/news/state-digital-decade-report-progress-made-gaps-remain-2026-06-17_en)

**Mobile data cost**
- (older, 2023 edition, the latest on the site) cable.co.uk worldwide pricing gives these average prices for 1 GB of mobile data:

  | Country / region | USD per GB | Rank (of 237) |
  |---|---|---|
  | Germany | 2.14 | 163 |
  | Western Europe average | 2.08 | — |
  | Italy | 0.09 | 2 |
  | France | 0.20 | 9 |
  | Poland | 0.37 | 27 |
  | Finland | 0.52 | 48 |
  | UK | 0.62 | 58 |
  | Netherlands | 1.61 | 138 |
  | USA | 6.00 | 219 |
  | India | 0.16 | 7 |
  | Israel | 0.02 | 1 |

  — [cable.co.uk / bestbroadbanddeals.co.uk](https://bestbroadbanddeals.co.uk/mobiles/worldwide-data-pricing/)
- A 2026 study based on cable.co.uk-style data puts the global average at USD 2.59 per GB, down from USD 3.12 in 2022. Germany's figure was not shown. — [CelleSIM 2026](https://cellesim.com/mobile-data-prices-worldwide-2026)

### Inferences
- **Honest slide framing:** "98% of Germany's area has 4G/5G on paper (BNetzA, June 2026). Yet a majority of users report frequent drops (Verivox), trains won't get gigabit until 2027+, Lufthansa's free Wi-Fi won't be fleet-wide until 2029, and German data costs about 24x Italy's per GB." The arithmetic: 2.14 / 0.09 is about 24, using 2023 data.
- **Personas:**
  - ICE commuter on Hamburg–Berlin.
  - A traveller abroad on a capped or expensive roaming plan.
  - Rural user in a white spot. The 106 white spots above 10 km² cover 2,461 km².
  - Anyone at a crowded event where venue Wi-Fi collapses. The hackathon itself is a live example.
- **Measure, don't cite:** the "bytes saved" argument is stronger measured live. Log bytes of the full Tavily JSON and pages versus the compact answer sent over the swarm or SMS, and show the ratio on screen.
- **Keep the main claim narrow:** "no-connection moments are short but frequent and happen when you need answers most: travel". Small time-share numbers (0.6–0.9% no-signal) would undercut a "Germany is a dead zone" claim.

### Gaps
- We found no 2026 independent measurement of connection drops on DB trains. The best available figures are operator claims and the older Opensignal April 2025 data.
- No 2025/2026 cable.co.uk Germany figure was found. The site still shows the 2023 edition.
- We found no figure for the share of European flights with Wi-Fi.
- Germany's 2026 rural 5G percentage was not retrieved.
- The exact metric behind the tagesschau "2.2% to 1.87%" figure is unclear (excerpt only).
- The Verivox survey is from 2022. No newer equivalent survey was found.

## Q3. Side challenges: which to target and how each integrates naturally

### Takeaway
Targets, by priority:
1. Gemini: the summarizer in the gateway's live core path, nearly free.
2. Tavily: the gateway's web search, free.
3. Vonage Verify: OTP to admit a new device to the swarm. It doubles as the trust boundary.
4. Aikido: connect the repo at hour 0 and fix findings Sunday morning, low effort.

Together with distil labs, the core path alone already meets the "4 partner technologies" rule. Voice (Gradium) and ClickHouse are stretch goals only, unlocked if the 07:00 Sunday integration test passes.

### Cited Findings
- Vonage Verify v2 takes a `workflow` array of channels (for example `silent_auth`, then SMS, then voice). Silent auth must be first. SMS and voice codes are checked against the `request_id` plus the code. — [Vonage silent auth guide](https://developer.vonage.com/en/verify/guides/silent-authentication/sync-silent-auth); [Vonage Verify v2 API reference](https://developer.vonage.com/de/api/verify.v2)
- Silent auth can fail on Wi-Fi-only sessions, because the check runs over cellular IP. A fallback channel is advised. — [Vonage article](https://www.vonage.com/resources/articles/how-silent-authentication-works/)
- Gradium is a Kyutai spin-out founded Sept 2025 and launched 2 Dec 2025. It offers WebSocket streaming TTS and STT with semantic voice activity detection, and voice cloning from about 10 s of audio. Launch languages: EN, FR, ES, PT, DE. Pricing is credit-based with a free tier. — [Gradium blog](https://gradium.ai/blog/gradium); [Slator](https://tech.slator.com/?p=110256)
- Gradium released Phonon in Oct 2026, an open-weight on-device TTS family:
  - 31M (English) under Apache 2.0, about 64.5 MB.
  - 40M under CC BY-NC, so not for commercial use.
  - Installed with `pip install ptts`; JS/WASM and Swift options exist.
  - More than 200k downloads in two weeks (Gradium's claim).

  — [MarkTechPost, 22 Oct 2026](https://www.marktechpost.com/2026/10/22/gradium-phonon-31m-on-device-tts/); [Gradium Phonon release](https://gradium.ai/blog/gradium-releases-phonon)
- distil labs itself published "How we use Gradium's Phonon to chat with you about your post-trained small model use case" (22 Oct 2026). It pairs a distil-trained small model with Phonon speech, so the two partners already work together. — [distil labs blog](https://www.distillabs.ai/blog/)
- Hackathon rules for the Gemini prize (given by the dashboard): Gemini must be in the live core path, the repo must be public with a clean commit history and clear model documentation, and no API keys may be exposed. Vonage 2FA must have a trigger, an OTP delivered via a Vonage API, a verification step, and an access granted/denied result. Aikido entry requires a screenshot of the final report; fewest remaining vulnerabilities wins. (Hackathon brief, as given.)

### Inferences
**Recommended integration map (one sentence each, all in the core story)**
- **distil labs (main track):** a fine-tuned router SLM on the laptop. Input: the user request plus a connectivity-state token. Output label: `LOCAL` / `WEB` / `ASK_PERMISSION`. The network layer, not the model, decides own-connection versus peer versus SMS versus queue, which keeps the model task a clean classifier. The model must ship in the demo with the eval table.
- **Tavily ("Best use of Tavily"):** the gateway node calls Tavily search with a small `max_results` and Tavily's answer field if available. Tavily is the only web access in the system. Show "Tavily result: X KB, swarm payload: Y bytes".
- **Gemini ("Best use of Gemini"):** on the gateway, Gemini compresses the Tavily results into a budgeted answer (for example 320 chars for SMS, about 1 KB for LAN/BLE) with source citations. That puts it in the live core path every time a web answer is produced. Document the model name and version, the prompt, and the byte budget in the README. Optional: use Gemini as the "big cloud model" baseline in the router eval.
- **Vonage (2FA challenge):**
  - Trigger: an unknown device asks to join the swarm.
  - OTP: sent with Verify v2 via SMS to the owner's phone.
  - Verification: the owner types the code in the notch widget, and the pet shows the permission card.
  - Result: device admitted or denied.
  - Use the SMS channel, not silent auth, because demo devices may be on Wi-Fi.
  - Optional second Vonage use (Messages API): the SMS fallback, where a phone with no data texts a Vonage number, a cloud webhook runs Tavily and Gemini, and the answer returns by SMS. Only build this if Verify is done by Saturday 22:00.
- **Aikido ("Most Secure Build"):**
  - Connect the GitHub repo on Saturday at kickoff and scan.
  - Keep dependencies minimal: native Swift notch and a Python/Node gateway with pinned dependencies.
  - Load `.env` secrets from the environment and add `.env.example`.
  - Fix findings 08:00–10:00 Sunday and screenshot the final report.
  - It is cheap and also helps the Gemini "zero exposed keys" rule.
- **Gradium (stretch):** the pet speaks short status lines and answers.
  - Natural offline story: Phonon 31M (Apache 2.0) on device when offline.
  - Gradium realtime STT/TTS API when online.
  - Caveat: the challenge says "integrate Gradium's realtime voice API", so Phonon alone may not qualify. Ask the Gradium mentor on Saturday evening.
  - Phonon would also give "the pet talks with zero internet", which fits the main track.
- **ClickHouse (stretch, last):** swarm telemetry (route decision, latency, bytes saved, queue wait). Telemetry is itself queued offline and flushed when online, which mirrors the product. It feeds one "bytes saved" chart. Cut it if not green by Sunday 08:00.
- **Partner count:** distil labs, Tavily, Gemini, and Vonage make 4 in the core path. Aikido makes 5. Gradium and ClickHouse are optional, which keeps the Stage-1 partner-tech bonus without bloat.

### Gaps
- Not verified: whether Phonon counts for the Gradium challenge (the rules mention the realtime API).
- Not verified: whether distil labs lets you pick Gemini as the teacher.
- Not verified: Tavily free-tier credit limits and response fields (`include_answer`, raw content) in the 2026 API.
- Not verified: Vonage trial-account limits (trial accounts typically only send to whitelisted numbers) and German virtual-number availability for inbound SMS.
- Not verified: ClickHouse Cloud free-trial terms.
- Not verified: whether all seven sponsors count as "partner technologies" for the 4-partner rule. Confirm on the dashboard.

## Q4. 5-person role split, hour-by-hour timeline to Sun 14:00, cut lines

### Takeaway
The critical path is distil training: published runs take about 6–12 hours end to end, so training must start by about 17:00 Saturday. Everything else should integrate against a stub router until the trained model lands overnight. Sunday's rhythm is fixed: integration test 07:00, code freeze 10:00, video 10:00–12:00, submit by 13:30.

### Cited Findings
- distil labs workflow, in five steps:
  1. Describe the task.
  2. Upload seed examples (as few as 10).
  3. A teacher model generates synthetic data.
  4. A 1B–8B student is fine-tuned, usually with LoRA.
  5. The student is benchmarked against the teacher.

  The whole run "typically takes several hours", and published runs take "roughly six and twelve hours end to end". — [distil labs: No-code fine-tuning](https://www.distillabs.ai/learn/no-code-model-fine-tuning/)
- A distil labs talk says developers get a fine-tuned small model "within just eight hours". — [WeAreDevelopers talk (older, Aug 2025)](https://www.wearedevelopers.com/videos/1654/distil-labs-small-model-training-made-simple)
- The distil labs blog index advertises "Train and deploy a small model in 30 minutes using the CLI or your coding agent". The details were not retrieved. — [distil labs blog](https://www.distillabs.ai/blog/) (excerpt only)
- 2026 distil labs results use Qwen3.5 students, for example 0.6B students reaching a 120B teacher, and 2B/4B students matching a production LLM on held-out sets. — [distil labs blog](https://www.distillabs.ai/blog/)
- Main-track entry requires training with distil labs, using the model in the demo, and showing results against the base model on held-out examples. Judging: Technical execution 40% (a working demo plus measured improvement over the base model on held-out examples). (Hackathon brief, as given.)

### Inferences
**Role split (each person owns a deliverable, not a technology)**

| # | Role | Owns | Saturday focus | Sunday focus |
|---|---|---|---|---|
| P1 | ML lead (router) | distil task spec, seed set, held-out test set, training runs, GGUF/Ollama or llama.cpp packaging, eval script and results table | Seeds and spec by 16:30. Launch run by 17:00. Hand-label 150–200 held-out prompts (never shown to distil). Run base-model baseline. | Pull the model. Run eval: base vs fine-tuned vs Gemini. Write the README "Model" section and chart. |
| P2 | Swarm and networking | Peer discovery (UDP broadcast/mDNS on LAN), request/answer protocol, connectivity detector, queue plus shared answer cache, byte counter | Discovery and relay by 20:00. Queue and cache by 01:00. | Hardening, reconnection, demo network setup |
| P3 | Notch UI and pet | SwiftUI notch window, pet state machine (idle, thinking, offline, borrowing, queued, delivered, permission), answer card, OTP/permission card | Notch shell and 4 pet states by 20:00. All states by 02:00. | Polish, animations, screen-recording quality |
| P4 | Gateway and partner APIs | Gateway service: Tavily, then Gemini compressor with byte budget. Vonage Verify join flow. Optional SMS webhook. Aikido. | Tavily and Gemini endpoint by 18:30. Verify by 22:00. SMS fallback only if ahead. | Aikido fixes, key hygiene, optional ClickHouse |
| P5 | Product, pitch and docs (also QA) | Demo script, physical demo network (travel router), README, API/tool docs, video, pitch deck, stats slide, submission form | Storyboard, README skeleton, docs per partner, sanity-test each merge | Rehearsals, record and edit video, submit |

**Hour-by-hour (CET)**

Saturday 28 Nov

| Time | Work |
|---|---|
| 15:00–15:30 | Kickoff. Freeze scope to the demo script in Q5. Create repo, `.env.example`, and secrets policy. Connect Aikido. Everyone gets API keys (Tavily, Gemini, Vonage, distil labs). |
| 15:30–17:00 | P1 writes the router task description, label definitions, and 30–60 diverse seed examples (EN+DE, include "needs fresh info" vs "timeless" edge cases), then launches training by 17:00 at the latest. P2/P3/P4 build skeletons. P4 has the Tavily-to-Gemini endpoint returning a JSON answer under 1 KB. P5 prepares the demo network: a travel router with no WAN as the "swarm LAN", plus one teammate laptop that also has a phone USB-tether as the gateway. |
| 17:00–20:00 | Vertical slice with a stub router (keyword rules or an un-tuned base model via Ollama). P1 builds the held-out test set and eval harness and runs the base-model baseline (needed for the "vs base" claim). |
| 20:00–20:45 | **Integration test #1 (mid-point):** laptop A on the swarm LAN without internet. Ask a fresh question; the stub router says WEB; A finds gateway B; B runs Tavily and Gemini; the answer appears in A's notch with a byte count. A timeless question is answered locally. Fix the top 3 blockers. |
| 20:45–21:15 | Dinner. Check distil run status. |
| 21:15–01:00 | P2: queue (persist requests when no peer has internet, deliver when one appears) and shared answer cache. P3: all pet states and the permission/OTP card. P4: Vonage Verify join flow (trigger, OTP, verify, granted/denied). P5: README sections and the per-partner "how we use it" docs. |
| ~23:00–05:00 | Training likely completes (6–12 h window). P1 downloads, quantizes or loads into Ollama/llama.cpp, and runs eval. **If the fine-tuned model does not beat base by a clear margin, launch run #2 by 01:00 at the latest**, with more and harder seeds and rebalanced labels. |
| 01:00–07:00 | Staggered sleep: P3 and P5 sleep 01:00–05:00; P1, P2 and P4 sleep 03:00–07:00. Each pair leaves a written handoff note. |

Sunday 29 Nov

| Time | Work |
|---|---|
| 07:00–08:00 | **Integration test #2 with the real fine-tuned router.** Run the full demo script end to end 3 times and log failures. |
| 08:00–10:00 | Fix only demo-path bugs. P4: Aikido fixes and a secret scan (GitHub secret scanning or gitleaks). Stretch only if all green: Gradium voice, ClickHouse telemetry. |
| 10:00 | **Code freeze.** Only demo-breaking fixes after this, tagged in git. |
| 10:00–11:30 | Record the 2-minute video: screen capture plus a phone camera on the notch and devices. Do several takes. Also record a full-length backup of the live demo for Stage 2. |
| 11:30–12:30 | Edit the video to exactly 2:00 or less. Finalize the README: setup steps, architecture diagram, eval table, partner and tool docs, model card (base model, data, metrics), and the Aikido screenshot. |
| 12:30–13:30 | Make the repo public. Check commit history is clean and no keys are present. Fill the submission form and upload the video. |
| 13:30 | **Submit.** 14:00 is the hard deadline; keep 30 minutes of buffer. |

**Cut lines (decide at fixed checkpoints, not ad hoc)**
- **At 20:00 Saturday, if integration test #1 fails:** drop the SMS fallback, Gradium, ClickHouse, and Windows/Linux. Keep Vonage Verify only.
- **At 01:00, if distil run #1 failed or looks weak:** start run #2 immediately and keep the stub router path working so the demo survives. Never cut the eval-vs-base table: it is the entry requirement and the core of the 40% technical score.
- **At 07:00 Sunday, if the queue or shared cache is flaky:** demo the queue on one device only, as "queued, then delivered when the peer reconnects", and drop multi-device cache sharing.
- **Platforms:** macOS only in the demo. Describe Windows/Linux equivalents as roadmap unless someone finishes them before freeze. Never claim what isn't built.
- **Never cut:**
  - The offline local answer.
  - A peer-borrowed web answer with a byte counter.
  - The fine-tuned router used live.
  - The held-out eval vs base and vs Gemini.
  - The Vonage OTP join.
  - The README.

### Gaps
- Actual distil labs queue and training times at the event are unknown. Ask distil staff at kickoff, since run time decides the whole schedule.
- Whether distil exports GGUF or Ollama-ready weights directly was not verified. The no-code page only says "download your model or deploy with our CLI".
- The base-model choice for the router (for example a Qwen3.5 0.6B–2B student) depends on what the platform offers.

## Q5. 2-minute video script and 5-minute finalist pitch

### Takeaway
Build both around one unbroken live sequence:
1. Go offline: the pet reacts.
2. A local answer arrives instantly.
3. A fresh question is borrowed through a teammate's device, with a live byte counter.
4. Everything goes off: the request is queued, then delivered on reconnect.
5. A new device joins via Vonage OTP.

Close on the eval table (fine-tuned router vs base vs Gemini).

### Cited Findings
- The main-track brief asks teams to show that the small model "holds up against a big cloud model" and to show measured improvement over the base model on held-out examples. (Hackathon brief, as given.)
- Past winners were praised for a "robust offline fallback loop" and for concrete numbers, for example Gem-Care: WER 19.0% vs 32.7% for the base model. — [Google Blog: Gemma 4 Good winners, 24 Aug 2026](https://blog.google/innovation-and-ai/technology/developers-tools/winning-entries-gemma-4-good-challenge/)

### Inferences
**2-minute video script (target 1:55)**

| Time | Visual | Voice-over / on-screen text |
|---|---|---|
| 0:00–0:10 | ICE window, a phone showing "No connection", then a cut to the notch pet looking sad | "98% of Germany has coverage on paper. On the train, it's 'no connection' again." Lower-third: BNetzA June 2026; Verivox: 53% report frequent drops. |
| 0:10–0:25 | Title card: "An AI that never says 'no connection'." Architecture in 3 icons: router, swarm, gateway. | "Meet [Name]: an offline-first agent that lives in your notch." |
| 0:25–0:45 | Wi-Fi visibly off on laptop A. The pet changes to its offline state. Ask: "How do I convert 3 cups to ml?" | "A tiny model we fine-tuned with distil labs decides: answer locally." The answer appears and the badge reads LOCAL. |
| 0:45–1:10 | Ask: "Is my ICE to Hamburg delayed?" or "Who won last night's match?" The pet shows "borrowing from Alex's phone". A byte counter shows the compact answer received. | "Fresh info needed. No internet here, but a teammate's device has signal. It runs Tavily search, Gemini compresses it, and only the answer travels: 900 bytes instead of megabytes." |
| 1:10–1:25 | The gateway goes offline too. Ask a question; the pet shows "queued". Reconnect the gateway; the answer pops in and the pet celebrates. | "Nothing connected? It queues, and every device in your swarm shares the answer when signal returns." |
| 1:25–1:40 | A new phone tries to join. The pet shows a permission card, a Vonage OTP arrives by SMS, the code is entered, and the screen shows "access granted". | "Only devices you approve join. A Vonage OTP verifies every new device." |
| 1:40–1:55 | Eval table: base vs fine-tuned vs Gemini on held-out examples (accuracy/F1, latency, works offline). Partner logos. | "Our router beats its base model by X points on held-out data and matches Gemini, fully offline. Built with distil labs, Tavily, Gemini, Vonage, Aikido." |
| 1:55–2:00 | The pet waves. Repo URL. | — |

**5-minute finalist pitch outline**
1. **0:00–0:30 Hook:** "Raise your hand if the venue Wi-Fi failed you this weekend." Then the problem in one line, with the official stats (98% area, yet a majority report drops, trains until 2027, flights until 2029, data at 24x Italy's price per GB).
2. **0:30–2:30 Live demo (the core):** the unbroken sequence above, with the byte counter on screen. A backup recording sits on a hotkey.
3. **2:30–3:15 How it works:**
   - The router SLM classifies each request on device (labels: LOCAL / WEB / ASK_PERMISSION).
   - The network layer picks: own connection, then a peer over LAN/BLE, then SMS, then the queue.
   - The gateway runs Tavily, then Gemini compresses to the byte budget.
   - Shared cache.
4. **3:15–4:00 Proof:** the held-out eval table, comparing the fine-tuned router with its base model and with Gemini (accuracy/F1, latency on laptop, offline yes/no).
   - Also show "bytes saved" and "avoided web calls".
   - One sentence on how the seed and test data were built and kept separate.
5. **4:00–4:30 Why us / why now / competition:**
   - Apple, Google, and Microsoft fall back to the cloud.
   - Local apps can't search offline.
   - Mesh bots need radios.
   - We are the zero-hardware, automatic version, with a pet people want to look at.
6. **4:30–5:00 Ask and roadmap:** BLE transport, iOS/Android companions, Windows/Linux, and sponsor-specific roadmaps (Gradium voice offline via Phonon, ClickHouse fleet analytics). Close with the pet line: "It never says 'no connection'."

**Pitch hygiene**
- One presenter and one "driver" at the keyboard.
- Rehearse 3 times with a timer.
- Pre-cache the local model in memory before going on stage.
- Pre-warm the gateway.

### Gaps
- None researched. Scripts are synthesized from the brief and the judging criteria. Real numbers (X points, bytes) must come from the team's eval and logs.

## Q6. Lessons from winning offline-AI / local-LLM / on-device hackathon projects (2024–2026)

### Takeaway
Winners pair a specific human need with a demonstrably offline system and concrete numbers: fine-tuned vs base metrics, tokens per second, memory tricks. Judges explicitly praised offline fallback loops, privacy design, and hardware-level demos. Hybrid local-plus-cloud now has its own judging track at some events, which matches this project.

### Cited Findings
- **Gemma 3n Impact Challenge (Kaggle, results Dec 2025):** more than 600 projects.
  - First place: Gemma Vision, an offline companion for people with cognitive disabilities. It was first built on the Gemini API and then made offline with Gemma 3n.
  - Lentera won with an offline Wi-Fi hotspot microserver running Gemma 3n via Ollama.

  — [Google Blog](https://blog.google/technology/developers/developers-changing-lives-with-gemma-3n/)
- **Gemma 4 Good Challenge (24 Aug 2026):**
  - Trido (2nd) was praised for "deep user empathy and robust offline fallback loop".
  - PenguinAgent (3rd) is an offline-first dashboard for ecologists in remote areas.
  - DEMENTOR (4th) was praised for hardware integration, edge orchestration, and privacy.
  - Gem-Care reported WER 19.0% vs 32.7% for the base model.
  - PreVillage reported 7.5 tok/s with llama.cpp on a Raspberry Pi 5.
  - KawanIsyarat was praised for memory optimizations (loading and unloading Whisper, disabling thinking mode for latency).
  - Gilbeot, an on-device navigator that runs without cellular service, was called "highly novel".

  — [Google Blog](https://blog.google/innovation-and-ai/technology/developers-tools/winning-entries-gemma-4-good-challenge/)
- **Cactus / Nothing / Hugging Face 24-hour mobile agent hackathon (London, Boston, SF; reported 4 Dec 2025):** projects were judged on privacy, speed, and offline capability.
  - Tracks included "Hybrid Hero" (combinations of local and cloud inference).
  - The winner, InnerSense, classified emotional tone locally and kept all data on device.

  — [SecurityBrief UK](https://securitybrief.co.uk/story/global-hackathon-champions-private-on-device-personal-ai-apps)
- **Liquid AI Hack02:** 1st place went to a 100% local Android UI-control dataset. — [Liquid AI](https://www.liquid.ai/blog/hack02-lfms-with-eyes-what-happened-who-won-whats-next) (search summary)
- **distil labs' own published proof style:** students matching a 120B teacher on held-out sets, and explicit before/after numbers (for example Qwen3.5-4B going from 84/45 to 98/95 when trained to reason first). — [distil labs blog](https://www.distillabs.ai/blog/)

### Inferences
- **Show fine-tuned vs base vs cloud numbers in one table.** This is the single most rewarded pattern, and it is literally the main-track criterion.
  - Mirror distil's own style: held-out set size, metric, base, fine-tuned, teacher/cloud.
- **Name a person and a moment.** For example, "Lena on the ICE Hamburg–Berlin". Judges reward user empathy.
- **Make the offline fallback loop visible.** The pet state machine *is* the fallback loop, so show every transition on screen.
- **Report systems numbers:**
  - Router latency on the laptop (ms).
  - Model size (MB).
  - Bytes over the swarm versus a full fetch.
  - Queue delivery time.
- **Make it physical.** Real devices, a visible Wi-Fi toggle, and a phone receiving an SMS OTP beat slides. This parallels the hardware-integration praise.
- **Pitch the hybrid design as intended.** "Local when possible, borrowed when needed, cloud only at the gateway" matches the "Hybrid Hero" framing.

### Gaps
- We found no published winners from earlier distil labs-sponsored hackathons.
- We found no judge write-ups specific to Big Berlin Hack.
- Devpost-wide 2024 local-LLM winners were not surveyed.

## Q7. Top 10 risks (technical, demo, judging) with mitigations

### Takeaway
The biggest risks are:
- Distil training time or quality landing too late to evaluate.
- Live-demo networking failing on stage, where venue Wi-Fi and radio interference are worst.
- Judges reading the peer relay as "just tethering".

Each has a pre-planned mitigation and a checkpoint.

### Cited Findings
- Distil runs take about 6–12 hours end to end. — [distil labs](https://www.distillabs.ai/learn/no-code-model-fine-tuning/)
- Vonage silent auth fails on Wi-Fi-only sessions; a fallback channel is needed. — [Vonage](https://www.vonage.com/resources/articles/how-silent-authentication-works/)
- Gateway-style mesh AI stops answering when the single internet node drops. — [adrelien](https://adrelien.com/how-to-add-chatgpt-to-your-meshtastic-network/)
- Low-bandwidth mesh links force short payloads (about 230 bytes on Meshtastic). — [Habr](https://habr.com/en/articles/990588)
- Phonon 40M is CC BY-NC; only the 31M English model is Apache 2.0. — [MarkTechPost](https://www.marktechpost.com/2026/10/22/gradium-phonon-31m-on-device-tts/)

### Inferences

| # | Risk | Type | Mitigation |
|---|---|---|---|
| 1 | Distil training finishes late or the model underperforms base | Technical / judging | Launch by 17:00. Keep a hand-labelled held-out set ready. Decide at 01:00 whether to start run #2. Use a narrow classification task (3 labels), the distil sweet spot. A stub router keeps the demo alive. |
| 2 | Eval not credible: leakage, a tiny test set, or no base comparison | Judging (40%) | The held-out set is written by a different person (P5) than the seeds (P1), with no overlap. Use 150–200 examples with balanced labels. Report base vs fine-tuned vs Gemini with the same prompt format. Commit the eval script and raw outputs. |
| 3 | Live network demo fails: venue Wi-Fi interference, peer discovery blocked, client isolation | Demo | Bring your own travel router as the swarm LAN (no client isolation, no WAN). The gateway uses a USB-tethered phone for internet. Don't rely on venue Wi-Fi. Keep a pre-recorded backup on a hotkey. Rehearse in the actual pitch room if possible. |
| 4 | "Turn off Wi-Fi" literally kills peer-to-peer links | Demo / technical | In the demo, "offline" means no internet route: laptop A joins the no-WAN swarm LAN, or its upstream is disconnected. Show `ping 8.8.8.8` failing. Don't toggle the Wi-Fi radio unless BLE transport is built. |
| 5 | Judges see the relay as just tethering or a hotspot | Judging (creativity) | Show the byte counter (Tavily payload vs compact answer), zero setup, the queue and shared cache, the SMS path, and router intelligence (local answers never touch the network). Say it explicitly in the pitch. |
| 6 | API keys leak in a public repo; this also disqualifies for Gemini and Aikido | Security / judging | Use `.env` plus `.env.example` and add `.env` to `.gitignore` from minute 0. Run a secret scan before going public. Rotate any key that was ever committed. Keep keys on the gateway only, never in the client. |
| 7 | Vonage friction: trial limits, number provisioning, SMS delivery delay in Germany | Technical | Set up the account and whitelist all team numbers on Saturday at 15:30. Test the OTP by 19:00. Use the SMS channel. Show the delivery in the video with a real phone. Treat the SMS fallback as optional. |
| 8 | Scope creep: cross-platform, BLE, voice, ClickHouse | Execution | Use fixed cut-line checkpoints (20:00, 01:00, 07:00). Stretch goals unlock only after integration test #2 passes. macOS only. |
| 9 | The local answer model is slow or memory-heavy on a MacBook alongside the router and the UI | Technical / demo | Use a small quantized local LLM. Keep the router tiny. Pre-load models before the demo. Measure latency and show it. |
| 10 | Submission failure: video over 2:00, README incomplete, repo private, last-minute upload | Execution | Code freeze 10:00. Video locked by 12:30. Submit by 13:30. P5 owns a checklist: video, public repo, README with setup steps, API/tool docs, model card, eval, Aikido screenshot, no keys. |

**Additional watch items**
- Do not overclaim novelty: Meshtastic AI gateways and Lentera exist.
- Respect the CodeIsland/claude-island license if any code is reused. Log reuse to stay within "built new at the hackathon".
- If Gradium is used, use Phonon 31M (Apache 2.0) or the cloud API, not Phonon 40M (non-commercial) for anything described as a product.

### Gaps
- The venue network conditions and the pitch-room setup (projector, whether phones are allowed on stage) are unknown. Ask the organizers.
- The Big Berlin Hack video format and length rules beyond "2-minute video demo" are not known.
