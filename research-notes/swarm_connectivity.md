# Swarm Connectivity: Borrowing Internet From Nearby Devices (discovery, transport, gateway selection, security, SMS fallback, Tavily+Gemini pipeline, queue/cache, A2A, compute pooling, precedents)

Research date: Sat 28 Nov 2026. Sources were fetched or searched in this session unless marked "prior knowledge, not re-verified". Several official docs could not be fetched: the Firecrawl daily credits ran out mid-session, and some Vonage pages returned 403 or 404. Those items are listed under Gaps.

---

## Q1. Local discovery and messaging without internet, from one cross-platform codebase. What works with zero configuration, what breaks on venue or corporate Wi-Fi, and what is the most robust demo setup?

### Takeaway
mDNS/DNS-SD over a shared LAN is the only zero-configuration discovery method that works on Mac, Windows and Linux from one Python or Node codebase. Venue, guest and corporate Wi-Fi often block it: client isolation drops peer-to-peer traffic, and controllers filter multicast. For the demo, use the team's own travel router with client isolation off. Add a manual fallback: a QR code or a typed IP:port. Treat BLE and Wi-Fi Direct as out of scope for 20 hours.

### Cited Findings
- On guest Wi-Fi with client isolation, AirPlay and Chromecast fail when guest-to-guest multicast is blocked. They need a relay or a per-user private segment. — [Purple: Client Isolation WiFi](https://access.purple.ai/en-us/blog/client-isolation-wifi)
- Cisco's Catalyst 9800 controller guidance documents blocking mDNS when Bonjour chatter or multicast loops overload the controller. So enterprise networks may deliberately disable mDNS. — [Cisco: mDNS Bonjour known issues on Catalyst 9800 WLC](https://www.cisco.com/c/en/us/support/docs/wireless/catalyst-9800-series-wireless-controllers/226301-configure-best-recommended-design-as.html)
- Research on a higher-education network found that mDNS can heavily consume Wi-Fi airtime. This is a reason operators throttle or filter it. — [Packet Pushers HW016: How mDNS can kill Wi-Fi performance](https://packetpushers.net/podcasts/heavy-wireless/hw016-how-mdns-can-kill-wi-fi-performance-and-what-to-do-about-it/)
- A developer reports that iOS Bonjour finds a service on public Wi-Fi but fails to resolve it. Discovery can partly succeed while the connection still fails. — [Stack Overflow: Bonjour didFindService but failed to resolve on public Wi-Fi](https://stackoverflow.com/questions/58844348/ios-bonjour-didfindservice-but-failed-to-resolve-in-public-wi-fi-network)
- HPE Aruba Threat Labs warns that mDNS leaks hostnames and device details (privacy). It recommends hostname hygiene, disabling mDNS at the host level, and OWE (Opportunistic Wireless Encryption) on guest Wi-Fi. — [Aruba: The Cost of Convenience: mDNS and Your Privacy (Jul 2025)](https://community.arubanetworks.com/blogs/threat-labs/2025/07/22/the-cost-of-convenience-multicast-dns-and-your-pri)
- exo, a local multi-device inference project, uses automatic peer discovery with no manual configuration. This is a precedent that zero-config LAN discovery works for multi-device AI clusters. — [exo-explore/exo README](https://github.com/exo-explore/exo)
- Bitchat uses a Bluetooth LE mesh. Reports say a future version will add Wi-Fi Direct for more speed and range. Both are phone-centric transports. — [New Atlas on Bitchat](https://newatlas.com/consumer-tech/jack-dorsey-bitchat-messaging-app-offline-access-bluetooth); [heise: Bitchat](https://heise.de/-10477864)

### Inferences
(Engineering judgement and prior knowledge, not re-verified this session.)
- **Option ranking for 20 hours on laptops:**
  1. **mDNS/DNS-SD.** Python: `python-zeroconf`, pure Python, works on macOS, Windows and Linux. Node: `bonjour-service` or `multicast-dns`. Advertise `_swarm._tcp.local.` with a TXT record that carries capability bits (see Q2).
  2. **UDP broadcast beacon fallback** to the subnet broadcast address on a fixed port every 2 s. It takes about 20 lines of code. Client isolation blocks it too, so it adds robustness only where multicast alone is filtered.
  3. **Manual or QR fallback.** The pairing QR also encodes `ip:port` of the inviting peer, so discovery still works when multicast is blocked but unicast between clients is allowed.
  4. **Not recommended now:**
     - libp2p: py-libp2p is less mature; js-libp2p and rust-libp2p have mDNS and Noise built in, but the learning curve costs hours.
     - WebRTC on a LAN: it still needs a signaling channel, so it adds nothing over plain TCP on the same LAN.
     - Wi-Fi Direct: macOS does not expose it (Apple uses its proprietary AWDL), and Windows and Linux APIs differ.
     - BLE: Python `bleak` is mainly a central or client role; advertising as a peripheral is not uniformly supported across OSes. Phone-to-laptop BLE would need native code.
- **Transport:** plain TCP, or one WebSocket per peer pair, carrying length-prefixed encrypted frames. UDP saves nothing at 200–600 B payloads and would need custom retries.
- **Recommended demo network:**
  - The team brings its own travel router or a spare phone hotspot as the swarm LAN, with client isolation off. No uplink, or a deliberately unplugged one.
  - Laptop A (the requester) is only on that LAN.
  - Laptop B (the gateway) is on the LAN plus a second interface with real internet: USB tether to a phone, Ethernet, or a second Wi-Fi adapter.
  - Pulling B's tether demonstrates queueing. Plugging it back demonstrates automatic flushing.
  - Do not depend on the venue Wi-Fi: it is likely isolated and shared by hundreds of hackers.
- **Real-world story to tell judges honestly:** devices share a local link (home LAN whose WAN is down, train or plane LAN without backhaul, a phone hotspot on one bar of signal, a team's ad-hoc router), and at least one device has some uplink. The swarm makes that thin uplink go about 3,000x further (see Q3), queues requests when no uplink exists, and shares answers. It does not create connectivity from nothing.

### Gaps
- Not verified this session: whether iOS Personal Hotspot and Android hotspot forward client-to-client and multicast traffic. Behaviour is believed to vary by OS version. Test on the team's own phones before the demo.
- python-zeroconf and bonjour-service versions as of Nov 2026: not checked.
- No source found on how often Berlin venue Wi-Fi uses client isolation. Assume it does.

---

## Q2. Gateway selection: detecting working internet (captive-portal-aware), advertising capability, picking a gateway, retry and failover

### Takeaway
A peer has internet only if an HTTP probe returns the exact expected answer (Google `generate_204` returns HTTP 204; Apple `hotspot-detect.html` returns "Success") and the real upstream (the answer server, Tavily or Gemini) is reachable. "Interface up" is not enough. Advertise the result as capability bits in the mDNS TXT record. Requesters rank gateways and fail over on timeout.

### Cited Findings
- Chrome and Android probe `gstatic.com/generate_204` (also `clients2.google.com/generate_204` and `connectivitycheck.android.com`) and expect HTTP 204. Edge uses `edge-http.microsoft.com/captiveportal/generate_204`. — [SANS ISC: Captive Portal Detection](https://isc.sans.edu/diary/33172); [textslashplain: Captive Portals](https://textslashplain.com/2022/06/24/captive-portals/)
- Apple probes `captive.apple.com/hotspot-detect.html` and expects HTTP 200 with a body of "Success" in basic HTML. Otherwise the Captive Network Assistant opens. — [Purple: captive portal detection (CNA, Android, NCSI)](https://www.purple.ai/guides/captive-portal-detection-cna-android-ncsi); [Apple Developer Forums](https://developer.apple.com/forums/thread/747798)
- Firefox probes `firefox-portal-detection.com/generate_204`. It treats a 200 or 204 with the exact canonical body as "no portal". — [Mozilla Firefox source docs: Captive Portal Detection](https://firefox-source-docs.mozilla.org/networking/captive_portals.html)
- If the probe host is blocked entirely, Android shows "Connected, no internet" instead of detecting a portal. A walled garden that passes `captive.apple.com` through can hide a portal from Apple's probe. — [Fortinet: Captive Portal Auto Detection](https://community.fortinet.com/t5/FortiGate/Technical-Tip-Understanding-Captive-Portal-Auto-Detection/ta-p/400071); [Purple guide](https://www.purple.ai/guides/captive-portal-detection-cna-android-ncsi)
- RFC 8910 (Captive Portal API) signals a portal positively through DHCP option 114, and Apple has been adopting it. — [Wikipedia: Captive portal](https://wikipedia.com/wiki/Captive_portal); [WBA captive behavior](https://captivebehavior.wballiance.com/)
- Precedent for capability advertising: an A2A Agent Card declares capabilities (`capabilities.streaming`, `capabilities.pushNotifications`, `extensions`) and skills. — [agent2agent.info: Agent Card](https://agent2agent.info/docs/concepts/agentcard/); [A2A spec](https://a2a-protocol.org/latest/specification/)

### Inferences
- **Probe algorithm (each peer, every 20 s and on any network-change event):**
  1. `GET http://connectivitycheck.gstatic.com/generate_204` with a 3 s timeout. Accept only status 204 with an empty body.
  2. Then `GET https://<answer-server>/health` or a cheap Tavily `/usage` call. Tavily's `/usage` endpoint is limited to 10 requests per 10 minutes, so prefer the team's own health endpoint.
  3. Result is one of: `online`, `portal` (a redirect or 200 with an HTML body), or `offline`.
  4. Use plain HTTP for step 1, because a portal cannot intercept HTTPS cleanly.
- **Capability bits** in the TXT record and in the signed peer hello. Keep each TXT string under 255 B; the whole record should stay small:
  - `v=1`, `id=<pubkey-fp8>`
  - `net=online|portal|offline`, `metered=0|1` (phone tether or cellular = 1), `bat=0-100` (`ac` if plugged in)
  - `gpu=0|1`, `q=<queue depth>`, `sms=0|1` (peer can send SMS, i.e. a phone)
  - `cache=<count>`, `rtt=<ms to upstream>`
- **Selection rule:**
  1. Filter to `net=online`.
  2. Sort by: not metered, then on AC or battery > 30%, then lowest upstream RTT, then lowest queue depth.
  3. Send to the first gateway. On no ACK within 2 s or no answer within 12 s, try the next.
  4. Put a failed gateway in exponential backoff (5 s, 15 s, 60 s).
  5. If no gateway answers, use the SMS path (if `sms=1`) or the outbox queue (Q6).
  6. Always reuse the request ID so a gateway that answers late does not cause a double charge (idempotency).
- Keep the "online" decision on the gateway itself, re-checked just before forwarding. A TXT record can be up to about 20 s stale.

### Gaps
- Not checked: whether Windows NCSI (`www.msftconnecttest.com/connecttest.txt`) changed in 2026.
- Not checked: how Linux NetworkManager connectivity checking behaves per distribution.

---

## Q3. Compact request/response format, compression, and byte budget versus normal web browsing

### Takeaway
A 200 B query plus a 600 B answer is about 0.8 KB on the wire. A median mobile home page in 2025 weighed 2,559 KB, so the swarm moves roughly 3,000x fewer bytes per answer than opening one page, before counting the search results page or extra pages. At this size the encoding choice (JSON, CBOR, MessagePack) barely matters. Use short-key JSON and keep the budget for text.

### Cited Findings
- HTTP Archive Web Almanac 2025:
  - Median home page: 2.86 MB desktop, 2.56 MB mobile (2,559 KB).
  - Year over year, the median home page grew 7.8% to 2.7 MB; mobile grew 8.4% from 2.4 MB.
  - Median mobile inner page: 1.8 MB.
  - July 2015 median mobile home page: 845 KB; July 2025: 2,362 KB.
  - Breakdown of the median mobile home page: images 911 KB, JavaScript 632 KB, fonts 122 KB, CSS 77 KB, HTML 22 KB.
  — [Web Almanac 2025: Page Weight](https://almanac.httparchive.org/en/2025/page-weight)
- Web Almanac 2024 mobile page-weight percentiles: 10th 471 KB, 25th 995 KB, median 1,938 KB, 75th 3,766 KB, 90th 7,680 KB. The median mobile page made 66 requests. — [Web Almanac 2024: Page Weight](https://almanac.httparchive.org/en/2024/page-weight)
- The median mobile home page has 378 rendered words (2025). The useful text is a tiny fraction of the bytes. — [Web Almanac 2025: SEO](https://almanac.httparchive.org/en/2025/seo)

### Inferences
- **Byte budget table** for one question answered with 1 search and about 2 page opens. Arithmetic from the figures above:

  | Path | Bytes on the constrained link |
  |---|---|
  | Swarm request plus answer (JSON, encrypted) | about 0.2 KB + 0.6 KB + about 0.1 KB crypto and framing = about 0.9 KB |
  | Opening 1 median mobile home page (2025) | 2,559 KB, about 2,800x the swarm path |
  | Search results page + 2 inner pages (1.8 MB each) | more than 4 MB, about 4,000x+ |
  | SMS fallback (Q5) | 3–4 GSM-7 segments of 140 B each = about 0.5 KB |

  At 2G/EDGE-class speeds of tens of kbit/s, 0.9 KB takes well under 1 s plus latency, while 2.5 MB takes minutes. This is the core argument.
- **Message schema** (short keys):
  - Request: `{"v":1,"id":"<uuid7>","t":"q","q":"<text ≤180B>","lang":"en","fresh":"day|week|any","ts":<unix>,"ttl":3600}`
  - Answer: `{"v":1,"id":"<same>","t":"a","a":"<≤480B text>","src":["domain/path",...≤3],"at":<fetched ts>,"gw":"<fp>","sig":"<64B Ed25519, base64>"}`
  - Use the same schema over LAN and inside the SMS bridge.
- **Encoding:** for text-dominated messages under 1 KB, CBOR or MessagePack only shave key and quote overhead, about 10–20%. zstd on about 600 B of English text gives modest gains; a trained dictionary is needed for big wins. Encryption adds a fixed cost: about 16 B AEAD tag per Noise transport message, about 40 B for libsodium `crypto_box` (24 B nonce + 16 B MAC), plus 64 B for an Ed25519 answer signature.
- **Recommendation:** JSON with short keys and no compression. Log `bytes_on_wire` per message to ClickHouse and show it live next to "2.5 MB if you'd opened the page". This is the most convincing number in the pitch.

### Gaps
- No benchmark sourced for CBOR, MessagePack or zstd on 600 B payloads. The figures above are estimates. The team can measure in 5 minutes with `cbor2`, `msgpack` and `zstandard`.

---

## Q4. Security: pairing, end-to-end encryption, answer integrity, rate limiting, gateway-owner privacy, open-port dangers on public Wi-Fi

### Takeaway
Pair by QR code: it carries a swarm public key or pre-shared secret plus `ip:port`. Then speak Noise XX, or libsodium boxes with a pre-shared key, before parsing anything. Sign every answer with the producing gateway's (or answer server's) Ed25519 key, so cached answers relayed by other peers cannot be altered. Never run an open proxy or an unauthenticated listener on venue Wi-Fi.

### Cited Findings
- In the Noise XX handshake, both parties transmit their static public keys to each other, giving mutual authentication without prior key knowledge. Pair it with pinning (QR) to stop man-in-the-middle attacks. — [Noise spec copy (trevp/noise)](https://github.com/trevp/noise/blob/psk2/noise.md); [Duo Labs: Noise Protocol Framework intro](https://duo.com/labs/tech-notes/noise-protocol-framework-intro); [libp2p Noise spec (mirror)](https://github.com/xiguamee/specs/blob/master/noise/README.md)
- Noise implementations:
  - Python: `noiseprotocol` (compatible with spec revisions 32 and 33), `dissononce` (supports XX; depends on `cryptography`), `noiseframework` (newer, PyPI).
  - JavaScript: `noise-protocol` (libsodium-based, marked beta).
  - Rust: `libp2p-noise`.
  — [noiseprotocol (PyPI)](https://pypi.python.org/project/noiseprotocol/0.1.1/); [dissononce](https://github.com/tgalal/dissononce); [noiseframework (PyPI)](https://pypi.org/project/noiseframework); [mafintosh/noise-protocol](https://github.com/mafintosh/noise-protocol); [libp2p-noise docs](https://docs.rs/libp2p-noise/0.46.0/src/libp2p_noise/lib.rs.html)
- mDNS broadcasts hostnames and device identity to everyone on the LAN (privacy leak). Use neutral service instance names. — [Aruba Threat Labs](https://community.arubanetworks.com/blogs/threat-labs/2025/07/22/the-cost-of-convenience-multicast-dns-and-your-pri)
- **Cautionary example of an unauthenticated LAN service:** the llama.cpp RPC README says the backend is a fragile, insecure proof of concept: "Never run the RPC server on an open network or in a sensitive environment!" A 2025 llama.cpp discussion says it lacks authentication, has memory-address-disclosure vulnerabilities, and has no fuzzer. — [llama.cpp tools/rpc README](https://raw.githubusercontent.com/ggml-org/llama.cpp/refs/heads/master/tools/rpc/README.md); [llama.cpp discussion #14932](https://github.com/ggml-org/llama.cpp/discussions/14932)
- Bitchat, a high-profile offline mesh app, had not yet had an external security review at launch. "Offline P2P" claims draw security scrutiny. — [TechRepublic on Bitchat](https://www.techrepublic.com/article/news-jack-dorsey-bitchat/); [The Register](https://www.theregister.com/2025/07/08/jack_dorsey_debuts_bitchat/)
- Vonage Messages API webhooks carry a JWT in the Authorization header, signed with the account's signature secret. Signing is enabled by default for the Messages API. For the legacy SMS API it is off by default. — [Vonage: Signed webhooks](https://developer.vonage.com/en/messages/concepts/signed-webhooks); [Vonage blog: Validating inbound messages](https://developer.vonage.com/en/blog/validating-inbound-messages-from-the-vonage-messages-api-dr); [vonage-ruby-sdk PR #291](https://github.com/Vonage/vonage-ruby-sdk/pull/291)

### Inferences
- **Pairing, minimum version for the demo:**
  - The first device generates a 32-byte swarm key `K`. It shows a QR code: `swarm://<K base64url>@<ip>:<port>#<name>`.
  - Joining devices scan the QR or paste the string.
  - All frames use libsodium `crypto_secretbox` (PyNaCl `SecretBox`) under `K`, with a random 24 B nonce. Each device also has an Ed25519 identity key for signing answers.
  - About 30 lines of code, and robust.
- **Better version (if time allows):** Noise XX with static keys pinned through the QR code, which gives per-pair forward secrecy.
- **Optional extra gate:** Vonage Verify OTP before a device may join. It is a good partner-tech story, but it needs internet at pairing time and adds a failure point. Use it only for "join a swarm remotely". Do not put it on the critical demo path.
- **Answer-injection defence:**
  - Every answer is signed over `id ‖ sha256(normalized query) ‖ answer ‖ src ‖ fetched_at`.
  - Requesters accept only signatures from paired keys.
  - Cached answers keep the original signature, so a relaying peer cannot tamper.
  - A paired but malicious gateway can still lie. Mitigate by showing provenance (gateway name, source URLs) and optionally asking 2 gateways and showing agreement.
  - Ignore and log frames that fail decryption. Never parse unauthenticated JSON.
- **Rate limiting:**
  - Gateway: per-peer token bucket, e.g. 10 queries/min, 200/day.
  - Global daily cap on Tavily credits, and a byte cap when `metered=1`.
  - Gateway owner toggles: "share my connection" (on/off), "only when on AC", "only on unmetered".
- **Gateway-owner privacy (recommended design): the gateway is a blind relay, not the searcher.**
  - The requester encrypts the query to the team's always-online answer server's public key (sealed box).
  - The gateway forwards opaque ciphertext over HTTPS to that one fixed endpoint.
  - The answer server runs Tavily and Gemini, holding the only API keys, and returns a signed answer.
  - Benefits: (a) the gateway owner never sees the question; (b) the owner's IP touches only one endpoint, so the owner never becomes an open web proxy; (c) API keys never ship to every laptop; (d) the same pipeline serves the SMS path; (e) ClickHouse logging is centralised.
  - Fallback mode if the server is down: the gateway runs the pipeline locally with its own keys.
- **Open ports on public Wi-Fi:**
  - Bind the swarm listener only after the user enables sharing.
  - Prefer binding to the swarm interface's IP, not `0.0.0.0`.
  - Require the authenticated handshake before any processing.
  - Use random service names (`swarm-7f3a`, not "Alice's MacBook").
  - Never expose llama.cpp RPC, exo's API port (`localhost:52415`), Ollama or any model server beyond localhost.
  - Expect a Windows Defender Firewall prompt on first listen; on "Public" network profiles inbound may be blocked (prior knowledge, verify on the demo machines).

### Gaps
- Vonage Verify v2 pricing and Germany-specific behaviour: not fetched (Vonage pages were blocked or returned 404 this session).
- No source checked for PyNaCl or libsodium versions in Nov 2026.

---

## Q5. SMS fallback via Vonage: architecture, latency, Germany cost, 160-character and concatenation limits, encoding, honest demo

### Takeaway
SMS fallback means: a phone sends the question by SMS to a Vonage virtual number. Vonage POSTs an inbound webhook to the team's always-online server. The server runs Tavily+Gemini and replies by SMS through the Messages API. Laptops cannot send SMS, so the SMS path needs a phone: the user's own, or a phone peer in the swarm. Keep SMS answers to 2–3 GSM-7 segments (≤306–459 characters, no emoji) to bound cost and avoid UCS-2 (Unicode) encoding, which more than doubles the segment count.

### Cited Findings
- **SMS length:**
  - Single SMS: 160 GSM-7 characters or 70 UCS-2 characters.
  - Concatenated: 153 (GSM-7) or 67 (UCS-2) characters per segment, because of the 6-byte User Data Header.
  - Characters such as €, {, }, [, ], |, ^, ~, \ take two GSM-7 septets.
  - The standard allows up to 255 segments, but providers and carriers cap lower (e.g. 3 or 10).
  — [Twilio glossary: SMS character limit](https://www.twilio.com/docs/glossary/what-sms-character-limit); [AWS: SMS character limits](https://docs.aws.amazon.com/sms-voice/latest/userguide/sms-limitations-character.html); [Plivo: Encoding and concatenation](https://plivo.com/docs/sms/concepts/encoding-and-concatenation); [Exotel: Long SMS](https://developer.exotel.com/docs/sms-support/long-sms)
- Vonage SMS covers more than 200 countries and 700 networks. Vonage has a support article on how concatenated SMS is charged (title found; body not fetched). — [Vonage support: coverage](https://api.support.vonage.com/hc/en-us/articles/204014533-How-many-countries-and-networks-can-I-reach-with-Vonage-Outbound-SMS); [Vonage support: Outbound SMS section](https://api.support.vonage.com/hc/en-us/sections/200621123-Outbound-SMS)
- Messages API pricing is per message, with tiered rates that vary by country. — [Vonage Messages API pricing](https://www.vonage.com/communications-apis/messages/pricing/)
- **Germany cost: conflicting, unverified figures.**
  - Vonage's public pricing page loads rates dynamically. The authoritative source is the Vonage dashboard pricing sheet ([developer.vonage.com dashboard pricing](https://developer.vonage.com/de/dashboard/control/pricing)).
  - Secondary claims for Vonage DE: €0.0050/SMS ([APIScout, 2026](https://apiscout.dev/guides/twilio-vs-vonage-sms-api-guide-2026)) versus €0.076 outbound and €0.0207 inbound ([SMS Partner comparison](https://smspartner.eu/blog/sms-partner-ou-vonage/)). These differ by 15x. Treat both as unreliable.
  - Primary competitor list prices for Germany: Twilio $0.094/message (first 15,000/month) ([Twilio DE pricing](https://www.twilio.com/en-us/sms/pricing/de)); Plivo $0.095–$0.20/SMS by network ([Plivo DE pricing](https://www.plivo.com/sms/pricing/de/)).
- **Webhooks:**
  - Messages API inbound webhooks carry a signed JWT (enabled by default).
  - Success means returning HTTP 200–205; other responses trigger retries. The handler must return at least 200 to avoid callback queuing. These two points come from the Deutsche Telekom developer portal, which mirrors the Vonage docs.
  — [Vonage: Inbound message webhook snippet](https://developer.vonage.com/en/messages/code-snippets/inbound-message); [Telekom/Vonage docs: Webhooks](https://docs.developer.telekom.com/en/concepts/guides/webhooks); [Telekom/Vonage: inbound message](https://docs.developer.telekom.com/en/messages/code-snippets/inbound-message)

### Inferences
- **Architecture:**
  1. A phone sends SMS to the Vonage long virtual number (LVN).
  2. Vonage POSTs to `https://<answer-server>/webhooks/inbound`. Verify the JWT, return 200 immediately, enqueue the job.
  3. A worker runs Tavily+Gemini and produces an SMS variant of the answer.
  4. The worker POSTs `/v1/messages` with `channel: sms`.
  5. The status webhook records delivery. All events go to ClickHouse.
  - Return 200 within a few seconds, before doing the search, so Vonage does not retry and create duplicate answers. Deduplicate on Vonage `message_uuid`.
- **Latency estimate (not measured):**
  - Phone to Vonage inbound: a few seconds.
  - Tavily basic search: Tavily's example response shows `response_time` 1.09 s ([Tavily SDK reference](https://docs.tavily.com/sdk/python/reference)).
  - Gemini Flash-Lite: about 1–2 s.
  - Outbound SMS delivery: a few seconds.
  - End to end: roughly 10–30 s. Show a live timer in the demo rather than promising a number.
- **Encoding:**
  - Ask Gemini for `sms` (≤300 GSM-7-safe characters, 2 segments) alongside `a` (≤480 B).
  - Strip emoji, smart quotes and €. Replace them with ASCII; a single emoji forces UCS-2.
  - Sources: 1 short domain only, e.g. "src: bvg.de".
  - Do not base64 or compress SMS. Base64 inflates size 33%, and binary SMS is not readable on a phone.
- **Cost model:** 600 B in GSM-7 = 4 segments; in UCS-2 = 9 segments. At Twilio-like ~$0.09/segment, a 4-segment answer is about $0.36, a 2-segment answer about $0.18. Plus the inbound SMS and the user's own carrier cost for sending. This is why SMS is the last resort and why the answer is capped at 2 segments.
- **What to show honestly:**
  - "No Wi-Fi peer has data. The phone has a cellular signal good enough for SMS but not data."
  - "The question goes out as 1 SMS. The answer comes back as 2 SMS, and the laptop gets it via the phone peer, or the user reads it on the phone."
  - Never say "without any connection". SMS uses the cellular network.
  - Simplest honest demo if phone-peer code isn't ready: a team member texts the Vonage number from a real phone, and the reply arrives on screen (phone mirrored) and in the dashboard.

### Gaps
- Vonage's verified Germany outbound and inbound SMS price per segment: not obtained (dynamic page, 403 on the support article). Check in the Vonage dashboard before quoting a number in the pitch.
- Not verified: whether a German (+49) Vonage virtual number needs regulatory documents or address proof, and how long provisioning takes. A non-German LVN may be faster but costs the sender international SMS rates.
- Vonage webhook retry schedule and attempt count: not found.

---

## Q6. Web answer pipeline: Tavily features and limits, Gemini summarisation to about 500 B with sources, caching and dedup, store-and-forward queue, cache sharing, ClickHouse telemetry

### Takeaway
Use Tavily `/search` with `search_depth:"basic"` (1 credit), `max_results` 3–5 and `chunks_per_source` ≤3. Feed the snippets to a cheap Gemini Flash-Lite model with a structured-output schema `{a, sms, src[]}` capped at about 480 B. On the 1,000 free Tavily credits per month, that is about 1,000 answers. A SQLite outbox on each device plus a signed, TTL'd answer cache gossiped by hash covers queueing and sharing. ClickHouse is a natural fit for an append-only event log, written by the online answer server.

### Cited Findings
- **Tavily `/search` parameters** (current docs):
  - `query`
  - `search_depth`: `basic`, `advanced`, `fast`; `ultra-fast` is also referenced
  - `max_results`: 0–20 (default 10); `chunks_per_source`: 1–3
  - `topic`, `time_range`, `start_date`, `end_date`
  - `max_age_hours`: −1 to 720
  - `include_answer`: `basic`/`true` or `advanced`, an LLM-generated answer
  - `include_raw_content`: `markdown` or `text`
  - `include_domains` (max 300), `exclude_domains` (max 150), `country`, `language`, `exact_match`, `auto_parameters`, `include_usage`, `safe_search`
  - Error codes: 429, 432 (key or plan limit exceeded), 433, and 434 "Flex tier capacity exceeded", which can refuse requests that set `max_age_hours` under heavy load.
  — [Tavily Search API reference](https://docs.tavily.com/documentation/api-reference/endpoint/search); [Tavily OpenAPI](https://docs.tavily.com/documentation/api-reference/openapi.json)
- `auto_parameters` may silently upgrade `search_depth` to advanced (2 credits) unless `search_depth:"basic"` is set explicitly. `include_answer`, `include_raw_content` and `max_results` must be set manually. — [Tavily Python SDK reference](https://docs.tavily.com/sdk/python/reference)
- **Tavily credits:**
  - Search: basic 1 credit, advanced 2 credits.
  - Extract: basic 1 credit per 5 successful URLs, advanced 2 per 5. Failed extractions are free.
  - 1,000 free credits/month, no card needed. Pay-as-you-go $0.008/credit.
  - Plans: Researcher (free, 1,000), Project $30 (4,000), Bootstrap $100 (15,000), Startup $220 (38,000), Growth $500 (100,000).
  — [Tavily Credits & Pricing](https://docs.tavily.com/documentation/api-credits)
- **Tavily rate limits** are per account (all keys share them):
  - Search: 100 RPM on the free Researcher plan; 1,000 RPM on PAYGO, Project, Bootstrap, Startup; 1,500 RPM on Growth and Scale.
  - Crawl: 100 RPM. Research: 20 RPM. `/usage`: 10 requests per 10 min.
  - Tavily Extract accepts a query and a chunk count of 1–5, with a timeout of 1–60 s.
  — [Tavily Rate Limits](https://docs.tavily.com/documentation/rate-limits); [Tavily OpenAPI](https://docs.tavily.com/documentation/api-reference/openapi.json)
- **Gemini models and pricing** (AI Studio pricing page fetched 28 Nov 2026; paid Standard tier, USD per 1M tokens; every Flash and Flash-Lite model listed also has a free tier):

  | Model | Input | Output |
  |---|---|---|
  | `gemini-3.1-flash-lite` | $0.25 | $1.50 |
  | `gemini-3.5-flash-lite` | $0.30 | $2.50 |
  | `gemini-2.5-flash-lite` | $0.10 | $0.40 |
  | `gemini-3.8-flash` and `gemini-3.6-flash` | $0.75 until 31 Dec 2026, then $1.50 | $3.75, then $7.50 |

  `gemini-2.5-flash` is deprecated. Requests to it reroute to `gemini-3.5-flash-lite` on 1 Dec 2026. — [Google AI Studio: Gemini API pricing](https://aistudio.google.com/docs/pricing)
- **ClickHouse:** no source was fetched this session. See Inferences and Gaps.

### Inferences
- **Pipeline (answer server):**
  1. Normalise the query: lowercase, collapse whitespace, strip punctuation. `key = sha256(norm_q + fresh_bucket)`.
  2. On a cache hit that is still fresh, return the cached answer.
  3. Otherwise call Tavily `search` (`search_depth:"basic"`, `max_results:4`, `chunks_per_source:2`, `include_answer:false`, `include_usage:true`, `time_range` from the `fresh` field). Skip `max_age_hours`, to avoid 434 errors under load.
  4. Call Gemini (`gemini-3.1-flash-lite`, or `gemini-2.5-flash-lite` for cost) with JSON-schema structured output `{a: string ≤480B, sms: string ≤300 chars GSM-7, src: [≤3 short URLs], conf: low|med|high}`. Prompt: "Answer only from these snippets; cite; say 'not found' if unsupported."
  5. Sign the answer, cache it, return it.
  - Cost per answer: about 3k input tokens and 150 output tokens on 3.1 Flash-Lite, about $0.001, plus 1 Tavily credit. In dev the free tiers cover it.
  - Fallback: if Gemini fails, return Tavily's `include_answer:"basic"`, truncated. That costs the same 1 credit.
- **Store-and-forward queue** (each device, SQLite, WAL mode):
  - Table `outbox(id TEXT PK uuid7, created_at, q, fresh, priority, expires_at, attempts, next_try_at, state[queued|sent|answered|expired|failed], route[lan|sms])`.
  - Triggers to flush: a peer advertises `net=online`, the device's own probe succeeds, or a timer fires (backoff 5 s, then up to 5 min).
  - Ordering: FIFO by `created_at` within the same priority. Answers may arrive out of order and are matched by `id`.
  - Expiry: TTL by freshness class, e.g. `fresh=now` 1 h, `day` 24 h, `any` 7 d. Expired items are shown to the user as "question too old, ask again?" rather than silently dropped.
  - Idempotency: the gateway and server deduplicate on `id`.
  - The UI shows "Queued: will send automatically when any device gets signal". This is the honest version of "never says no connection".
- **Cache sharing:**
  - Each peer periodically broadcasts a compact index of `(key_prefix8, fetched_at, ttl)`.
  - On a local miss, ask peers whose index contains the key before going to the gateway.
  - Entries carry the original signature (Q4), so any peer can relay them.
  - Evict LRU at, e.g., 5,000 entries. About 1 KB each, so about 5 MB.
  - Optional semantic dedup: an embedding with a small local model and cosine > 0.92. Stretch goal only.
- **ClickHouse fit:**
  - Yes, for an append-only telemetry table: `events(ts DateTime64, peer_id, req_id, kind[req|fwd|answer|cache_hit|sms_in|sms_out|queue|expire], route, bytes_up, bytes_down, latency_ms, tavily_credits, model, ok)` with `ORDER BY (kind, ts)`.
  - Dashboard queries: bytes saved versus 2.5 MB per answer, median latency per route, cache hit rate.
  - Offline peers buffer events in their SQLite outbox and flush when online (the same queue doing double duty).
  - Run it as ClickHouse Cloud (managed, reachable from the answer server) or local `clickhouse-server` in Docker on the server.
  - Avoid making ClickHouse a dependency of the peers. Only the online server writes to it.
  - This is prior knowledge: verify current Cloud trial terms.

### Gaps
- ClickHouse Cloud free-trial credit amount and duration in Nov 2026: not verified. chDB or embedded ClickHouse status: not verified.
- Tavily `fast` and `ultra-fast` search credit costs: not listed on the credits page fetched.
- Gemini free-tier rate limits (RPM, RPD) per model: not captured.

---

## Q7. Agent-to-agent protocols: should swarm peers be A2A agents, and what is the smallest A2A-compatible subset? What about MCP?

### Takeaway
A2A is now v1.0.0 under the Linux Foundation's Agentic AI Foundation. It defines an Agent Card plus JSON-RPC, gRPC or HTTP+JSON bindings and nine task states. A credible subset fits in a few hours: serve `/.well-known/agent-card.json` and implement JSON-RPC `SendMessage` returning a Task that is `TASK_STATE_COMPLETED` (answer as an artifact) or `TASK_STATE_SUBMITTED`/`WORKING` (queued), plus `GetTask` and `CancelTask`. Recommendation: build the custom compact protocol for the LAN, wire format in Q3, and expose an A2A facade only on the answer server and on any gateway peer, mapping 1:1. Do not run A2A JSON over the constrained link.

### Cited Findings
- The latest released A2A spec is 1.0.0. A2A joined the Agentic AI Foundation (blog dated 27 Aug 2026). — [A2A specification (latest)](https://a2a-protocol.org/latest/specification/); [restfulapi.net: A2A explained](https://restfulapi.net/a2a-protocol/)
- **TaskState values:** `TASK_STATE_SUBMITTED`, `WORKING`, `COMPLETED`, `FAILED`, `CANCELED`, `INPUT_REQUIRED`, `REJECTED`, `AUTH_REQUIRED`, plus `UNSPECIFIED`.
  - Terminal: COMPLETED, FAILED, CANCELED, REJECTED.
  - Interrupted: INPUT_REQUIRED, AUTH_REQUIRED.
  — [A2A spec](https://a2a-protocol.org/latest/specification/)
- **Bindings:** JSON-RPC 2.0, gRPC, HTTP+JSON/REST, plus custom bindings.
  - v1.0 uses PascalCase methods (`SendMessage`, `SendStreamingMessage`, `GetTask`, `CancelTask`), replacing v0.3's `message/send` and `tasks/get`.
  - The `A2A-Version` header defaults to 0.3 when empty.
  — [A2A spec](https://a2a-protocol.org/latest/specification/); [restfulapi.net](https://restfulapi.net/a2a-protocol/); [GitHub a2aproject spec](https://github.com/a2aproject/A2A/blob/main/docs/specification.md)
- **Core operations:** Send Message, Send Streaming Message, Get Task, List Tasks, Cancel Task, Subscribe to Task, push-notification config (Create, Get, List, Delete), Get Extended Agent Card. Streaming, push and the extended card are conditional on the matching capability being declared in the card. — [A2A spec](https://a2a-protocol.org/latest/specification/)
- **Agent Card:**
  - Standard location: `https://{domain}/.well-known/agent-card.json`. Older docs used `/.well-known/agent.json`.
  - v1.0 required fields: `name`, `description`, `version`, `supportedInterfaces` (url, protocolBinding, protocolVersion), `capabilities`, `defaultInputModes`, `defaultOutputModes`, `skills`.
  - Cards can carry signatures (spec §8.4).
  — [restfulapi.net](https://restfulapi.net/a2a-protocol/); [agent2agent.info: Agent Card](https://agent2agent.info/docs/concepts/agentcard/); [Medium: A2A in-depth (older path)](https://medium.com/@saeedhajebi/a2a-protocol-an-in-depth-guide-78387f992f59)
- Example of the v1.0 JSON-RPC result shape: `{"task":{"id":…,"contextId":…,"status":{"state":"TASK_STATE_COMPLETED"},"artifacts":[{"artifactId":…,"parts":[{"text":…}]}]}}`. — [GitHub a2aproject spec §6.1](https://github.com/a2aproject/A2A/blob/main/docs/specification.md)

### Inferences
- **Smallest A2A-compatible subset (about 2–3 h in FastAPI or Express):**
  1. Serve `GET /.well-known/agent-card.json`:
     - `skills`: `web_answer` ("answer a question from the live web in ≤500 B with sources"), and optionally `cached_answer`.
     - `capabilities`: `{streaming:false, pushNotifications:false}`.
     - `extensions` or metadata: the swarm capability bits (`has_internet`, `metered`, `battery`, `has_gpu`).
  2. `POST /a2a` JSON-RPC with `SendMessage`:
     - Returns a COMPLETED task with a text artifact containing the JSON answer.
     - Or returns SUBMITTED if queued.
     - Or REJECTED if over quota.
     - AUTH_REQUIRED fits "pair first".
  3. `GetTask` lets queued tasks be polled. `CancelTask` and `ListTasks` can be trivial.
  4. Honour the `A2A-Version: 1.0` header.
  - This lets the team say "every device in the swarm is an A2A agent" and show the Agent Card JSON on stage, while the LAN frames stay about 0.9 KB.
  - The A2A task lifecycle maps naturally to the queue: SUBMITTED = queued, WORKING = forwarded, COMPLETED/FAILED, plus expiry. CANCELED or a custom FAILED reason covers TTL expiry.
- **MCP:**
  - MCP is agent-to-tool, not agent-to-agent.
  - Cheapest credible use: wrap the swarm as one MCP tool `swarm_web_answer(query)` that the local router agent, or any MCP client such as Claude Desktop, can call.
  - It is a nice addition for 1 h. It is not a substitute for the peer protocol.
- **Do not** implement gRPC or SSE streaming, push notifications, or card signing in 20 hours. Mention card signing as the production path for peer identity.

### Gaps
- MCP current spec version and date as of Nov 2026: not fetched this session.
- A2A v1.0 full AgentCard field table and the `extensions` declaration format: not read in full (the spec page is 257 KB; only the first 100 KB was parsed).
- Official A2A Python SDK version compatible with v1.0: not checked.

---

## Q8. Optional compute pooling across peers (llama.cpp RPC, exo, data-parallel distribution): when is it worth it, and what are the security warnings?

### Takeaway
Skip compute pooling for the demo. A distilled router model fits on every laptop, so pooling adds LAN latency for no gain. Pooling only pays off when a model is larger than any single device's memory. Both llama.cpp RPC and exo are LAN services with weak or no authentication, which is unacceptable on venue Wi-Fi. At most, mention "data-parallel task offload" (a peer with a GPU runs whole requests) as roadmap.

### Cited Findings
- **llama.cpp RPC:**
  - `ggml-rpc-server` exposes a host's ggml devices (CUDA, Metal, CPU) over TCP. The default endpoint shown is `127.0.0.1:50052`.
  - The main host passes `--rpc host:port,...`. llama.cpp splits model weights and KV cache across local and remote devices in proportion to free memory; `--tensor-split` overrides this.
  - The README calls it a fragile, insecure proof of concept and says never to run it on an open network.
  — [llama.cpp tools/rpc README](https://raw.githubusercontent.com/ggml-org/llama.cpp/refs/heads/master/tools/rpc/README.md); [llama.cpp tools/rpc](https://github.com/ggml-org/llama.cpp/tree/master/tools/rpc)
- A llama.cpp discussion reports that the RPC server lacks authentication and has memory-address-disclosure vulnerabilities. A security note on RPC was added to the repo. — [Discussion #14932](https://github.com/ggml-org/llama.cpp/discussions/14932); [Issue #13061](https://github.com/ggml-org/llama.cpp/issues/13061)
- **exo (exo-explore):**
  - "Run a personal AI cluster from everyday devices", with automatic discovery and no manual configuration.
  - Tensor parallelism: up to 1.8x speedup on 2 devices and 3.2x on 4 devices.
  - RDMA over Thunderbolt requires TB5 cables, and every device must connect to every other.
  - Dashboard and API at `localhost:52415`; OpenAI-, Claude Messages-, Responses- and Ollama-compatible APIs.
  - Older versions used ring partitioning with layers proportional to device memory (example: 16 GB total across devices for Llama 3.1 8B fp16).
  — [exo-explore/exo](https://github.com/exo-explore/exo)

### Inferences
- **Worth it only when:** the model exceeds single-device RAM or VRAM, links are fast (wired, Thunderbolt), and peers are trusted. On shared Wi-Fi, per-token cross-device hops make layer- or tensor-splitting slower than running a small model locally.
- **Better fit for the product: data-parallel offload.**
  - Peers advertise `gpu=1` and `q=` (queue depth).
  - A requester with a heavy local task (e.g. a longer local answer) can send the whole prompt to a GPU peer through the same encrypted channel.
  - This is the same code path as the web-answer forwarding, with a different skill in the Agent Card.
- **Security:** never bind ggml-rpc-server, exo or Ollama to a LAN interface on public Wi-Fi. If demonstrated at all, only on the team's own router.

### Gaps
- No benchmark sourced for Wi-Fi-based llama.cpp RPC throughput with small models.
- Not verified: whether exo's current release includes peer authentication.

---

## Q9. Precedents and differentiation: Bitchat, Briar, Meshtastic, Apple Instant Hotspot and Continuity, Android tethering, Google Nearby and Quick Share, Connectify and Speedify. Why isn't "just use a phone hotspot" the full answer?

### Takeaway
Existing tools fall into two groups. Mesh messengers (Bitchat, Briar, Meshtastic) move human chat with no internet at all. Tethering and bonding tools (hotspot, Instant Hotspot, Connectify, Speedify) share or bond a full IP connection. Nobody combines automatic many-device gateway selection, answer-sized traffic that is 3,000x smaller than browsing, store-and-forward queueing, an SMS last resort, and a shared signed answer cache for an AI agent. That combination is the differentiation.

### Cited Findings
- Bitchat (Jack Dorsey, July 2025):
  - Bluetooth LE mesh messaging with no servers, internet, phone numbers or central infrastructure.
  - Messages relay automatically to extend range.
  - Wi-Fi Direct planned.
  - No external security review at launch.
  — [heise](https://heise.de/-10477864); [New Atlas](https://newatlas.com/consumer-tech/jack-dorsey-bitchat-messaging-app-offline-access-bluetooth); [The Register](https://www.theregister.com/2025/07/08/jack_dorsey_debuts_bitchat/); [TechRepublic](https://www.techrepublic.com/article/news-jack-dorsey-bitchat/)
- Briar syncs over Bluetooth and Wi-Fi only between pre-authenticated contacts, with an offline range of about 10 m. A claim that Briar entered maintenance mode could not be confirmed from a primary source. — [Mesh Networking for Mortals, ch. 10](https://cloudstreet-dev.github.io/Mesh-Networking-for-Mortals/ch10-briar-bitchat.html)
- Meshtastic is an open-source off-grid mesh on cheap low-power LoRa radios for short text. Sources disagree on whether it needs LoRaWAN gateways; it is generally described as LoRa, not LoRaWAN. — [heise](https://heise.de/-10477864); [The Register forum](https://forums.theregister.com/forum/all/2025/07/08/jack_dorsey_debuts_bitchat/)
- exo shows the "pool everyday devices" pattern for compute, not connectivity. — [exo-explore/exo](https://github.com/exo-explore/exo)

### Inferences
(Prior knowledge; the tethering and bonding products were not re-verified this session.)
- Apple Instant Hotspot and Continuity, and Android tethering, share one device's full IP connection with devices that manually join it. Connectify Hotspot turns a PC into a hotspot. Speedify bonds several uplinks of one device. Google Nearby and Quick Share move files between nearby devices.
- **Why a hotspot is not the full answer:**
  1. **Manual and one-to-one:** someone must turn it on and others must join. The swarm auto-selects any willing peer among many and fails over.
  2. **Full-weight traffic:** a hotspot carries 2.5 MB pages and background sync over a metered or weak link. The swarm sends about 0.9 KB per answer, so it works on 1-bar links where a page load times out.
  3. **No queueing:** a hotspot with no signal is just "no internet". The swarm queues and auto-sends when any device regains signal, and falls back to SMS.
  4. **No sharing of results:** each device re-downloads the same thing. The swarm caches signed answers and shares them, so the second person asking costs zero bytes.
  5. **Owner exposure:** a hotspot gives guests the owner's whole connection and IP for arbitrary traffic. The swarm's blind relay sends only encrypted questions to one endpoint, with quotas and an "unmetered or AC only" toggle.
  6. **Agent-native:** peers are discoverable agents with capability cards (A2A), so the local router model can reason about "which device can help".
- **Positioning line consistent with the honesty constraint:** "If any device nearby has any connection, even 1 bar or just SMS, your AI can use it. If none do, it queues and answers the moment one does."

### Gaps
- Feature details and 2026 status of Apple Instant Hotspot, Speedify, Connectify and Google Quick Share: not fetched.
- Bitchat's 2026 feature set (e.g. Wi-Fi Direct shipped or not): unverified. A dev.to post cited a "v2.0, July 6, 2026" whitepaper that could not be verified.

---

## Q10. Recommended minimal architecture buildable in about 20 hours by 1–2 developers

### Takeaway
Use Python end to end. Each peer runs one asyncio daemon: zeroconf discovery, a TCP listener with SecretBox (pre-shared key from QR) frames, SQLite outbox and cache, and a connectivity prober. One always-online answer server (FastAPI) holds the Tavily, Gemini and Vonage keys, serves the A2A facade, receives Vonage webhooks, and writes ClickHouse events. Gateways are blind relays to it. Demo on the team's own router, with one laptop's tether as the only uplink.

### Cited Findings
- Tavily: basic search is 1 credit, 1,000 free credits/month, 100 RPM on the free plan. This is enough for a hackathon. — [Tavily credits](https://docs.tavily.com/documentation/api-credits); [Tavily rate limits](https://docs.tavily.com/documentation/rate-limits)
- Gemini Flash-Lite models have free tiers and paid prices from $0.10–$0.30 per 1M input tokens. — [Gemini pricing](https://aistudio.google.com/docs/pricing)
- Vonage Messages webhooks are JWT-signed by default and must return 200–205. — [Vonage signed webhooks](https://developer.vonage.com/en/messages/concepts/signed-webhooks); [Telekom/Vonage webhooks guide](https://docs.developer.telekom.com/en/concepts/guides/webhooks)
- The A2A v1.0 minimal surface is the Agent Card plus JSON-RPC `SendMessage` and `GetTask`. — [A2A spec](https://a2a-protocol.org/latest/specification/)
- The median mobile page is 2,559 KB, versus about 0.9 KB per swarm answer. — [Web Almanac 2025](https://almanac.httparchive.org/en/2025/page-weight)

### Inferences
- **Components:**
  1. `peerd`, Python 3.12 asyncio:
     - `python-zeroconf` advertise and browse `_swarm._tcp`, TXT capability bits (Q2).
     - TCP server, length-prefixed frames, PyNaCl `SecretBox(K)` plus Ed25519 identity.
     - Prober loop every 20 s: generate_204, then the answer server's `/health`.
     - SQLite tables `outbox`, `cache`, `events_buffer`.
     - Local HTTP API on `127.0.0.1` for the agent and UI: `POST /ask` returns `{answer|queued, route}`.
  2. Router integration: the distilled router decides local versus web. "Web" calls `peerd /ask`. Order: own internet, then cache, then peer cache, then gateway, then SMS (if `sms=1`), then queue.
  3. `answer-server` (FastAPI on Fly, Render or Cloud Run, or a team laptop with a public tunnel):
     - `POST /relay`: sealed-box query in, signed answer out.
     - `POST /webhooks/inbound` and `/webhooks/status` for Vonage.
     - `/.well-known/agent-card.json` and `POST /a2a`.
     - Tavily → Gemini → sign → cache.
     - ClickHouse insert, async and batched.
  4. Dashboard: one page querying ClickHouse. Peers online, route per request, bytes on wire versus 2.5 MB, latency, cache hits, queue depth.
- **Build order with hour estimates:**
  1. (2 h) Answer server: Tavily+Gemini endpoint plus signing.
  2. (3 h) peerd: TCP + SecretBox + `/ask` with a direct LAN gateway hop.
  3. (2 h) Zeroconf discovery plus capability TXT plus prober.
  4. (2 h) SQLite outbox with auto-flush on "gateway appeared".
  5. (1.5 h) Cache plus peer cache lookup.
  6. (2 h) Vonage inbound and outbound SMS on the server.
  7. (1.5 h) ClickHouse events plus dashboard.
  8. (1.5 h) QR pairing.
  9. (1 h) A2A card plus `SendMessage`/`GetTask` facade.
  10. (3 h) Demo rehearsal on the team's own router, failure drills, fallback video.
  - Total about 19.5 h. Cut items 9 and 8 first. Pairing can be a hard-coded `K` with the QR shown only as UI.
- **Demo script:**
  1. Laptop A (no uplink) asks "what's the BVG strike status today?". The router says web. B is the gateway. Answer in about 3 s. The dashboard shows "0.9 KB vs 2.5 MB".
  2. Pull B's tether. Ask again. "Queued, will send when any device gets signal." Replug. Auto-answered.
  3. Ask the same question from laptop C: answered from the swarm cache, 0 bytes upstream.
  4. Kill all uplinks. A phone texts the Vonage number. The SMS answer arrives (2 segments).
  - Say explicitly: "Without any signal at all, it waits. It never pretends to search."
- **Robustness:**
  - Pre-record a fallback video.
  - Keep a hotspot phone as a backup swarm LAN.
  - Pin model and Tavily responses in cache for the exact demo questions, in case the venue's internet dies.
  - Run the answer server where it has independent connectivity (cloud).

### Gaps
- No end-to-end latency measurements exist yet. Measure on the actual devices and router.
- Vonage DE number provisioning time and price: unknown. Verify before committing to a live SMS demo. Have a non-DE number as backup.
