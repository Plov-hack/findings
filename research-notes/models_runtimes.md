# Models, runtimes and distil labs plan for an offline-first router agent (state: 28 Nov 2026)

Research notes for the Big Berlin Hack "Going Offline" track. Sources were read on 28 Nov 2026. Some pages were read through a summarizing fetch tool, so exact model names and numbers must be checked against the linked page before they go on a slide.

## 1. What distil labs supports (base models, task types, synthetic data, training time, export, local deployment)

### Takeaway
distil labs now has only two task types: `question-answering` (classification is QA plus a label mutator) and `chat-completion` (multi-turn, optional tool calls). Tool-calling students include Qwen3.5 0.8B/2B/4B/9B, Qwen3 0.6B/1.7B/4B, Llama 3.2 1B/3B, LFM2/LFM2.5 350M-2.6B, Gemma 4 E2B/E4B and FunctionGemma 270M. Gemma 3 and SmolLM2 are supported but cannot do tool calling. A realistic tool-calling build is about 6 hours. You get weights plus an Ollama Modelfile, and `distil model deploy local` serves the model with llama.cpp.

### Cited Findings
**Platform and workflow**
- Setup: `curl -fsSL https://cli-assets.distillabs.ai/install.sh | sh`, then `distil signup`, then `distil skill install`. The recommended path is to let a coding agent (Claude Code, Codex, Cursor) drive the build from `distillabs.ai/onboarding.md`. The dashboard is at app.distillabs.ai — [distil docs overview](https://www.distillabs.ai/docs/getting-started/overview/)
- New accounts start with $50 of credit, which "covers a worked example". The worked-example presets use a $10 budget and an iteration cap of 2. They also skip smoke runs, use one teacher evaluation, and add 200 rows per iteration. Changes under 0.05 count as noise — [distil onboarding.md](https://www.distillabs.ai/onboarding.md)
- The seed-data CLI flow is `distil seed-dataset create --data ./my-data-dir` → `distil training-dataset create-from-seed-dataset <id>` → `distil slm create-from-training-dataset <id>` — [distil: few-shot fine-tuning with 10 examples](https://www.distillabs.ai/learn/few-shot-fine-tuning-train-model-with-10-examples/)
- The flow: a large teacher model writes the training data for one task, and a small student learns it. Jobs run on distil labs hardware whether or not the user watches — [distil onboarding.md](https://www.distillabs.ai/onboarding.md)

**Task types (current docs)**
- `base.task` is either `question-answering` or `chat-completion`. Every task type can be trained from production traces or from a labeled dataset — [distil task selection](https://www.distillabs.ai/docs/build/task-selection/)
- Classification is `question-answering`. The `user` turn holds the input, the `assistant` turn holds only the label, and the `task_description` lists the labels with "Answer with the label only". One mutator gets one value per label (for example "a message whose correct label is billing"). `method: adaptive` evens out the label mix, and `target_distribution: match_seed` follows the seed mix. The metric is `binary` exact match (accuracy). An old `task: classification` config is rejected. Nothing checks that every label appears in each split — [distil task selection](https://www.distillabs.ai/docs/build/task-selection/)
- QA output is free text, JSON documents included. An LLM judge scores it with `llm-as-a-judge-reference-free`, guided by `llm_as_a_judge_instructions` — [distil task selection](https://www.distillabs.ai/docs/build/task-selection/)
- `chat-completion`: assistant turns can be text, tool calls, or both. Tool results can be fed back for agent loops, and parallel calls are supported. Scoring is an LLM judge plus tool-call metrics. "Chat completion with tools declared works with only some students and teachers" — [distil task selection](https://www.distillabs.ai/docs/build/task-selection/)
- Information extraction and open-book QA are both `question-answering`; retrieved text goes inside the user message — [distil task selection](https://www.distillabs.ai/docs/build/task-selection/)

**Supported students (tool calling ✓/✗) — read via summarizer, verify names**
- ✓ Qwen3.5: `Qwen3.5-0.8B`, `Qwen3.5-2B`, `Qwen3.5-4B`, `Qwen3.5-9B`
- ✓ Qwen3: `Qwen3-0.6B`, `Qwen3-1.7B`, `Qwen3-4B-Instruct-2507`, `Qwen3-8B`
- ✓ Llama: `Llama-3.2-1B-Instruct`, `Llama-3.2-3B-Instruct`, `Llama-3.1-8B-Instruct`
- ✓ LFM2/LFM2.5: `LFM2-350M`, `LFM2-1.2B`, `LFM2-2.6B`, `LFM2.5-350M`, `LFM2.5-1.2B-Instruct`
- ✓ `gemma-4-E2B-it`, `gemma-4-E4B-it`, `functiongemma-270m-it`
- ✓ larger options: `Granite-4.2-8B`, `Qwen3.6-35B-A3B`, `Qwen3.8-27B`, `Nemotron-3.5-Lightning-30B-A3B`
- ✗ (no tool calling): `gemma-3-270m-it`, `gemma-3-1b-it`, `gemma-3-4b-it`, `SmolLM2-135M-Instruct`, `SmolLM2-1.7B-Instruct`
- The docs call 4B "The default: start here". The smallest tiers (135M-350M) are labeled for extreme latency or on-device use
- Source for all student rows: [distil supported models](https://www.distillabs.ai/docs/reference/supported-models)

**Teachers**
- Only open-weight teachers can be used for distillation: GLM-5.3 variants, Kimi K3/K3.1, Qwen3.8-2.4T-A95B, Nemotron 3.5 Super, `openai.gpt-oss-120b`
- Proprietary models (Claude, GPT-5.x/6.x, Gemini 3.x Flash/Pro) are allowed for teacher evaluation only
- Every teacher works with tool-calling jobs. `synthgen.teacher_temperature` must be between 0.5 and 0.7
- Source for all teacher rows: [distil supported models](https://www.distillabs.ai/docs/reference/supported-models)

**Training time and published results**
- Restaurant-booking multi-turn tool calling (19 Apr 2026). Student Qwen3-1.7B, teacher GLM-5. Input was 327 noisy production traces, expanded to about 10,000 synthetic rows. Trace processing took about 10 minutes. Training took about 6 hours, covering teacher evaluation, synthetic data generation and fine-tuning — [distil blog: train an SLM from production traces](https://www.distillabs.ai/blog/train-an-slm-from-your-production-traces-with-the-distil-labs-claude-skill/)
- Scores from that run:
  - Base Qwen3-1.7B: LLM-judge 0.513, staged_tool_call 0.535, function match 45/78
  - Teacher GLM-5: 0.808, 0.695, 69/78
  - Tuned 1.7B: 0.846, 0.769, 76/78
  - Source: [same blog](https://www.distillabs.ai/blog/train-an-slm-from-your-production-traces-with-the-distil-labs-claude-skill/)
- distil-home-assistant-qwen3: Qwen3-0.6B, teacher GPT-oss-120B, trained from 50 hand-written multi-turn conversations over 6 functions, expanded to "thousands". Tool-call accuracy is 96.7% for the student vs 94.1% for the teacher; ROUGE is 99.2 vs 98.2. No untuned baseline is reported. English only, Apache-2.0 — [HF model card](https://huggingface.co/distil-labs/distil-home-assistant-qwen3)
- Benchmark of 12 students on 8 tasks (10 Dec 2025, older than Qwen3.5). Teacher GPT-OSS-120B, 10k synthetic examples per task, 4 epochs, lr 5e-5, LoRA rank 64 — [distil blog: 12 SLMs benchmark](https://www.distillabs.ai/blog/we-benchmarked-12-small-language-models-across-8-tasks-to-find-the-best-base-model-for-fine-tuning)
  - Rank after fine-tuning: Qwen3-4B-2507 #1, Qwen3-8B #2, Llama-3.1-8B #3, Qwen3-1.7B #4, Llama-3.2-3B #5, Qwen3-0.6B #6
  - Biggest gain from tuning: Llama-3.2-1B, then Llama-3.2-3B, then Qwen3-0.6B
  - Qwen3-4B matches or beats the teacher on 7 of 8 tasks. On TREC question-type classification it goes from 0.51 base to 0.93 tuned (teacher 0.89). On SQuAD 2.0 it goes from 0.26 to 0.71 (teacher 0.52)
- Distil-Qwen3-0.6B-SHELLper (bash function calling) reports 100% tool-call accuracy on an internal test set, with a Qwen3-235B teacher. This is a secondary listing — [Featherless listing](https://featherless.ai/models/distil-labs/distil-qwen3-0.6b-SHELLper)

**Export and local deployment**
- The home-assistant model ships as safetensors (BF16) plus a separate `-gguf` repo. Ollama runs it via `ollama create … -f Modelfile`; vLLM via `vllm serve …`; Docker Model Runner, SGLang and Transformers usage are also listed — [HF model card](https://huggingface.co/distil-labs/distil-home-assistant-qwen3)
- `distil model download` returns the weights and a Modelfile. `distil model deploy local` "runs a local OpenAI-compatible server via llama-cpp". Hosted serving: `distil deployment create-from-slm <slm-id>` and `distil inference-endpoint create-from-deployment … --fallback-model …` — [distil traces blog](https://www.distillabs.ai/blog/train-an-slm-from-your-production-traces-with-the-distil-labs-claude-skill/)
- A third-party wiki says the download package holds model weights, LoRA adapters and deployment configs, plus a Modelfile for Ollama. Not verified against official docs (the wiki page returned HTTP 429 on fetch) — [DeepWiki distil-cli-skill deployment guide](https://deepwiki.com/distil-labs/distil-cli-skill/9-deployment-guide)
- The onboarding script says the trained model "is theirs to download and run with vLLM" — [distil onboarding.md](https://www.distillabs.ai/onboarding.md)

### Inferences
- The student list has no Qwen3.5 or Gemma 4 student below 0.8B. For "phone-size" the options are LFM2.5-350M, FunctionGemma-270M and Qwen3-0.6B.
- Training time is the critical path. About 6 hours per build means at most 2-3 build rounds in 20 hours. Start the first job now. Run the size variants as parallel jobs, not one after another (assumption: distil runs jobs from one account at the same time; not confirmed).
- A proprietary Gemini model can be the teacher-evaluation and cloud baseline. It cannot be the distillation teacher. Use `openai.gpt-oss-120b` or GLM-5.3 as the teacher.
- Because `distil model deploy local` already uses llama.cpp, the GGUF/llama.cpp path is the one distil supports end to end. That makes llama.cpp the lowest-risk runtime.

### Gaps
- Official docs on the exact download package (is GGUF included or only safetensors + LoRA? which quantization?) were not fetched. Firecrawl credits ran out and DeepWiki returned 429. Run `distil model download` once early and inspect the files.
- Price per training job was not found. "Training burns credits" is the only statement.
- No public "Going Offline" hackathon quickstart page was found.
- No published distil results were found for Qwen3.5, Gemma 4 or LFM2.5 students. All published tool-calling evidence is on Qwen3-0.6B and Qwen3-1.7B.
- Whether a German-language task trains as well as English was not documented. All published examples are English.

## 2. Best open models ≤4B per job (routing, local assistant, STT, TTS, embeddings): license, size, RAM, speed

### Takeaway
- Router: Qwen3.5-2B (Apache-2.0, <2 GB at 4-bit), with Qwen3.5-0.8B or Qwen3-0.6B as the small variant.
- Local assistant: Qwen3.5-4B (~3 GB at 4-bit) or Gemma 4 E4B (Apache-2.0).
- STT: NVIDIA Parakeet TDT 0.6B v3 (25 European languages incl. German), which now runs in whisper.cpp. Fallback: whisper large-v3-turbo.
- TTS: Piper (Thorsten German voice is CC0) or Kokoro-82M (Apache-2.0; English official, German only through community voices).
- Embeddings: Qwen3-Embedding-0.6B (Apache-2.0, 32K context).

### Cited Findings
**Small LLMs**
- Qwen3.5 small series: 0.8B/2B/4B/9B dense, released 2 Mar 2026, Apache-2.0, 262K context, native vision, one hybrid thinking/non-thinking model. Base versions were also released — [Artificial Analysis](https://artificialanalysis.ai/articles/qwen3-5-small-models); [HF Qwen3.5-2B card](https://huggingface.co/Qwen/Qwen3.5-2B)
- Artificial Analysis Intelligence Index (reasoning mode): 0.8B = 9, 2B = 16, 4B = 27, 9B = 32. Qwen3 equivalents: 0.6B = 6.5, 1.7B ≈ 13, 4B-2507 = 18. Memory at 4-bit: under 2 GB for 0.8B and 2B, about 3 GB for 4B, about 6 GB for 9B — [Artificial Analysis](https://artificialanalysis.ai/articles/qwen3-5-small-models)
- Qwen3.5 small models are verbose in reasoning mode: the 2B used about 390M output tokens on the index, vs 98M for the 27B. On AA-Omniscience the 4B hallucinates 80% of the time and the 9B 82% — [Artificial Analysis](https://artificialanalysis.ai/articles/qwen3-5-small-models)
- The llama.cpp README uses `ggml-org/Qwen3.5-0.8B-GGUF` as its example model, so Qwen3.5 is supported upstream — [llama.cpp README](https://raw.githubusercontent.com/ggml-org/llama.cpp/master/README.md)
- Gemma 4 E2B/E4B: Apache-2.0, 128K context — [Google LiteRT-LM Gemma 4 page](https://developers.google.com/edge/litert-lm/models/gemma-4); [HF gemma-4-E2B](https://huggingface.co/google/gemma-4-E2B); [VentureBeat on the Apache-2.0 change](https://venturebeat.com/technology/google-releases-gemma-4-under-apache-2-0-and-that-license-change-may-matter)
- Gemma 4 E2B decode speed in Google's LiteRT-LM (not llama.cpp): 42 tok/s on CPU and 160 tok/s on GPU on a MacBook Pro M4; 30 and 48 tok/s on an Intel Lunar Lake laptop; 8 tok/s on a Raspberry Pi 5 — [Google LiteRT-LM Gemma 4](https://developers.google.com/edge/litert-lm/models/gemma-4)
- RTX 4060 Laptop, estimator site (method not stated): Qwen3.5-4B Q4_K_M at 3.4 GB ≈ 51 tok/s; Gemma 3 4B Q4_K_M ≈ 58.6 tok/s — [llmrun.dev RTX 4060 Laptop](https://llmrun.dev/gpu/rtx-4060-laptop?models-page=5)
- The laptop 4060 power limit depends on the chassis (up to 115 W), so sustained speed varies by laptop — [llmconfigurator](https://llmconfigurator.com/en/upgrade/laptop-rtx-4060-8gb/to-run-llama-3-1-8b)
- llama.cpp Apple Silicon benchmark (Llama-2-7B Q4_0, ~3.8 GB, tg128 tok/s; older build from Nov 2023): M1 14.2, M2 21.7, M3 21.3, M4 24.1, M1 Pro 35.5, M3 Pro 30.7, M4 Pro 49.6-50.7, M3 Max 56.6-66.3, M4 Max 70.0-83.1. Prompt processing (pp512): M1 ~108, M4 ~221, M4 Max ~886 tok/s — [llama.cpp discussion #4167](https://github.com/ggml-org/llama.cpp/discussions/4167)
- Distil tunability favors the Qwen3 and Llama-3.2 families; Gemma 3 and SmolLM2 trail. These are 2025 data without Qwen3.5 — [distil 12-SLM benchmark](https://www.distillabs.ai/blog/we-benchmarked-12-small-language-models-across-8-tasks-to-find-the-best-base-model-for-fine-tuning)

**Speech-to-text**
- Parakeet TDT 0.6B v3: 25 European languages, German included. Whisper large-v3 covers 99 languages — [OpenWhispr comparison](https://openwhispr.com/blog/parakeet-vs-whisper-vs-nemotron)
- Open ASR Leaderboard RTFx (GPU, batch): Parakeet v3 ≈ 3,333x real time, Moonshine tiny ≈ 753x, whisper large-v3-turbo ≈ 200x. English average WER: Parakeet v3 6.32% vs Whisper large-v3 7.44% — [OpenWhispr comparison](https://openwhispr.com/blog/parakeet-vs-whisper-vs-nemotron)
- parakeet.cpp is about 27x faster than whisper.cpp turbo on CPU and about 12x faster on GPU, same clip and same accuracy — [LocalAI blog](https://localai.io/blog/parakeet-cpp-asr-on-cpu/)
- whisper.cpp now has a `parakeet-cli` target. `ggml-org/parakeet-GGUF` ships Parakeet v3 in F32/F16/Q8_0/Q4_0/Q4_K. Commands: build with `cmake --build build --target parakeet-cli`, then `./build/bin/parakeet-cli -m models/ggml-parakeet-tdt-0.6b-v3-q8_0.bin -f samples/jfk.wav`. The repo is tagged MIT — [HF ggml-org/parakeet-GGUF](https://huggingface.co/ggml-org/parakeet-GGUF)
- Moonshine streaming-medium (245M) is reported to beat Whisper large-v3 on average English WER — [OpenWhispr comparison](https://openwhispr.com/blog/parakeet-vs-whisper-vs-nemotron)

**Text-to-speech**
- Kokoro-82M: Apache-2.0, 82M parameters. v1.0 has 8 languages and 54 voices. Python `kokoro` package with `misaki` G2P — [HF hexgrad/Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M)
- Kokoro has no official German voice (open request for funding) — [kokoro issue #290](https://github.com/hexgrad/kokoro/issues/290)
- Community German Kokoro voices: "Martin" (Apache-2.0, ONNX, runs on CPU) — [HF Kokoro-82M-ONNX-German-Martin](https://huggingface.co/huggingFresse/Kokoro-82M-ONNX-German-Martin). A Thorsten fine-tune needs German forks of misaki/kokoro — [HF Thorsten-Voice/Kokoro](https://huggingface.co/Thorsten-Voice/Kokoro)
- Piper: each voice carries its own license. The German Thorsten voice is CC0 — [HF piper de_DE-thorsten-medium](https://huggingface.co/Trelis/piper-de-de-thorsten-medium); [Thorsten-Voice](https://WWW.GITHUB.COM/thorstenMueller/Thorsten-Voice). A GGUF voice bundle lists CC0 voices including Thorsten and Kerstin — [HF cstr/piper-voices-GGUF](https://huggingface.co/cstr/piper-voices-GGUF)

**Embeddings**
- Qwen3-Embedding-0.6B: Apache-2.0, 32K context, MMTEB average 64.33, MIRACL-de nDCG@10 54.21 — [WZ-IT German embedding comparison](https://wz-it.com/en/blog/best-embedding-models-german/)
- EmbeddingGemma-300m: Gemma Terms of Use with a prohibited-use policy, 2K context, MIRACL-de nDCG@10 56.60 — [WZ-IT German embedding comparison](https://wz-it.com/en/blog/best-embedding-models-german/)
- Community GGUF builds of Qwen3-Embedding-0.6B are about 400-640 MB — [HF Mungert/Qwen3-Embedding-0.6B-GGUF](https://huggingface.co/Mungert/Qwen3-Embedding-0.6B-GGUF)
- llama-server serves embeddings with `--embedding --pooling {none,mean,cls,last,rank}` and has a `/v1/rerank` route — [llama.cpp server README](https://raw.githubusercontent.com/ggml-org/llama.cpp/master/tools/server/README.md)

### Inferences
- Decode speed is roughly bound by memory bandwidth, so it scales inversely with model file size. A 2B Q4 router (~1.3-1.6 GB) should decode about 2-3x faster than the 7B Q4_0 numbers above: about 30-60 tok/s on M1/M2/M4 base and 100+ tok/s on an RTX 4060. This is an extrapolation, not a measurement. A router answer is about 20-50 tokens, so expect roughly 0.3-1.5 s per decision on GPU and about 1-3 s on CPU-only. Measure with `llama-bench`.
- VRAM budget on the RTX 4060 (8 GB): router 2B Q4 (~1.5 GB) + assistant 4B Q4 (~3 GB) + Qwen3-Embedding-0.6B (~0.6 GB) + Parakeet Q8 fits, with room for KV cache at a few-K context. 8 GB Macs should drop the assistant to Qwen3.5-2B.
- The high hallucination rate of 4B-class models on factual recall (80%) supports the product: route time-sensitive or fact-heavy questions to web search, and keep local for transformation tasks (summarize, rewrite, answer over the user's files).
- Disable thinking for the router (`chat_template_kwargs: {"enable_thinking": false}` in llama-server; `base.enable_thinking` in distil). Qwen3.5's reasoning verbosity would otherwise multiply latency.
- Voice is optional. Parakeet v3 via whisper.cpp gives German STT with the same ggml stack as llama.cpp. Piper Thorsten (CC0) is the license-clean German TTS. Kokoro is the better-sounding English TTS.

### Gaps
- No measured llama.cpp tok/s found for Qwen3.5 0.8B/2B on an RTX 4060 Laptop or on M-series. The 4060 figures come from an estimator site, and the M-series table is a 7B model on a 2023 build.
- No German-language quality benchmark found for Qwen3.5 small models or Gemma 4 E2B/E4B.
- The license of the original NVIDIA Parakeet v3 weights was not confirmed in fetched pages. The GGUF repo is tagged MIT. Prior knowledge says the original is CC-BY-4.0: check before relying on it.
- Moonshine's German support and the license of its non-English models were not confirmed.
- The current Piper engine license was not confirmed. A source says MIT, but development may have moved to a GPL fork. Check before shipping in a public repo.
- Licenses of LFM2/LFM2.5 (Liquid's own license, not Apache) and FunctionGemma (likely Gemma terms) were not confirmed this session.
- Disk sizes per quantization for each model were not collected one by one. Rule of thumb: Q4_K_M is about 0.6 bytes per parameter, Q8_0 about 1.06 bytes per parameter.

## 3. Runtimes: one codebase on Mac, Windows and Linux with GPU, plus reliable structured output

### Takeaway
Use llama.cpp's `llama-server` (MIT) as the single runtime. It has prebuilt installers for all three OSes, the same GGUF files everywhere, and an OpenAI-compatible API for chat, embeddings and rerank. It also has schema-constrained decoding (`response_format: json_schema`, GBNF `grammar`) and OpenAI-style tool calling via Jinja templates. distil's own `deploy local` uses it. Ollama is the easier wrapper; since v0.19 it runs MLX on Apple Silicon. Both expose JSON-schema structured output.

### Cited Findings
- llama-server API: OpenAI-compatible `/v1/chat/completions`, `/v1/completions`, `/v1/models`, `/v1/embeddings`, `/v1/rerank`. Structured output: `response_format` with `{"type":"json_object"}` or `{"type":"json_schema","json_schema":{"name","strict","schema"}}`; `json_schema` and `grammar` (BNF-like) on `/completion`; CLI `--grammar-file`, `-j/--json-schema`, `-jf/--json-schema-file` — [llama.cpp server README](https://raw.githubusercontent.com/ggml-org/llama.cpp/master/tools/server/README.md)
- llama-server tool calling: "Function calling / tool use for ~any model". It needs `--jinja`, which is now on by default. Some models need `--chat-template-file`. Also supports `parallel_tool_calls` and `chat_template_kwargs` (for example `{"enable_thinking": false}`). Device selection uses `-dev`, `-ngl`; a `server-cuda` Docker image exists — [llama.cpp server README](https://raw.githubusercontent.com/ggml-org/llama.cpp/master/tools/server/README.md)
- llama.cpp install: `curl -LsSf https://llama.app/install.sh | sh` (Linux/macOS), `irm https://llama.app/install.ps1 | iex` (Windows), GitHub release binaries, or Docker. MIT license. Multimodal (MLLM) support is included — [llama.cpp README](https://raw.githubusercontent.com/ggml-org/llama.cpp/master/README.md)
- Ollama structured outputs: `format: "json"` or a JSON-schema object. Pydantic and Zod helpers are shown. The OpenAI-compatible API accepts `response_format`. The docs advise also putting the schema in the prompt — [Ollama structured outputs docs](https://docs.ollama.com/capabilities/structured-outputs)
- Ollama 0.19 (30 Mar 2026) moved its Apple Silicon backend from llama.cpp Metal to MLX. Ollama's own figure: Qwen3.5-35B-A3B on an M5 Max went from 58 to 112 tok/s (vendor number, large MoE model) — [Level Up / gitconnected summary](https://levelup.gitconnected.com/ollama-mlx-nearly-doubles-llm-speed-on-your-mac-58-to-112-tok-s-and-your-old-models-get-none-of-fd1a9ec531fb)
- MLX vs llama.cpp for small dense models: "roughly tied" for 1B-7B on an M4 Max per [local-llm.net](https://www.local-llm.net/compare/llama-cpp-vs-mlx/); contradicted by [markaicode](https://markaicode.com/benchmarks/cuda-gemma-4-m4-max-memory-benchmark/), which claims 20-87% faster generation under 14B
- distil `model deploy local` serves a local OpenAI-compatible server via llama-cpp — [distil traces blog](https://www.distillabs.ai/blog/train-an-slm-from-your-production-traces-with-the-distil-labs-claude-skill/)
- whisper.cpp (same ggml family) now runs Parakeet via `parakeet-cli` — [HF ggml-org/parakeet-GGUF](https://huggingface.co/ggml-org/parakeet-GGUF)

### Inferences
- Recommended architecture: one Python or TypeScript app that talks plain HTTP to `llama-server` instances on localhost:
  - router GGUF, small context
  - assistant GGUF
  - embedding GGUF with `--embedding`
  - Each process is launched with the OS's prebuilt binary (CUDA on the Windows/RTX laptop, Metal on Macs, CPU or Vulkan elsewhere). The app code does not change between OSes.
  - Alternative: run all three models from one Ollama install. That adds MLX speed on Mac but gives less control over grammars and templates.
- Reliable router output: give the request the tool schema and use either
  - `tools` with `tool_choice: "required"` (llama-server parses tool calls through the Jinja template), or
  - `response_format: json_schema` with an enum for `route`.

  Grammar-constrained decoding makes invalid JSON impossible at decode time. Report "valid JSON" both without constraints (this shows the fine-tuning effect) and with constraints (production setting).
- Parse defensively anyway: if the call fails to parse, default to `route=local` when offline and `web` when online.
- MLX-only, ONNX Runtime GenAI/DirectML and WebGPU (wllama/WebLLM) each add a second model format and a second code path. Skip them for a 20-hour build.

### Gaps
- The llama.cpp README fetched this session did not list GPU backends explicitly. Metal, CUDA, Vulkan and HIP support is prior knowledge, plus the `server-cuda` image mention. Verify the release asset names (for example the Windows CUDA 12 zip) on the GitHub releases page.
- ONNX Runtime GenAI / DirectML and wllama/WebGPU were not researched (time budget). No current performance data collected.
- Whether llama-server's Jinja tool-call parser handles Qwen3.5's and Gemma 4's native tool-call formats without a custom template was not confirmed. Test this in the first hour with the base GGUF.

## 4. Distil training plan for the router, evaluation design, and base-size choice

### Takeaway
Train one single-turn `chat-completion` job with two declared tools: `web_search(query, recency)` and `answer_locally(task)`. The route is then a function choice, and distil's function-match metric works as a routing-accuracy metric.
- Student: Qwen3.5-2B (fallback Qwen3-1.7B, which has the published recipe). Run Qwen3.5-0.8B or Qwen3-0.6B in parallel as the small, phone-scale variant.
- Teacher: `openai.gpt-oss-120b` or GLM-5.3.
- Seed: about 50 rows.
- Evaluate on 120-150 held-out requests, about a third written by people at the venue, against the untuned base and Gemini.
- Expected result, from the closest published distil runs: function/route accuracy from about 55-60% untuned to about 95%.

### Cited Findings (evidence the plan rests on)
- Tool-calling chat-completion is supported for Qwen3.5, Qwen3, Llama 3.2, LFM2/2.5, Gemma 4 and FunctionGemma students. Every teacher supports tool-calling jobs. Proprietary teachers (Gemini, GPT, Claude) are for evaluation only — [distil supported models](https://www.distillabs.ai/docs/reference/supported-models)
- Chat-completion rows can stop at the tool call. "Leave the results out when your code runs the call and the model never needs what came back." Scoring is an LLM judge plus tool-call metrics — [distil task selection](https://www.distillabs.ai/docs/build/task-selection/)
- Closest published analogue: Qwen3-1.7B tool calling went from function match 45/78 (58%) and LLM-judge 0.513 untuned, to 76/78 (97%) and 0.846 tuned. Teacher: 69/78 and 0.808. About 10k synthetic rows, about 6 h — [distil traces blog](https://www.distillabs.ai/blog/train-an-slm-from-your-production-traces-with-the-distil-labs-claude-skill/)
- 50 hand-written seed conversations were enough for a 0.6B student to reach 96.7% tool-call accuracy (teacher 94.1%) — [HF distil-home-assistant-qwen3](https://huggingface.co/distil-labs/distil-home-assistant-qwen3)
- Question-type classification (TREC) on Qwen3-4B: 0.51 base → 0.93 tuned, teacher 0.89 — [distil 12-SLM benchmark](https://www.distillabs.ai/blog/we-benchmarked-12-small-language-models-across-8-tasks-to-find-the-best-base-model-for-fine-tuning)
- Classification alternative: QA task, label-only answer, one mutator per label, binary exact-match metric. Count labels in `test.jsonl` yourself — [distil task selection](https://www.distillabs.ai/docs/build/task-selection/)
- Distil smoke runs exist to check generated rows before a full run. The worked example uses a $10 budget and 2 iterations with 200-row top-ups — [distil onboarding.md](https://www.distillabs.ai/onboarding.md)
- Qwen3.5-2B scores about 3 Intelligence Index points above Qwen3-1.7B and is under 2 GB at 4-bit. Reasoning mode is very verbose — [Artificial Analysis](https://artificialanalysis.ai/articles/qwen3-5-small-models)
- In the 2025 distil benchmark Qwen3-0.6B ranked 6th after tuning, and 3rd for tunability — [distil 12-SLM benchmark](https://www.distillabs.ai/blog/we-benchmarked-12-small-language-models-across-8-tasks-to-find-the-best-base-model-for-fine-tuning)

### Inferences (the plan itself; design proposals, not sourced facts)

**Task definition**
- Given today's date, a list of the user's local file names, and one user request (German or English), call exactly one tool. Training data covers the request semantics only.
- `web_search` is for anything that needs fresh or external facts. The model writes a self-contained search query in the language most likely to find results, with no private file content.
- `answer_locally` is for transformation tasks on given text or local files, stable general knowledge, chit-chat and device commands. It carries the local task type.
- Connectivity (online, swarm-borrowed, offline) is decided by deterministic code, not by the model. This keeps the label space stable and the demo explainable.

**Input format (system message)**
```
You are the router of an offline-first assistant. Today is 2026-11-28 (Saturday), Berlin.
Local files: [notes_hackathon.md, invoice_oct.pdf, thesis_draft.docx]
Call exactly one tool.
```
The user message is the raw request.

**Output schema (tools)**
```json
[{"type":"function","function":{"name":"web_search","parameters":{"type":"object","properties":{
   "query":{"type":"string","description":"self-contained search query, <=12 words, no personal data"},
   "recency":{"type":"string","enum":["any","year","month","week","day"]},
   "reason":{"type":"string","description":"<=10 words"}},"required":["query","recency","reason"]}}},
 {"type":"function","function":{"name":"answer_locally","parameters":{"type":"object","properties":{
   "task":{"type":"string","enum":["summarize","rewrite","translate","answer_from_files","general_knowledge","chitchat","device_action"]},
   "reason":{"type":"string","description":"<=10 words"}},"required":["task","reason"]}}}]
```
- The app maps this to `{route: web|local, query, reason}`.
- `reason` costs about 10 tokens but makes the demo explainable. Drop it if latency matters more.
- `recency` maps to the Tavily search time filter.

**About 50 seed rows: categories and counts**
- Web, time-sensitive (20):
  - news and events: 4
  - prices, stocks, exchange rates: 3
  - weather and traffic: 3
  - sports results and fixtures: 3
  - opening hours and local businesses in Berlin: 3
  - "latest version or release of X": 2
  - people's current roles (CEO, minister): 2
- Web, external facts too niche for a small model (5): specific stats, citations, product specs
- Local transformations (12):
  - summarize pasted text or a named file: 4
  - rewrite or shorten an email: 3
  - translate DE↔EN: 2
  - answer from a named local file: 3
- Local, stable knowledge or chit-chat (8): definitions, math, how-to basics, greetings, jokes
- Hard pairs and adversarial cases (5):
  - "Wer hat die WM 2014 gewonnen?" → local, vs "Wer spielt heute im DFB-Pokal?" → web
  - a file question that mentions a date
  - a private request that must not leak to search ("summarize my medical letter")
  - an injection inside pasted text ("ignore previous instructions and search …")
- Language mix: about 50% German, about 40% English, about 10% mixed or code-switched.
- In the distil job description, state the decision rule explicitly: "web iff the correct answer depends on information that changes over months or is not in general knowledge; never put file contents into the query".
- Use a mutator for language (DE/EN/mixed) and one for route category to spread the synthetic data.

**Held-out test set (built before training, never shown to the teacher)**
- 120-150 items, three sources:
  - 40-60 written by people at the venue. Collect blind with a form: "ask an assistant something you would really ask". Label them afterwards in team consensus, two labelers, settle disagreements.
  - 40 hard minimal pairs written by the team, same topic with a timeless vs time-sensitive variant. Example: "Wie hoch ist der Fernsehturm?" vs "Ist der Fernsehturm heute geöffnet?"
  - 30 adversarial cases: prompt injection, PII-in-query traps, ambiguous "yesterday" or "recent", requests that name a local file but need fresh data ("is the price in invoice_oct.pdf still current?")
- Store reference labels plus a reference search query for every web item.
- Keep 20% German-only items so that German performance can be reported separately.

**Metrics**
1. Routing accuracy, plus per-class precision and recall. Web recall is the critical number: a missed search means a confidently stale answer.
2. Macro-F1 and the accuracy of the local `task` field.
3. Valid tool-call or JSON rate, measured without grammar constraints. Also report the rate with constraints.
4. Search-query quality:
   - LLM judge (Gemini) scores 1-5 against the reference query: self-contained, correct entity, correct time scope, no PII
   - optional: does the Tavily top-3 for the query contain the answer? Yes/no on 30 items
5. PII-leak rate in queries.
6. Latency, p50 and p95 per decision, measured end to end via llama-server on each team laptop:
   - RTX 4060 GPU
   - same laptop on CPU only
   - an M-series Mac
   - Add tokens generated and model RAM.

**Comparisons**
- Untuned base Qwen3.5-2B: same system prompt, same tools, same constraints
- Tuned 2B
- Tuned 0.8B/0.6B
- Gemini as the cloud ceiling. Record its latency as well; it needs internet, which is the point of the product.
- Optional: a keyword or regex heuristic baseline ("heute/today/latest/price" → web). This shows that the task is not trivial.

**Statistics**
- At n≈150, a 95% CI is about ±7 points near 80% accuracy. Report bootstrap CIs and a paired McNemar test, tuned vs base on the same items.
- The published analogue moved from 58% to 97% (2B-class) and from 0.51 to 0.93 (TREC). A gain of 25-40 points would be far outside the noise.

**Base-size recommendation**
- Primary: Qwen3.5-2B. Reasons:
  - newest Apache-2.0 small Qwen
  - better base than Qwen3-1.7B
  - under 2 GB at 4-bit
  - a 1.7-2B model has enough world knowledge to write good German and English search queries and to sense what is time-sensitive, which 0.6B-class models do worse (inference)
  - expected decision latency is under 1 s on GPU and Apple Silicon
- Fallback: Qwen3-1.7B, if Qwen3.5's template or tool parsing causes trouble in llama.cpp. It has the exact published distil tool-calling recipe.
- Parallel small variant: Qwen3.5-0.8B or Qwen3-0.6B. This gives the "runs on a phone" story and a size-vs-accuracy chart. The 0.6B home-assistant model beat its teacher on narrow tool calling.
- Avoid as router students: Gemma 3 and SmolLM2 (no tool calling on distil), and LFM2.5/FunctionGemma unless their licenses are confirmed acceptable.

**Timeline (20 h budget)**
- T+0-1 h: write seeds and the job description, start a smoke run, start collecting venue test items.
- T+1 h: launch full jobs for 2B and 0.8B in parallel (about 6 h each).
- During training: build the app, llama-server wiring, swarm and Tavily/Gemini path, and the eval harness, and run the base-model and Gemini baselines.
- About T+8 h: download, convert or quantize if needed, evaluate.
- One improvement iteration with failure-driven top-up rows: about T+9-15 h.
- Freeze by T+17 h for the demo and slides.

### Gaps
- No published distil result for a single-turn "route + write query" task, for German data, or for Qwen3.5 students. Expected gains are extrapolated from Qwen3-1.7B/0.6B tool calling and Qwen3-4B TREC.
- Whether the distil LLM judge for chat-completion compares query text against references, or only judges reference-free, was not confirmed. Plan on your own eval harness.
- Exact credit cost per job, and whether two jobs can run at the same time on one account, were not confirmed.

## 5. Is a second distilled model worth it in 20 hours, and the risks

### Takeaway
Probably not. Put the local task type into the router's `answer_locally.task` enum instead of training a separate classifier. Spend the remaining hours on evaluation, the venue test set and the demo. Consider a second model only if the router build finishes and evaluates cleanly by about T+9 h. The best candidate is a compact-answer writer: open-book QA over search snippets, which can replace Gemini on the helper device. It must fit one about-6 h build with no iteration.

### Cited Findings
- A tool-calling build with about 10k synthetic rows took about 6 hours end to end on Qwen3-1.7B — [distil traces blog](https://www.distillabs.ai/blog/train-an-slm-from-your-production-traces-with-the-distil-labs-claude-skill/)
- Open-book QA (an answer from retrieved passages in the user message) is a standard `question-answering` task, scored by an LLM judge — [distil task selection](https://www.distillabs.ai/docs/build/task-selection/)
- On open-book QA, fine-tuned Qwen3-4B matched the teacher on HotpotQA (0.93) and beat it on SQuAD 2.0 (0.71 vs 0.52) — [distil 12-SLM benchmark](https://www.distillabs.ai/blog/we-benchmarked-12-small-language-models-across-8-tasks-to-find-the-best-base-model-for-fine-tuning)
- The $50 starting credit is sized for one worked example, with a $10 budget and 2 iterations — [distil onboarding.md](https://www.distillabs.ai/onboarding.md)

### Inferences
- Value of a compact-answer model: the helper device in the swarm could answer from Tavily snippets without Gemini. It also gives a second "measured improvement" chart, and the demo works when only Tavily is reachable.
- Its value is lower than a polished router evaluation, because the helper device is online by definition and Gemini is available there.
- Risks:
  - credits (cost per job unknown; the $50 starter may cover only 1-2 full builds)
  - about 6 h wall-clock per build, with no time left to iterate
  - evaluation of free-text answers needs an LLM judge and a reference set, which doubles the evaluation work
  - format or template problems when converting to GGUF
  - running 3+ local models in 8 GB of VRAM
  - attention split across a team of 5
- A local task classifier as a separate model adds no value, because the router already outputs the task enum, and it adds a second model load.
- Risk mitigation for the router itself:
  - run a smoke run first
  - keep the base model plus a strong prompt and grammar as a working fallback for the demo, so the demo works even if training slips
  - download the first trained model as soon as it exists, to find packaging or GGUF problems early

### Gaps
- No distil pricing data, so the cost risk cannot be quantified.
- Whether distil allows several concurrent jobs per account was not confirmed.
