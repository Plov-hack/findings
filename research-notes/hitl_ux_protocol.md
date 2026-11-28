# Human-in-the-loop UX and the agent-core/UI event protocol (notch pet widget)

Scope: approval and choice prompts in a tiny notch/floating widget, interrupt rules, and a local event protocol between the agent core and several UIs on several devices. Research date: Sat 28 Nov 2026. Spec versions seen: MCP 2026-07-28 (stateless revision; previous 2025-11-25), A2A 1.0.0 (no release date on page), freedesktop Desktop Notifications 1.3 (18 Aug 2024), Claude Code docs with release markers up to v2.1.328, Cursor 3.23 (Oct 2026), Microsoft toast docs updated 5 Nov 2026.

Labels used in this file: "Cited" means confirmed from a source. "Inference/proposal" means design work built on the cited facts; it is not sourced fact. "(snippet)" means the claim comes from a search-result summary, not a fetched page.

---

## Q1. What existing agent tools and specs do for approvals (incl. notch apps relaying coding-agent prompts)

### Takeaway
All the major tools now share one model. Most actions are pre-classified so they never prompt (rules, sandbox, or a classifier). The rest pause the run with a structured request: tool, arguments, suggested "always" rule. The run resumes on allow, deny or allow-always, and a deny can carry a note back to the model. Specs line up with this model. MCP elicitation uses a restricted flat JSON Schema and returns accept/decline/cancel. A2A has two interrupted task states, input-required and auth-required. Third-party notch apps already relay Claude Code prompts. They block a `PermissionRequest` hook and talk to the app over a local socket.

### Cited Findings

**Claude Code: permission dialog, modes, rules**
- Manual mode prompt for a Bash command shows a description, the exact command, "This command requires approval", then "Do you want to proceed?" with options: Yes; "Yes, and don't ask again for: npm test *"; "Yes, and switch to auto mode"; No. Footer keys: Esc to cancel, Tab to amend. — [Claude Code permissions](https://code.claude.com/docs/en/permissions)
- "Don't ask again" for Bash/WebFetch is saved permanently to `.claude/settings.local.json` at the repo root. File-modification approvals last only until the session ends. — [Claude Code permissions](https://code.claude.com/docs/en/permissions)
- Claude Code offers "don't ask again" or session-wide options "only when the prompt can show you everything they would allow". Otherwise it offers only a one-time approval. — [Claude Code permissions](https://code.claude.com/docs/en/permissions)
- The user can attach a comment on Yes or No (Tab opens a field). On No, the comment goes to Claude as the denial reason and Claude keeps working. No without a comment stops the turn. — [Claude Code permissions](https://code.claude.com/docs/en/permissions)
- Rules are evaluated deny, then ask, then allow. The first match wins, and specificity does not change the order. An allow rule cannot carve an exception out of a deny rule. — [Claude Code permissions](https://code.claude.com/docs/en/permissions)
- Default approval needs per tool type: read-only tools need no approval inside the working directories. Bash needs approval except for a built-in read-only set. File edits, WebFetch (except preapproved doc domains) and WebSearch need approval. — [Claude Code permissions](https://code.claude.com/docs/en/permissions)
- Modes: `default` (labeled Manual), `acceptEdits`, `plan`, `auto` (a background classifier checks actions), `dontAsk` (auto-denies anything that would prompt), `bypassPermissions`. There is also `permissions.denyInsteadOfPrompting`, so unattended sessions deny instead of waiting. — [Claude Code permissions](https://code.claude.com/docs/en/permissions)

**Claude Code: hooks (the relay surface notch apps use)**
- There are 34 hook events, including `PreToolUse`, `PermissionRequest`, `PermissionDenied`, `Notification`, `Elicitation` and `ElicitationResult`. — [Claude Code hooks](https://code.claude.com/docs/en/hooks)
- PreToolUse `hookSpecificOutput.permissionDecision` takes `allow`, `deny`, `ask` or `defer`. `defer` ends the turn so the tool can resume later, and needs `-p`. `updatedInput` replaces the whole input. When hooks disagree, precedence is deny > defer > ask > allow. Deny/ask rules are still evaluated whatever the hook returns. — [Claude Code hooks](https://code.claude.com/docs/en/hooks)
- PermissionRequest input carries `tool_name`, `tool_input` and optional `permission_suggestions`. The output is `hookSpecificOutput.decision`, with `behavior` set to `allow` or `deny`. Allow can add `updatedInput` and `updatedPermissions` (e.g. `addRules`, `setMode`) with a destination of `session`, `localSettings`, `projectSettings` or `userSettings`. Deny can add `message` and `interrupt`. Example:
  `{"hookSpecificOutput":{"hookEventName":"PermissionRequest","decision":{"behavior":"allow","updatedInput":{"command":"npm run lint"}}}}` — [Claude Code hooks](https://code.claude.com/docs/en/hooks)
- Notification matcher values: `permission_prompt`, `idle_prompt`, `elicitation_dialog`, `elicitation_url_dialog`, `elicitation_complete`, `elicitation_response`, `agent_needs_input`, `agent_completed`, `auth_success`, quota events and others. A `permission_prompt` notification fires after the prompt has waited about 6 seconds. Notification is side-effect only, with no decision control. — [Claude Code hooks](https://code.claude.com/docs/en/hooks)
- For calls that reach a `--permission-prompt-tool` or SDK `canUseTool` host, PermissionRequest hooks run alongside the host, and "whichever decides first applies". — [Claude Code hooks](https://code.claude.com/docs/en/hooks)
- Default hook timeouts: `command`, `http` and `mcp_tool` hooks 600 s; `prompt` 30 s; `agent` 60 s. — [Claude Code hooks](https://code.claude.com/docs/en/hooks)
- Elicitation hooks return `action` (`accept`, `decline` or `cancel`) and `content`. Exit code 2 on `Elicitation` declines and no dialog appears. — [Claude Code hooks](https://code.claude.com/docs/en/hooks)

**Claude Agent SDK (Anthropic): `canUseTool` and `AskUserQuestion`**
- `canUseTool(toolName, input, {signal, suggestions})` returns `{behavior:"allow", updatedInput, updatedPermissions?}` or `{behavior:"deny", message}`. The callback "can stay pending indefinitely". For long waits, a PreToolUse `defer` lets the process exit and resume later. — [Agent SDK: approvals and user input](https://code.claude.com/docs/en/agent-sdk/user-input)
- The documented response patterns are: approve, approve with changes, approve and remember (echo a suggestion with destination `localSettings`), reject, suggest an alternative (deny with guidance), and redirect entirely. — [Agent SDK: approvals and user input](https://code.claude.com/docs/en/agent-sdk/user-input)
- `AskUserQuestion` sends 1-4 questions per call. Each has `question`, `header` (max 12 chars), 2-4 `options` with `label` + `description`, `multiSelect`, and an optional `preview` (markdown or html). The answers map is keyed by question text to the selected label(s). For free text, add an "Other" choice and put the typed text (not the word "Other") in the answer. There is also an optional top-level freeform `response`. — [Agent SDK: approvals and user input](https://code.claude.com/docs/en/agent-sdk/user-input)

**Claude Code auto mode (approval-fatigue evidence)**
- Published 25 Mar 2026: users accept 93% of manual prompts, which leads to "approval fatigue, where people stop paying close attention to what they're approving". — [Anthropic engineering: auto mode](https://www.anthropic.com/engineering/claude-code-auto-mode)
- Three tiers: (1) allowlist/read-only pass; (2) in-project file edits allowed without a classifier, because version control can review them; (3) a classifier for shell, web fetch, external tools, subagents and out-of-project files. Block categories: destroy/exfiltrate, degrade security posture, cross trust boundaries, bypass review/affect others. — [Anthropic engineering: auto mode](https://www.anthropic.com/engineering/claude-code-auto-mode)
- A blocked action returns to the model as a tool result. After 3 consecutive denials or 20 total in a session, the agent stops and escalates to the human. Full-pipeline false-positive rate is 0.4%, and false-negative rate on real overeager actions is 17%. The post says auto mode is not a replacement for careful human review on high-stakes infrastructure. — [Anthropic engineering: auto mode](https://www.anthropic.com/engineering/claude-code-auto-mode)
- (snippet) Auto mode became the default for new Pro/Max/Team sessions from 14 Aug 2026. That post cites a 97% prompt-approval rate. — [Claude blog: auto mode default](https://claude.com/blog/auto-mode-default-in-claude-code)

**OpenAI Codex CLI**
- `approval_policy`: `on-request` (default with `workspace-write`; asks for actions outside the sandbox), `never`, and `granular` (keeps selected categories interactive and auto-rejects the rest). `untrusted` is retired and can prevent startup. — [Codex approvals & security](https://learn.chatgpt.com/docs/agent-approvals-security)
- `sandbox_mode`: `read-only`, `workspace-write` (network off by default), `danger-full-access`. Presets: Auto = workspace-write + on-request; `--yolo` bypasses both. — [Codex approvals & security](https://learn.chatgpt.com/docs/agent-approvals-security)
- `approvals_reviewer = "auto_review"` sends eligible approvals to a reviewer agent. It checks for exfiltration, credential probing, persistent security weakening and destructive actions. Failures fail closed, and timeouts block the action. — [Codex approvals & security](https://learn.chatgpt.com/docs/agent-approvals-security)

**Cursor**
- Run modes: Auto-review is the recommended default since 3.6 (29 May 2026). In it, allowlisted calls run, other shell runs in the sandbox, and the rest goes to a classifier. Allowlist mode; Run Everything mode. "Ask Every Time" was deprecated in 3.5 (22 May 2026). The classifier "is not a security boundary". — [Cursor run modes](https://cursor.com/docs/agent/security/run-modes)
- Separate protections still require approval in auto modes: Browser Protection, File-Deletion Protection (including `rm`), and External-File Protection. — [Cursor run modes](https://cursor.com/docs/agent/security/run-modes)
- (snippet; user forum reports) Allowlist matching is per command in a chained line, which causes surprise prompts. — [Cursor forum](https://forum.cursor.com/t/command-allowlist-never-sticks-because-a-later-command-must-be-a-complete-match-of-a-prior-one/173017)

**OpenAI Agents SDK**
- `needs_approval=True` or an async predicate (it fails closed on malformed args) marks a tool. The run pauses with `result.interruptions` (`ToolApprovalItem`). You call `state.approve(item)` / `state.reject(item, rejection_message=...)`, optionally with `always_approve=True` / `always_reject=True`, then resume via `Runner.run(agent, state)`. — [OpenAI Agents SDK HITL](https://openai.github.io/openai-agents-python/human_in_the_loop/)
- State can be serialized (`to_json`/`from_json`) for long pauses, but "the SDK does not authenticate it". Approval "does not guarantee exactly-once execution", so use idempotency keys for consequential actions. Validate decisions against server-stored interruptions, not client-supplied data. — [OpenAI Agents SDK HITL](https://openai.github.io/openai-agents-python/human_in_the_loop/)

**LangGraph**
- `interrupt(payload)` pauses with a checkpointer + `thread_id`. You resume with `Command(resume=value)`. On resume the node restarts from the beginning, so side effects before `interrupt()` must be idempotent. Several parallel interrupts are resumed with a map from interrupt id to value. — [LangGraph interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts)

**MCP elicitation (spec revision 2026-07-28)**
- The revision is stateless (no sessions/initialize). A server requests input by returning an `InputRequiredResult` containing `elicitation/create`. The client answers in `inputResponses` on the retried request. Modes are `form` and `url`. — [MCP 2026-07-28 elicitation](https://modelcontextprotocol.io/specification/2026-07-28/client/elicitation); (snippet) [MCP changelog](https://modelcontextprotocol.io/specification/2026-07-28/changelog)
- Form schemas are flat objects with primitive properties only: string (formats `email`, `uri`, `date`, `date-time`), number/integer, boolean, single-select enum (`enum`, or `oneOf` with `const`+`title`), and multi-select (array with `items.enum` or `items.anyOf`). Defaults are allowed and clients SHOULD pre-populate them. — [MCP 2026-07-28 elicitation](https://modelcontextprotocol.io/specification/2026-07-28/client/elicitation)
- There are three response actions: `accept` (with `content`), `decline` (explicit no), and `cancel` (dismissed, Escape, clicked outside). — [MCP 2026-07-28 elicitation](https://modelcontextprotocol.io/specification/2026-07-28/client/elicitation)
- Servers MUST NOT use form mode for passwords, API keys, tokens or payment credentials; those MUST use URL mode. Clients MUST show which server is asking and offer clear decline/cancel. In form mode they must allow review/edit before sending. In URL mode they must show the full URL/host and get consent before navigating, and never pre-fetch. — [MCP 2026-07-28 elicitation](https://modelcontextprotocol.io/specification/2026-07-28/client/elicitation)

**A2A protocol (v1.0.0)**
- TaskState values: `TASK_STATE_SUBMITTED`, `WORKING`, `INPUT_REQUIRED`, `AUTH_REQUIRED`, `COMPLETED`, `FAILED`, `CANCELED`, `REJECTED` (plus `UNSPECIFIED`). INPUT_REQUIRED and AUTH_REQUIRED are "interrupted" states, and the terminal states reject new messages. JSON examples use the ProtoJSON names, e.g. `"TASK_STATE_INPUT_REQUIRED"`. — [A2A spec](https://a2a-protocol.org/latest/specification/)
- The client resumes "by sending a new message with the same taskId and contextId". For AUTH_REQUIRED, the agent explains what it needs in a TaskStatus message and receives credentials out-of-band unless an in-band method was negotiated. If sent in-band, credentials should be bound to the originating agent and encrypted if sensitive. — [A2A spec](https://a2a-protocol.org/latest/specification/)
- Push webhooks are at-least-once and carry an `Authorization` header. The client must process them idempotently and validate the task ID. Timeout is 10-30 s. — [A2A spec](https://a2a-protocol.org/latest/specification/)

**Notch/menubar apps that relay coding-agent approvals**
- Vibe Notch (formerly Claude Island; Apache-2.0; ~2.5k stars; macOS 15.6+) installs hooks into `~/.claude/hooks/` on first launch and talks to the app over a Unix socket. When Claude needs permission, "the notch expands with approve/deny buttons". It also does multi-session monitoring and chat history. The README does not document socket path or timeout behavior. — [Vibe Notch](https://github.com/farouqaldori/vibe-notch)
- ClaudeNotch shows permission prompts in the notch, where you read the diff and respond with one key. Setup asks for Accessibility/input permissions and hooks into Claude Code. — [ClaudeNotch](https://rawsun007.github.io/claude-notch/)
- (snippet) Bnot: diff previews plus approve / deny / allow-always. Terminal tab jumping needs Accessibility. — [Bnot](https://awesome.ecosyste.ms/projects/github.com%2Fababol%2Fbnot)
- (snippet) AgentPeek adds "Always Allow" and writes the rule back into Claude Code's permission settings. Coucou does Allow/Deny on macOS and Windows. Notchi reacts to Claude Code/Codex activity, and approval support is unclear. — [AgentPeek](https://www.producthunt.com/posts/agentpeek-2); [Coucou](https://alphasignal.ai/repo/coucou-puts-claude-code-agent-approvals-inside-your-mac-s-notch); [Notchi](https://github.com/sk-ruban/notchi)

### Inferences
- The notch-relay pattern works in general. The agent blocks on a hook or callback (up to 600 s by default in Claude Code). A side process forwards a structured request over a local socket, and the first decision returned wins. This is exactly our core-to-widget topology. Our core plays the role of the hook host, and the widget plays the notch app.
- Converged option set to copy: allow once / allow always for a shown scope / deny with optional note. "Always" is offered only when the scope can be shown exactly (Claude Code rule), and never for destructive file deletion (Cursor's separate deletion protection).
- Reuse the MCP elicitation form subset as the `choice_request` schema. Reuse A2A's state vocabulary for `task_progress`. Then MCP-server elicitations and A2A-style tasks map onto the widget with no translation layer.
- The OpenAI SDK and LangGraph warnings ("not exactly-once", "node restarts") mean our core must attach an idempotency key to every side-effecting action it executes after approval.

### Gaps
- Windsurf (Cascade/Turbo mode) approval behavior: no sources found in this pass.
- How Vibe Notch, ClaudeNotch and Bnot block, time out and fall back to the terminal is not documented in their READMEs; it would need reading their hook scripts.
- Claude Code `Notification` hook input field names (`message`, `title`, `notification_type`) were not in the fetched excerpt.
- A2A 1.0.0 release date: not stated on the spec page.

---

## Q2. Permission card design for a widget a few hundred pixels wide

### Takeaway
Friction should scale with risk. Most actions should never reach the card. The card shows exactly what will happen (command, diff, recipient, amount), states the consequence in one line, and offers at most three buttons plus keyboard shortcuts. Risky tiers default to deny on timeout and never offer "always". Batching, prompt rate caps and an audit log keep the user from rubber-stamping.

### Cited Findings
- Prompt fatigue is real: 93% of Claude Code prompts are accepted. Anthropic's answer is to pre-classify, not to ask more. — [Anthropic engineering: auto mode](https://www.anthropic.com/engineering/claude-code-auto-mode)
- Practitioners describe "clicking through familiar prompts, and sometimes skipping review when under time pressure". The authors read repeated approval as possibly habit or fatigue rather than trust. — [arXiv 2610.06047](https://arxiv.org/pdf/2610.06047) (snippet)
- Excessive, uninformative prompts drive users to "always allow"/YOLO mode. — [arXiv 2604.13536](https://arxiv.org/pdf/2604.13536) (snippet)
- Proposed remedy: decide in advance what an agent may do without approval, and reserve human attention for judgment calls. — [BankInfoSecurity on HF/Data & Society paper](https://www.bankinfosecurity.com/ai-agents-make-human-oversight-less-reliable-a-32768) (snippet)
- Attackers can flood reviewers with rapid, low-risk requests to hide a high-risk one (commentary, citing a Mar 2026 threat-detection entry and May 2026 Gartner guidance). — [WorkOS: approval fatigue](https://workos.com/blog/approval-fatigue-agent-governance) (snippet; secondary)
- Claude Code key conventions: Esc cancels, Tab amends or adds a note, and a numbered or arrowed option list. — [Claude Code permissions](https://code.claude.com/docs/en/permissions)
- `updatedInput` combined with `ask` lets a host show a modified input to the user before running it. — [Claude Code hooks](https://code.claude.com/docs/en/hooks)
- Approve-with-changes, suggest-alternative and redirect are first-class response patterns. — [Agent SDK: approvals and user input](https://code.claude.com/docs/en/agent-sdk/user-input)
- After 3 consecutive or 20 total denials, auto mode stops and escalates. — [Anthropic engineering: auto mode](https://www.anthropic.com/engineering/claude-code-auto-mode)

### Inferences (design proposal)

**Risk tiers (decide in the core; the widget only renders them)**

| Tier | Examples in this product | Ask? | "Always" offered? | Timeout default | Extra friction |
|---|---|---|---|---|---|
| T0 Read-only / local compute | Answer with local model, read files in allowed folders, router decision itself | Never; show as live activity only | n/a | n/a | none |
| T1 Reversible, local | Create/edit files in workspace, move to Trash, queue a request | Once per task scope | Yes: "for this task" or "in this folder" | Hold: the task stays paused, keeps waiting, badge shown. Never auto-allow. | none |
| T2 Leaves device, own resources, non-personal | Web search over own connection, fetch a URL | Configurable; default ask once per session | Yes: "web search this session" | Deny, then fall back to local answer | none |
| T3 Irreversible / arbitrary execution | `rm` without Trash, overwrite without backup, any shell command not on allowlist, install packages | Every time | Only for exact, displayable non-destructive commands (e.g. `npm test`); never for deletes | Deny | Default focus on Deny; Enter does not approve |
| T4 Spends money, sends data to a person, or uses another person's device | Send email/SMS/message, spend API credits, Vonage SMS fallback (costs per message), borrow Anna's connection | Every time | No (except a per-person, per-day grant for connection sharing, given by the owner) | Deny | Hold-to-confirm (~0.8 s), or OS auth / Vonage Verify above a threshold; no approving from lock screen |

**Card anatomy (expanded island ~340-380 pt wide, 1-4 content rows)**
1. Header row: pet glyph (mood shows tier: calm for T1, alert for T3/T4), verb-first title ("Run command?", "Send email?"), and a risk chip with a plain-language consequence ("Can't undo", "Costs money", "Leaves your device", "Uses Anna's data").
2. Preview block: exact payload in monospace. Command plus cwd; diff stat plus first hunk; recipient plus subject plus first body line; amount plus budget left; peer name plus data estimate. Truncate at 3 lines with "Show all (Space)". Never truncate the recipient, amount or destructive flags (`-rf`, `--force`).
3. Why line (≤ 1 line): the agent's stated reason, labelled as the agent's words.
4. Buttons (max 3): primary safe action, primary risky action, secondary. The "always" scope sits behind a disclosure that shows the exact rule text ("Always allow `npm test *` in ~/Projects/pet").
5. Footer microcopy: the timeout outcome ("No answer in 2 min = Don't run"). No countdown pressure until the last 10 s.

**Keyboard (global hotkey focuses the island)**
- Cmd+Enter (Windows/Linux: Ctrl+Enter): allow once. Disabled for T3/T4 until the preview has been visible for 1 s; prevents reflex approval.
- Cmd+Option+Enter: allow with the shown scope (only when offered).
- Esc: deny. In choice cards Esc = cancel, to keep MCP's decline/cancel distinction.
- Tab: add a note (deny + note = "tell the agent what to do instead").
- Space: expand the preview. 1-4: pick options. Cmd+Z within 5 s: undo, for T1 actions with real undo.

**Timeouts and safe defaults**
- The core owns expiry (`expires_at`). The widget only displays it. On expiry the core resolves T1 as "hold" (stays queued) and T2-T4 as "deny". It then broadcasts the resolution and writes an audit entry.
- Suggested durations: T1 no expiry (pause); T2 2 min; T3 2 min; T4 5 min (the user may need to check something). Connection-share requests to another person: 60 s on the owner's side.

**Batching**
- Merge same-tier, same-kind requests from the same task within a 1.5 s window into one card ("Move 14 files to Trash", expandable list). Never merge across tiers or across recipients. One approval covers only the listed items (hash of the list).
- Queue at most 3 visible pending cards. Further ones collapse into "+N waiting". If more than 5 prompts arrive in 2 min, the pet stops the task and offers "Make a rule?" or "Pause agent". This mirrors auto mode's escalate-after-denials rule and defends against prompt flooding.

**Anti-rubber-stamping**
- Ask less: T0 is silent, and T1 is granted per task scope.
- Vary visual weight by tier, so a T4 card never looks like a T1 card.
- Require a deliberate gesture for T4 (hold), with no default focus on the risky button.
- Show what changed since last time ("First email to this address", "New domain").
- Track approval rate per tier locally. If >95% of T1 prompts in a scope are approved, suggest a scoped rule instead of asking again.

**Audit log**
- Append-only JSONL in the core, one line per resolution: `ts, request_id, task_id, tier, action.kind, preview_hash/args_hash, decision, scope, decided_by_device, via (widget|os_notification|timeout|rule), note`. Chain entries with `prev_hash`, so tampering shows.
- The widget's "Recent" list shows the last 20 entries and lets the user revoke standing rules.

### Gaps
- No primary UX study gives numeric guidance on optimal timeout lengths or hold-to-confirm durations; the values above are proposals.
- No sourced pixel dimensions for the MacBook notch "island"; sizes above are design estimates.

---

## Q3. Multiple-choice / clarification questions

### Takeaway
Use the converged shape. A short header, one question, 2-4 options each with a one-line description, one option marked recommended, and an "Other" free-text escape. Decline (explicit no) and cancel (dismissed) are kept apart. Answers are sent back keyed and validated against a flat schema.

### Cited Findings
- AskUserQuestion constraints: 1-4 questions per call, 2-4 options each, `header` ≤ 12 chars, optional `multiSelect`, optional per-option `preview`. For free text, append an "Other" choice and return the typed text as the answer. — [Agent SDK: approvals and user input](https://code.claude.com/docs/en/agent-sdk/user-input)
- MCP form schemas support titled single-select (`oneOf` const/title), multi-select with `minItems`/`maxItems`, and `default` values. Clients SHOULD pre-populate defaults and SHOULD validate responses against the schema. — [MCP 2026-07-28 elicitation](https://modelcontextprotocol.io/specification/2026-07-28/client/elicitation)
- MCP action semantics: decline means the user explicitly said no, so offer alternatives; cancel means dismissed, so prompt again later. — [MCP 2026-07-28 elicitation](https://modelcontextprotocol.io/specification/2026-07-28/client/elicitation)
- Forms must not ask for secrets, and form fields SHOULD NOT contain clickable URLs. — [MCP 2026-07-28 elicitation](https://modelcontextprotocol.io/specification/2026-07-28/client/elicitation)
- LangGraph: call `interrupt()` once per node invocation for validation loops, and avoid `while True` around it. Invalid input should loop via state, not re-prompt inline. — [LangGraph interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts)

### Inferences (design proposal)
- Card: header chip (≤12 chars, e.g. "Recipient"), question (≤ 2 lines), options as a vertical list with number keys. The recommended option sits first with a "Recommended" tag and is pre-selected but not auto-submitted. "Other..." is last and opens an inline text field. Esc = cancel; a "Skip" button = decline.
- Only one question per widget card. If the agent sends 2-4, page them ("1 of 3") rather than shrinking text.
- Timeout for choice cards: keep waiting (the task stays `input_required`). Exception: if the agent declares the recommended option reversible and safe, the card says "No answer in 2 min = I'll use Recommended", and the core resolves to it.
- Never use a choice card to collect an OTP or password. The Vonage Verify code entry is a dedicated `verify` flow that goes to the core's verify module and never into model context (MCP's no-secrets-in-forms rule).

### Gaps
- No controlled study found on the optimal number of options, or on defaults causing anchoring in agent clarification prompts.

---

## Q4. Notification and interrupt design (widget + OS fallbacks)

### Takeaway
Use four levels. Interrupt (expand and chime) only when the agent is blocked on the user. A live indicator for ongoing work and routing state ("Searching via Anna's phone", "Queued, waiting for signal"). A silent badge for finished or ambient events. Log-only for T0. When the widget is not visible or the user is away, fall back to native notifications: macOS `interruptionLevel`, Windows toasts (up to 5 buttons, reminder scenario stays on screen), Linux freedesktop actions. Always respect Focus/DND.

### Cited Findings
- Claude Code fires its `permission_prompt` notification only after the prompt has waited ~6 s, so the in-app prompt comes first and the external nudge second. — [Claude Code hooks](https://code.claude.com/docs/en/hooks)
- macOS `UNNotificationInterruptionLevel` (macOS 12+): `passive` (list only, no light or sound); `active` (default); `timeSensitive` ("breaks through system notification controls"); `critical` (bypasses mute). `filterCriteria` is evaluated against the current Focus. — [Apple: UNNotificationInterruptionLevel](https://developer.apple.com/documentation/usernotifications/unnotificationinterruptionlevel)
- macOS actionable notifications: `UNNotificationAction` (options `.foreground`, `.destructive`, `.authenticationRequired`), `UNTextInputNotificationAction`, `UNNotificationCategory` with `.customDismissAction`, handled in `userNotificationCenter(_:didReceive:withCompletionHandler:)` via `actionIdentifier`. NOTE: Apple's page body was not retrievable; these API names come from the fetch tool's general knowledge and must be verified. — [Apple: Declaring actionable notification types](https://developer.apple.com/documentation/usernotifications/declaring-your-actionable-notification-types)
- Windows toasts: up to 5 buttons (context-menu items count toward the limit). Text box and selection (combo box) inputs. Button styles `Success`/`Critical` (Windows 11). Progress bar with data binding. Headers for grouping. — [Microsoft: App notification content](https://learn.microsoft.com/en-us/windows/apps/develop/notifications/app-notifications/app-notifications-content)
- Windows scenarios: Reminder/Alarm stay on screen until dismissed and need at least one button. Urgent ("important notifications") breaks through Focus Assist, needs user control, and needs Insider build 22546+ per doc. For Windows App SDK apps, a button click always launches the app in the foreground; background activation is explicit only for UWP. — [Microsoft: App notification content](https://learn.microsoft.com/en-us/windows/apps/develop/notifications/app-notifications/app-notifications-content)
- Windows guidance: suppress non-urgent notifications straight into Notification Center. Detect Focus Sessions via `FocusSessionManager`. Remove stale notifications once the user has seen the content elsewhere, including on other devices. — [Microsoft: Notifications design basics](https://learn.microsoft.com/en-us/windows/apps/develop/notifications/app-notifications/app-notifications-ux-guidance)
- Linux (freedesktop Notifications 1.3): `Notify(app_name, replaces_id, app_icon, summary, body, actions, hints, expire_timeout)`. `actions` is a flat list of alternating id/label pairs. `replaces_id` updates in place, which is useful for live progress. Signals: `ActionInvoked(id, action_key)`, optional `ActivationToken`, `NotificationClosed` (1 expired, 2 dismissed, 3 closed by call, 4 undefined). Check the `"actions"` capability via `GetCapabilities`. Clients "should not assume" servers emit `ActionInvoked`. — [freedesktop protocol](https://specifications.freedesktop.org/notification/latest/protocol.html); [freedesktop spec index v1.3](https://specifications.freedesktop.org/notification/latest/)

### Inferences (design proposal)

**Interrupt matrix**

| Level | Widget behavior | When | Examples (copy) |
|---|---|---|---|
| Interrupt | Island expands, short chime/haptic, pet looks at user | Agent blocked on user: permission T1-T4, choice, or a failure needing action | "Send email to Lena?" / "Which Anna?" |
| Live | Compact pill, animated, no sound; updates in place | Ongoing task or route state | "Thinking locally...", "Searching via Anna's phone", "Queued, waiting for signal (3)", "Sending by SMS..." |
| Badge | Dot or count on the pet, no expansion | Result ready while user is elsewhere; peer joined/left; connectivity changed but nothing blocked; auto-allowed T1/T2 | "Answer ready", "Anna's phone nearby" |
| Log only | Nothing on screen; in Recent/Audit | T0 actions, router decisions | n/a |

**Grouping:** group by `task_id`, and collapse consecutive progress events into one live pill. Group peer/connectivity events into one "Network" thread. When a task completes, replace its live pill with one badge.

**Focus/DND:**
- Respect OS DND. Interrupts become badges, except T3/T4 permissions for a task the user started in the last 10 min. Those may use macOS `timeSensitive`, or a Windows Reminder scenario so the toast stays on screen.
- Never use `critical` or Urgent: they need an entitlement or a user opt-in, and are not warranted.
- A "Quiet pet" mode inside the app: everything except T3/T4 goes to badge.

**OS-notification fallback (widget hidden, fullscreen app, or another device active):**
- Escalate to an OS notification if the widget has not been seen within 6 s on the primary device (mirrors Claude Code's ~6 s), or immediately if the widget is not visible.
- T1-T3 actions: "Allow once" and "Don't run". On macOS, mark Allow `.authenticationRequired` for T3. On Windows, use `Success`/`Critical` styles.
- T4: only "Review" (opens the widget) and "Deny". Never offer "Allow always" in an OS notification.
- Linux: fall back to a "default" click-to-open whenever the `actions` capability is missing.
- Once resolved anywhere, withdraw the OS notification on all devices (Microsoft's stale-notification guidance).

### Gaps
- Linux urgency hint values and the `default` action key were not in the fetched excerpt.
- The macOS `threadIdentifier` grouping API and the max visible action count were not verified from the primary source.
- How macOS Focus treats `critical` vs `timeSensitive` is not stated on the fetched Apple page.

---

## Q5. Technical event protocol (agent core and multiple UIs on multiple devices) incl. security

### Takeaway
Use JSON-RPC 2.0 over a WebSocket. Core-to-UI events are JSON-RPC notifications. UI-to-core answers are JSON-RPC requests with ids, so the core can ack or reject them. Every pending request has a stable `request_id`, an absolute `expires_at`, an `args_hash` binding the approval to the exact preview, and first-valid-response-wins semantics, with a broadcast so other devices dismiss their cards. For security: bind to 127.0.0.1 with a file-permission-protected token and Host/Origin checks against DNS rebinding. Allow LAN access only after QR pairing, with per-device keys. HMAC-sign permission responses. This is buildable in about 4 hours.

### Cited Findings
- DNS rebinding lets a web page reach services on localhost. Browser DNS caching defenses are "far from perfect". — [GitHub blog: DNS rebinding](https://github.blog/security/application-security/dns-rebinding-attacks-explained-the-lookup-is-coming-from-inside-the-house/)
- Validating Origin against an allowlist alongside Host header validation protects local MCP servers against DNS rebinding and CSRF. Non-browser clients do not send Origin. — [MCP TS SDK originValidation](https://ts.sdk.modelcontextprotocol.io/v2/api/@modelcontextprotocol/server/server/middleware/originValidation.html) (snippet)
- An Origin check runs only when the header is present, so it does not authenticate non-browser clients. — [NATS: browsers and origins](https://docs.nats.io/learn/websocket/browsers-and-origins) (snippet)
- `Request.Host` is client-controlled, so a same-host check alone does not stop rebinding. — [Aspire WebSocketOriginValidator](https://source.dot.net/Aspire.Dashboard/Model/WebSocketOriginValidator.cs.html) (snippet)
- An IP-literal Host header is safe to allow because DNS is not consulted. — [Local server security notes](https://luke-snaw.github.io/notes/sl2dzl3wdgdjg0vtjt45zcq) (snippet)
- A malicious page opening WebSocket/HTTP to a local service on 127.0.0.1 was reported in a recent Firefox bug. — [Mozilla bug 2036475](https://bugzilla.mozilla.org/show_bug.cgi?id=2036475) (snippet)
- macOS 15+ has Local Network privacy. Apps get listed after first attempting local network access. All Bonjour operations need local network access, and browsing/registering services needs Info.plist entries. — [Apple TN3179](https://developer.apple.com/documentation/technotes/tn3179-understanding-local-network-privacy) (snippet); [Eclectic Light](https://eclecticlight.co/2026/01/14/how-local-network-privacy-could-affect-you/) (snippet)
- Presence: `GetLastInputInfo` gives session-specific last-input tick (Windows). On macOS, `CGEventSourceSecondsSinceLastEventType(kCGEventSourceStateCombinedSessionState, kCGAnyInputEventType)` is used by Chromium for idle time. Idle is not the same as absent: users can sit without input. — [Microsoft: GetLastInputInfo](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-getlastinputinfo); [Chromium idle_mac.mm](https://chromium.googlesource.com/chromium/src/+/d4afc97b7/ui/base/idle/idle_mac.mm); [Apple forum](https://developer.apple.com/forums/thread/25509)
- Existing notch relays use a local Unix socket between hook and app. — [Vibe Notch](https://github.com/farouqaldori/vibe-notch)
- A2A push webhooks: at-least-once, so the receiver processes idempotently. — [A2A spec](https://a2a-protocol.org/latest/specification/)
- Serialized agent state is unauthenticated, and approvals are not exactly-once; validate decisions server-side against stored interruptions. — [OpenAI Agents SDK HITL](https://openai.github.io/openai-agents-python/human_in_the_loop/)
- JSON-RPC 2.0 basics (requests carry `id`; notifications omit `id` and get no response; reserved error codes -32700, -32600..-32603; implementation-defined server errors -32000..-32099). — [JSON-RPC 2.0 spec](https://www.jsonrpc.org/specification) (not re-fetched in this pass; standard reference)

### Inferences (protocol proposal "NPP/0.1", notch pet protocol)

**Topology**
- One **core** per user (laptop) owns tasks, pending requests, expiry timers, rules, presence table and the audit log.
- Several **UIs** connect: notch widget on the Mac, tray widget on Windows/Linux, and a phone UI.
- Same device: `ws://127.0.0.1:<random port>`. Other devices: LAN `ws(s)://<core-ip>:<port>`, enabled only after pairing.
- Swarm peers (Anna's phone as internet relay) are a separate peer protocol. They appear in this UI protocol only as `peer_joined`/`connectivity_changed` events and as the owner-side permission card on Anna's own UI.

**Envelope**
- Core to UI: JSON-RPC notification, `{"jsonrpc":"2.0","method":"<event_type>","params":{<header>, "data":{...}}}`
- UI to core: JSON-RPC request with `id`. The core replies `result` or `error`.
- Header fields in every core event: `v` ("npp/0.1"), `event_id` (ULID; UIs dedupe on it), `seq` (core-wide monotonic integer, used for resync), `ts` (RFC 3339 UTC), `task_id` (optional).

**Methods**

| Direction | Method | Kind | Purpose |
|---|---|---|---|
| UI to core | `hello` | request | Auth (device_id + token or HMAC proof) plus `last_seq`; result returns `pending[]` snapshot and `current_seq` |
| UI to core | `presence` | request (or notification) | `{last_input_ms_ago, widget_visible, screen_locked, focus_mode}` every 5 s and on change |
| UI to core | `permission_response` | request | Decision on a permission request (signed) |
| UI to core | `choice_response` | request | Answer to a choice request (accept/decline/cancel + content) |
| UI to core | `sync` | request | Replay events with `seq > since` from a ring buffer (keep the last 500) |
| UI to core | `task.cancel` | request | User cancels a task |
| Core to UI | `state_changed` | notification | Global agent/pet state and pending count |
| Core to UI | `notification` | notification | Level `interrupt|live|badge|silent`, title, body, group |
| Core to UI | `permission_request` | notification | New pending approval, with `primary_device` hint |
| Core to UI | `permission_response` | notification | Broadcast of the resolution (who, what, or timeout), so other UIs dismiss |
| Core to UI | `choice_request` / `choice_response` | notification | Same pattern for questions |
| Core to UI | `task_progress` | notification | A2A-aligned state plus route plus label |
| Core to UI | `peer_joined` / `peer_left` | notification | Swarm membership |
| Core to UI | `connectivity_changed` | notification | `online_direct|via_peer|sms|offline_queued` plus queue length |

**Correlation, expiry and idempotency rules**
1. `request_id` (ULID) identifies a pending permission/choice for its whole life. A JSON-RPC `id` only correlates one UI request with its ack.
2. The core is the only clock that matters. A request with `now > expires_at` is resolved by the core with `timeout_action` and broadcast. A late UI response gets error `-32001 expired`.
3. First valid response wins. Later responses get `-32002 already_resolved`, with the winning decision in `error.data`. A response retried with the same `response_id` returns the original result (idempotent).
4. `args_hash` = SHA-256 of the canonical action payload the card displayed. The core refuses (`-32004 args_mismatch`) if the action changed after display. This stops the agent from swapping the command after approval (time-of-check/time-of-use).
5. After an allow, the core executes with an idempotency key `request_id`. Executors must treat a repeated key as a no-op (OpenAI SDK warning on non-exactly-once).
6. On reconnect: `hello{last_seq}` returns the pending snapshot. If `current_seq - last_seq` is larger than the buffer, the UI drops local state and rebuilds from the snapshot.

**Routing to the device the user is using**
- The core keeps `presence[device_id]`. `primary` = the device with `screen_locked=false` and the smallest `last_input_ms_ago` under 30 s. On a tie, prefer the device that originated the task. Then the most recently paired.
- Fan-out: send `permission_request` to all authenticated UIs with `"route":{"primary_device":"dev_mac"}`. Only the primary expands (interrupt). The others show a badge.
- If the primary has not acknowledged display within 6 s (UI sends `presence` with `widget_visible` and a `displayed:[request_id]` field), escalate to an OS notification on the primary. After 30 s, escalate on all unlocked devices.
- If no device is active, badge everywhere and wait. A T4 request is never answerable from a locked device without OS auth.
- Idle is not absence (Apple forum caveat), so treat the "originating device" as primary for 2 min after the user's last prompt, even without input.

**Error codes (implementation-defined range)**
`-32001 expired`, `-32002 already_resolved`, `-32003 unauthorized_device`, `-32004 args_mismatch`, `-32005 step_up_required` (data: `{method:"os_auth"|"vonage_verify", verify_id}`), `-32006 bad_signature`, `-32007 rate_limited`.

**Minimal JSON Schema (draft 2020-12, abridged)**
```json
{
  "$id": "npp/0.1/permission_request.data",
  "type": "object",
  "required": ["request_id","task_id","tier","action","options","expires_at","timeout_action"],
  "properties": {
    "request_id": {"type":"string"},
    "task_id": {"type":"string"},
    "tier": {"type":"integer","minimum":1,"maximum":4},
    "risk_label": {"type":"string","maxLength":24},
    "action": {
      "type":"object",
      "required":["kind","title","preview","args_hash"],
      "properties":{
        "kind":{"enum":["shell.exec","fs.delete","fs.write","msg.send","net.peer_borrow","net.sms","spend.credits","web.search"]},
        "title":{"type":"string","maxLength":40},
        "preview":{"type":"object","properties":{
          "type":{"enum":["command","file_list","diff","message","peer","amount"]},
          "text":{"type":"string"},
          "fields":{"type":"object","additionalProperties":{"type":"string"}}}},
        "args_hash":{"type":"string","pattern":"^sha256:[0-9a-f]{64}$"}
      }
    },
    "reason": {"type":"string","maxLength":120},
    "consequence": {"type":"string","maxLength":60},
    "options": {"type":"array","minItems":2,"maxItems":3,"items":{
      "type":"object","required":["id","label"],
      "properties":{"id":{"enum":["allow_once","allow_scope","deny","alt"]},
                    "label":{"type":"string","maxLength":32},
                    "scope_rule":{"type":"string"},
                    "key":{"type":"string"},
                    "style":{"enum":["primary","danger","secondary"]}}}},
    "default_focus": {"enum":["allow_once","deny"]},
    "expires_at": {"type":["string","null"],"format":"date-time"},
    "timeout_action": {"enum":["deny","hold"]},
    "step_up": {"enum":["none","hold","os_auth","vonage_verify"]},
    "batch": {"type":"object","properties":{"count":{"type":"integer"},"items_hash":{"type":"string"}}},
    "route": {"type":"object","properties":{"primary_device":{"type":"string"}}}
  }
}
```
```json
{
  "$id": "npp/0.1/permission_response.params",
  "type": "object",
  "required": ["request_id","response_id","decision","args_hash","device_id","nonce","ts","sig"],
  "properties": {
    "request_id":{"type":"string"},
    "response_id":{"type":"string"},
    "decision":{"enum":["allow_once","allow_scope","deny","alt"]},
    "scope_rule":{"type":["string","null"]},
    "note":{"type":"string","maxLength":280},
    "args_hash":{"type":"string"},
    "device_id":{"type":"string"},
    "nonce":{"type":"string","minLength":16},
    "ts":{"type":"string","format":"date-time"},
    "sig":{"type":"string","description":"base64 HMAC-SHA256(device_key, request_id|decision|scope_rule|args_hash|device_id|nonce|ts)"}
  }
}
```
`choice_request.data` = `{request_id, task_id, header (<=12), question, options[2..4]{id,label,description}, recommended_option_id, multi_select, allow_other, requested_schema? (MCP form subset, for passthrough of MCP elicitations), expires_at|null, timeout_action: "hold"|"use_recommended"}`. `choice_response.params` = `{request_id, response_id, action: "accept"|"decline"|"cancel", content?: {...}, device_id, nonce, ts, sig}`. The `action` values are MCP's, so MCP elicitations pass straight through.

**Security design (MVP within 4 h, then hardening)**
1. **Same-device socket.** Bind `127.0.0.1` only, never `0.0.0.0`, on a random port. Write `{port, token}` to `~/.notchpet/core.json` with mode 0600 (Windows: user-only ACL). Accept the upgrade only if Host ∈ {`127.0.0.1:<port>`, `localhost:<port>`}. Reject if an `Origin` header is present and not in an exact allowlist (e.g. the Tauri/Electron app origin); this blocks browser DNS-rebinding and cross-site WebSocket hijacking. Require `hello` with the token within 2 s or close. Never put tokens in the URL query string. A Unix domain socket is an alternative with no network surface at all; that is what Vibe Notch uses.
2. **LAN exposure.** Off by default. Turned on only by pairing a device, and the listener binds only to the LAN interface of networks the user marked "trusted" (store the network identifier). On public Wi-Fi: no listener, so phone and laptop sync only through the swarm transport. Use QR-provided ip:port instead of Bonjour advertising, to avoid broadcasting and extra Local Network privacy surface on macOS 15+. Expect the macOS Local Network prompt when the LAN listener starts.
3. **QR pairing.** The core shows a QR code with `{core_id, ip, port, pairing_code (8 chars, single use, 120 s TTL), core_pubkey_fingerprint}`. The phone sends `pair{pairing_code, device_name, device_pubkey}`. The core shows "Pair 'Rafi's Pixel'?" on the laptop widget, and the user confirms. The core stores `{device_id, device_key (32-byte random, returned once), max_tier}`. Optional step-up: Vonage Verify code to the owner's phone before the device can approve T4.
4. **Signed responses.** Every `permission_response`/`choice_response` carries an HMAC-SHA256 over the pipe-joined fields. The core checks: device known and not revoked; `tier <= device.max_tier`; nonce unused (keep for 10 min); `|ts - now| < 60 s`; `args_hash` matches the stored request; request still pending. Ed25519 device signatures are the hardening path, so the core does not need to hold device secrets.
5. **Transport confidentiality on LAN.** MVP: HMAC gives integrity and authentication but not confidentiality, which is acceptable for a demo on a trusted network; note it as a known limit. Hardening: `wss` with a self-signed core certificate whose SHA-256 fingerprint is in the QR code, pinned by native clients.
6. **Agent cannot approve itself.** Only UI clients that hold device tokens may call `*_response`. Tool subprocesses run without read access to `core.json`. Prompt-injected content in tool output never reaches the approval path. Show the requesting component ("Agent", "MCP: gmail") on every card, as MCP requires for elicitation.
7. **Flood control.** Max 5 pending requests per task. More than 5 prompts in 2 min pauses the task (`-32007` to the agent side). After 3 consecutive denials the agent stops and asks for direction.
8. **Secrets.** OTPs and credentials go through a `verify` method handled by core code, never via `choice_request` and never into the model context (MCP no-secrets-in-forms).

**4-hour build plan (one developer, Python `websockets` or Node `ws`; JSON-RPC by hand, ~80 lines)**
- 0:00-1:00: WS server on 127.0.0.1, token file, Host/Origin check, `hello`, envelope helper, `seq` ring buffer, `state_changed`/`task_progress`/`notification` broadcast.
- 1:00-2:00: pending-request store (dict persisted to JSON), `permission_request` fan-out, `permission_response` handling (first-wins, `already_resolved`, idempotent `response_id`), expiry timer, resolution broadcast, audit JSONL with `prev_hash`.
- 2:00-3:00: `presence` plus primary-device selection, `choice_request`/`choice_response` (MCP action values), `connectivity_changed`/`peer_joined` events wired to the swarm module.
- 3:00-4:00: QR pairing endpoint (8-char code, 120 s), per-device HMAC keys plus signature verification, one OS-notification fallback (macOS `UNUserNotificationCenter`, or `notify-send`/toast on the demo machine).
- Cut first if short on time: Ed25519, `wss` pinning, `sync` replay (fall back to the snapshot in `hello`), batching.

### Gaps
- Not verified: whether Unix domain sockets trigger the macOS Local Network prompt. A forum thread title suggests developers have seen this, but it was not read.
- No sourced benchmark for idle thresholds for "active device"; 30 s, 6 s and 2 min are proposals.
- Vonage Verify API specifics (channels, code lifetime, pricing) were not researched here; another workstream should confirm them.

---

## Q6. Example JSON messages and short UI copy for 5 cases

### Takeaway
The five cases below use the NPP/0.1 shapes above. Copy is verb-first, names the exact object, puts the consequence in a chip, and offers at most three buttons. Risky cases default to deny and need a deliberate gesture.

### Cited Findings
- Copy and option conventions come from Claude Code ("Yes, and don't ask again for: <exact pattern>"; No with a note), Agent SDK patterns (suggest alternative), MCP (show the requester; decline vs cancel), and Cursor (file deletion always gated). — [Claude Code permissions](https://code.claude.com/docs/en/permissions); [Agent SDK: approvals and user input](https://code.claude.com/docs/en/agent-sdk/user-input); [MCP 2026-07-28 elicitation](https://modelcontextprotocol.io/specification/2026-07-28/client/elicitation); [Cursor run modes](https://cursor.com/docs/agent/security/run-modes)

### Inferences (proposal: payloads and copy)

**Case 1: Run a shell command (T3)**
Copy: title "Run command?" · chip "Can change files" · preview `npm install sharp` / `in ~/Projects/notchpet` · why "Needed to resize the pet sprites." · buttons [Run once  Cmd+Enter] [Always for "npm install *" here] [Don't run  Esc] · footer "No answer in 2 min = Don't run".
```json
{"jsonrpc":"2.0","method":"permission_request","params":{"v":"npp/0.1","event_id":"01JDX0A1","seq":118,"ts":"2026-11-28T15:04:05Z","task_id":"tsk_7Q",
 "data":{"request_id":"perm_01JDX0A1","task_id":"tsk_7Q","tier":3,"risk_label":"Can change files",
  "action":{"kind":"shell.exec","title":"Run command?","preview":{"type":"command","text":"npm install sharp","fields":{"cwd":"~/Projects/notchpet"}},"args_hash":"sha256:9f2c...e1"},
  "reason":"Needed to resize the pet sprites.","consequence":"Installs packages",
  "options":[{"id":"allow_once","label":"Run once","key":"mod+enter","style":"primary"},
             {"id":"allow_scope","label":"Always for npm install * here","scope_rule":"shell:npm install *@~/Projects/notchpet","style":"secondary"},
             {"id":"deny","label":"Don't run","key":"esc","style":"secondary"}],
  "default_focus":"deny","expires_at":"2026-11-28T15:06:05Z","timeout_action":"deny","step_up":"none",
  "route":{"primary_device":"dev_mac"}}}}
```
```json
{"jsonrpc":"2.0","id":41,"method":"permission_response","params":{"request_id":"perm_01JDX0A1","response_id":"resp_01JDX0B9","decision":"allow_once","scope_rule":null,"args_hash":"sha256:9f2c...e1","device_id":"dev_mac","nonce":"k3Jt9QpL2mXv7RzA","ts":"2026-11-28T15:04:19Z","sig":"q1V...=="}}
{"jsonrpc":"2.0","id":41,"result":{"status":"applied","decision":"allow_once"}}
{"jsonrpc":"2.0","method":"permission_response","params":{"v":"npp/0.1","event_id":"01JDX0C2","seq":119,"ts":"2026-11-28T15:04:19Z","task_id":"tsk_7Q","data":{"request_id":"perm_01JDX0A1","decision":"allow_once","resolved_by":"dev_mac","via":"widget"}}}
```

**Case 2: Delete files (T1 if Trash, T3 if permanent)**
Copy (default path): "Move 14 files to Trash?" · chip "Undo in Trash" · preview `old-build/ (9) · demo.mov · 4 more` / `2.3 GB` · [Move to Trash  Cmd+Enter] [Don't  Esc].
Copy (permanent): "Delete 14 files forever?" · chip "Can't undo" · [Hold to delete] [Move to Trash instead] [Cancel]. No "always" option.
```json
{"jsonrpc":"2.0","method":"permission_request","params":{"v":"npp/0.1","event_id":"01JDX1A0","seq":131,"ts":"2026-11-28T15:10:00Z","task_id":"tsk_8C",
 "data":{"request_id":"perm_01JDX1A0","task_id":"tsk_8C","tier":3,"risk_label":"Can't undo",
  "action":{"kind":"fs.delete","title":"Delete 14 files forever?","preview":{"type":"file_list","text":"old-build/ (9 files)\ndemo.mov\n+4 more","fields":{"total_size":"2.3 GB","root":"~/Downloads"}},"args_hash":"sha256:41aa...07"},
  "reason":"Free space so the 1.8 GB local model fits.","consequence":"Not moved to Trash",
  "options":[{"id":"allow_once","label":"Hold to delete","style":"danger"},
             {"id":"alt","label":"Move to Trash instead","style":"primary"},
             {"id":"deny","label":"Cancel","key":"esc","style":"secondary"}],
  "default_focus":"deny","expires_at":"2026-11-28T15:12:00Z","timeout_action":"deny","step_up":"hold",
  "batch":{"count":14,"items_hash":"sha256:5be0...9c"}}}}
```

**Case 3: Send an email/message (T4)**
Copy: "Send email to Lena Fischer?" · chip "Leaves your device" · preview `To: lena.fischer@example.com` (flag "First email to this address") / `Subj: Slides for Sunday` / `"Hi Lena, here are the..."` · via "Gmail" · [Hold to send] [Edit] [Don't send  Esc] · footer "No answer in 5 min = kept as draft".
```json
{"jsonrpc":"2.0","method":"permission_request","params":{"v":"npp/0.1","event_id":"01JDX2A0","seq":140,"ts":"2026-11-28T15:20:00Z","task_id":"tsk_9M",
 "data":{"request_id":"perm_01JDX2A0","task_id":"tsk_9M","tier":4,"risk_label":"Leaves your device",
  "action":{"kind":"msg.send","title":"Send email to Lena Fischer?","preview":{"type":"message","text":"Hi Lena, here are the slides for Sunday...","fields":{"to":"lena.fischer@example.com","subject":"Slides for Sunday","via":"Gmail","attachments":"pitch.pdf (2.1 MB)","first_contact":"true"}},"args_hash":"sha256:c7d1...3a"},
  "consequence":"Can't unsend",
  "options":[{"id":"allow_once","label":"Hold to send","style":"primary"},
             {"id":"alt","label":"Edit","style":"secondary"},
             {"id":"deny","label":"Don't send","key":"esc","style":"secondary"}],
  "default_focus":"deny","expires_at":"2026-11-28T15:25:00Z","timeout_action":"deny","step_up":"hold"}}}
```

**Case 4: Use another person's device's internet (T4, two-sided consent)**
Requester (your widget): "Borrow Anna's phone connection?" · chip "Uses Anna's data" · preview `1 web search · about 150 KB` / `Anna will be asked too` · [Ask Anna  Cmd+Enter] [Wait for Wi-Fi] [Send by SMS (about €0.08)].
Owner (Anna's widget/phone): "Rafi's laptop wants your connection" · chip "Your data" · preview `1 search · about 150 KB · ends in 2 min` · [Allow once] [Allow Rafi today] [Decline  Esc] · footer "No answer in 60 s = Decline". Only claim "encrypted" if the swarm transport actually is.
```json
{"jsonrpc":"2.0","method":"connectivity_changed","params":{"v":"npp/0.1","event_id":"01JDX3A0","seq":150,"ts":"2026-11-28T15:30:00Z","data":{"mode":"offline_queued","queued":1,"candidates":[{"peer_id":"dev_anna_pixel","display_name":"Anna's phone","transport":"wifi_direct","shares_internet":true}],"sms_available":true}}}
{"jsonrpc":"2.0","method":"permission_request","params":{"v":"npp/0.1","event_id":"01JDX3A1","seq":151,"ts":"2026-11-28T15:30:01Z","task_id":"tsk_A2",
 "data":{"request_id":"perm_01JDX3A1","task_id":"tsk_A2","tier":4,"risk_label":"Uses Anna's data",
  "action":{"kind":"net.peer_borrow","title":"Borrow Anna's phone connection?","preview":{"type":"peer","text":"1 web search · about 150 KB","fields":{"peer_id":"dev_anna_pixel","peer_owner":"Anna","est_bytes":"150000","max_duration_s":"120"}},"args_hash":"sha256:0b8e...44"},
  "options":[{"id":"allow_once","label":"Ask Anna","key":"mod+enter","style":"primary"},
             {"id":"alt","label":"Send by SMS (about €0.08)","style":"secondary"},
             {"id":"deny","label":"Wait for Wi-Fi","key":"esc","style":"secondary"}],
  "default_focus":"allow_once","expires_at":"2026-11-28T15:35:01Z","timeout_action":"deny","step_up":"none"}}}
```
(On Anna's device, her own core raises a separate `permission_request` with `kind:"net.peer_borrow"`, a `requester` field, and options `allow_once` / `allow_scope` (`scope_rule:"peer:dev_rafi_mac@today"`) / `deny`. Her signed response travels back over the swarm link. A `peer_joined` event precedes this: `{"peer_id":"dev_anna_pixel","display_name":"Anna's phone","owner":"Anna","capabilities":["internet_share"],"trust":"paired"}`.)

**Case 5: Spend API credits (T4)**
Copy: "Spend about €0.40 on cloud AI?" · chip "Costs money" · preview `12-page summary · cloud model` / `Today: €4.60 of €5.00 left` · why "Local model can't fit this document." · [Allow up to €0.50] [Use local (shorter)] [Cancel  Esc]. Above €5 per request or over budget: step-up with a Vonage Verify code in a dedicated field, not a choice card.
```json
{"jsonrpc":"2.0","method":"permission_request","params":{"v":"npp/0.1","event_id":"01JDX4A0","seq":160,"ts":"2026-11-28T15:40:00Z","task_id":"tsk_B5",
 "data":{"request_id":"perm_01JDX4A0","task_id":"tsk_B5","tier":4,"risk_label":"Costs money",
  "action":{"kind":"spend.credits","title":"Spend about €0.40 on cloud AI?","preview":{"type":"amount","text":"12-page summary · cloud model","fields":{"estimate_eur":"0.40","cap_eur":"0.50","budget_left_today_eur":"4.60","budget_today_eur":"5.00"}},"args_hash":"sha256:77fe...b2"},
  "reason":"Local model can't fit this document.","consequence":"Charged to your API account",
  "options":[{"id":"allow_once","label":"Allow up to €0.50","style":"primary"},
             {"id":"alt","label":"Use local (shorter)","style":"secondary"},
             {"id":"deny","label":"Cancel","key":"esc","style":"secondary"}],
  "default_focus":"deny","expires_at":"2026-11-28T15:45:00Z","timeout_action":"deny","step_up":"hold"}}}
```

**Bonus: clarification choice (A2A-style input_required)**
Copy: header "Recipient" · "Which Anna should get the slides?" · (1) Anna Weber - "Big Berlin Hack team" [Recommended] · (2) Anna Koch - "Last emailed March" · (3) Other... · [Send answer  Enter] [Skip] (Esc = cancel).
```json
{"jsonrpc":"2.0","method":"task_progress","params":{"v":"npp/0.1","event_id":"01JDX5A0","seq":170,"ts":"2026-11-28T15:50:00Z","task_id":"tsk_C1","data":{"state":"input_required","route":"local","label":"Waiting for you: which Anna?"}}}
{"jsonrpc":"2.0","method":"choice_request","params":{"v":"npp/0.1","event_id":"01JDX5A1","seq":171,"ts":"2026-11-28T15:50:00Z","task_id":"tsk_C1",
 "data":{"request_id":"choice_01JDX5A1","task_id":"tsk_C1","header":"Recipient","question":"Which Anna should get the slides?",
  "options":[{"id":"a_weber","label":"Anna Weber","description":"Big Berlin Hack team"},{"id":"a_koch","label":"Anna Koch","description":"Last emailed March"}],
  "recommended_option_id":"a_weber","multi_select":false,"allow_other":true,"expires_at":null,"timeout_action":"hold"}}}
{"jsonrpc":"2.0","id":57,"method":"choice_response","params":{"request_id":"choice_01JDX5A1","response_id":"resp_01JDX5B0","action":"accept","content":{"choice":"a_weber"},"device_id":"dev_mac","nonce":"Zp81LmQv0sTa4Ke2","ts":"2026-11-28T15:50:07Z","sig":"Hk2...=="}}
```

**Live-indicator copy set (task_progress labels):** "Thinking locally..." · "Searching the web..." · "Searching via Anna's phone" · "Sending by SMS..." · "Queued, waiting for signal (3)" · "Back online, sending 3 queued" · "Waiting for you" (only with a pending card).

### Gaps
- SMS cost (€0.08) and credit prices are placeholders, not sourced Vonage or provider prices.
- Whether the swarm link encrypts end to end depends on the team's transport choice. The copy must match what is actually built.
