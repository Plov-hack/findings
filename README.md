# Findings

These are my research findings for our Big Berlin Hack 2026 project: **an AI that never says "no connection"**.

It is an offline-first agent that runs on your own devices:

- A small router model, fine-tuned with distil labs, decides whether to answer locally or search the web.
- When your device has no internet, it borrows the connection of a nearby device in the swarm. Only a tiny encrypted question goes out and a compact answer (about 0.9 KB) comes back.
- When nothing is connected, the question waits in a queue and sends itself as soon as any device gets signal. Answers are shared across the swarm.
- **Plovik**, a pet that lives in the MacBook notch (a top-center pill on Windows and Linux), shows what the agent is doing, keeps you updated, and asks you right there when the agent needs permission or a choice.

## What's here

| File | What it covers |
|---|---|
| [REPORT.md](REPORT.md) | The full plan: models and the distil training plan, desktop architecture and reusable open-source code, the pet's design and state machine, permission and notification UX, the agent-to-UI protocol, swarm networking and security, the competitive landscape, side challenges, an hour-by-hour plan to Sunday 14:00, demo/video/pitch scripts, risks, decisions to make now, and facts to verify on site |
| [research-notes/models_runtimes.md](research-notes/models_runtimes.md) | distil labs task types and students, open-source models, llama.cpp, router training and evaluation plan |
| [research-notes/desktop_shell.md](research-notes/desktop_shell.md) | How notch apps work on macOS, Windows and Linux equivalents, Tauri vs native, reusable repos and their licenses |
| [research-notes/pet_design.md](research-notes/pet_design.md) | Lessons from Clippy and other pets, character concepts, the state machine, animation tech, accessibility |
| [research-notes/hitl_ux_protocol.md](research-notes/hitl_ux_protocol.md) | How agent tools ask for approval, risk tiers, permission cards, the local JSON-RPC protocol and its security |
| [research-notes/swarm_connectivity.md](research-notes/swarm_connectivity.md) | Discovery, gateway selection, blind relay encryption, SMS fallback, the Tavily and Gemini answer pipeline, A2A |
| [research-notes/landscape_execution.md](research-notes/landscape_execution.md) | Competitors, coverage and usefulness evidence for Germany, side challenges, team split, scripts, risks |

## The stack in one table

| Layer | Choice |
|---|---|
| Router | Qwen3.5-2B fine-tuned with distil labs as a two-tool call (`web_search` or `answer_locally`); Qwen3-1.7B as fallback |
| Local inference | llama.cpp `llama-server` with GGUF on all three operating systems |
| Agent core | One Python asyncio daemon: router, permission policy, swarm, queue, UI socket |
| UI | Tauri 2 on Mac, Windows and Linux, with a native panel over the Mac notch; SwiftUI + DynamicNotchKit as the Mac fallback |
| Pet | Plovik, a rice grain with a glowing antenna, drawn in SVG + CSS |
| Swarm | zeroconf discovery, encrypted TCP, the gateway as a blind relay to an answer server |
| Web answers | Tavily search, then Gemini compresses the result to about 500 bytes |
| Last mile and trust | Vonage SMS fallback and Vonage Verify codes to admit new devices |

## Before you rely on it

The research was done on 28 Nov 2026. A few things could not be confirmed and must be checked on site (full list at the end of the report):

- What distil labs exports (GGUF or not), how long a training run takes at the event, and the cost per run.
- Whether llama.cpp parses Qwen3.5 tool calls out of the box.
- Vonage trial limits and German SMS prices.
- Whether `tauri-nspanel` can place a window over the notch.

Latency and byte numbers in the report are estimates until we measure them ourselves.
