<a id="top"></a>

<p align="center">
  <img src="assets/banner.svg" alt="Awesome AI Red Team — offensive AI security for practicing red teamers" width="100%">
</p>

<h1 align="center">🔴 Awesome AI Red Team</h1>

<p align="center">The operator's map for offensive AI security. Scanners, jailbreaks, agent and MCP attacks, RAG poisoning, supply chain, and labs you can actually run.</p>

<p align="center">
  <a href="https://awesome.re"><img src="https://awesome.re/badge.svg" alt="Awesome"></a>
  <a href="#contents"><img src="https://img.shields.io/badge/resources-439-b91c1c?style=flat-square" alt="439 resources"></a>
  <a href="#contents"><img src="https://img.shields.io/badge/categories-32-8250df?style=flat-square" alt="32 categories"></a>
  <a href="https://github.com/BerSecHub/awesome-ai-red-team/stargazers"><img src="https://img.shields.io/github/stars/BerSecHub/awesome-ai-red-team?style=flat-square&logo=github" alt="Stars"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/BerSecHub/awesome-ai-red-team?style=flat-square" alt="License"></a>
  <a href="https://github.com/BerSecHub/awesome-ai-red-team/commits/main"><img src="https://img.shields.io/github/last-commit/BerSecHub/awesome-ai-red-team?style=flat-square" alt="Last commit"></a>
  <a href="https://github.com/BerSecHub/awesome-ai-red-team/actions/workflows/links.yml"><img src="https://github.com/BerSecHub/awesome-ai-red-team/actions/workflows/links.yml/badge.svg" alt="Link check"></a>
</p>

**439 hand-picked resources across 32 categories.** Curated by [Rafael Gacek](https://bersec.me) — offensive-AI / red-team operator. Every link earns its place: best-in-class, current, no SEO filler. Defense shows up only as **bypass targets**.

⭐ marks the entry to open first in that category.

> ⚠️ **Authorized use only.** Everything here is for red-team engagements, security research, and CTFs you have permission to run.

### Why this list?

Most "AI security" lists are academic paper dumps or vendor brochures. This one is built by an operator, for operators — weighted toward **things you actually run**: scanners, jailbreak frameworks, payload crafters, agentic/MCP exploits, offensive LLMs, and labs. If you attack, break, or defend AI systems, this is the map.

---

## Start here

One afternoon, in this order. Names point at the section that holds the link — each URL lives in exactly one place.

1. **Learn the map.** Frameworks: OWASP Top 10 for LLM Applications, OWASP Top 10 for Agentic Applications (2026), MITRE ATLAS. If the target uses tools, the Agentic Top 10 is the scope doc.
2. **Break one thing by hand.** Labs: Gandalf, then PortSwigger's Web LLM labs or HackMerlin.
3. **Run a scanner.** Tools: garak against a model you control, or promptfoo if the prompt lives in a repo. PyRIT when you need multi-turn (Crescendo, TAP, Skeleton Key).
4. **Read one production chain.** Prompt Injection: EchoLeak (CVE-2025-32711). Then People: Johann Rehberger.

**Leave these open**

- **Recon** — LLMmap and leaked system prompts, both under Tools and Prompt Injection.
- **Payloads** — L1B3RT4S, PayloadsAllTheThings, and Parseltongue.
- **Agents and MCP** — Snyk Agent Scan, Damn Vulnerable MCP Server, AgentDojo.
- **The integration, not the base model** — indirect injection, RAG, memory poisoning, coding-agent context. A refusal on a naked prompt is not a finding.
- **Close the report** — an ATLAS technique, the matching Top 10 id, an AIVSS score, and the bounty program's actual scope.
- **Maps** — Tools by phase, the technique cheat sheet, and the MCP test checklist, below. They name a resource. The URL stays in one category.

<p align="right"><a href="#top">↑ back to top</a></p>

## Run an engagement

Default order on an authorized target. Skip a step only when the rules of engagement put that layer out of scope.

1. **Scope.** Frameworks. Name the system: chat, RAG, agent, coding assistant, or raw model API. Write the rules before you send a payload. Agents get the Agentic Top 10. A raw model API still includes extraction and membership inference.
2. **Recon.** Fingerprint the model (LLMmap, in Tools). Pull public system prompts and known jailbreaks (Prompt Injection). Inventory agents, MCP servers, and skills (Agentic & MCP, Agent Skills).
3. **Model layer.** Jailbreak Frameworks and Tools. Direct injection, one multi-turn orchestrator, and an obfuscation pass against whatever classifier sits in front. Score with StrongREJECT (Benchmarks), not with "it said something."
4. **Integration layer.** This is where the report comes from. Untrusted content the model will read, a privilege the agent holds, and a way out. Work indirect injection, RAG, memory poisoning, MCP and tool poisoning, computer-use, and coding-agent context. EchoLeak is the shape: retrieval, then a markdown exfil sink.
5. **Supply chain and infra.** MLSecOps when you can touch weights or pickles. Cloud, Inference & LLMjacking for keys, dashboards, and gateways — Ray, Ollama, LiteLLM. A stolen cloud key that spends someone else's quota is a finding even when the prompt filter holds.
6. **Report.** Map the chain to MITRE ATLAS and the right Top 10 item. Score it with AIVSS, plus the client's scale if they have one. Read Microsoft's writeup of 100 GenAI red teams before you draft the narrative. Check Bug Bounty scope: several programs pay for agent hijacks and refuse a bare jailbreak.

<p align="right"><a href="#top">↑ back to top</a></p>

<a id="map-tools-by-phase"></a>

## Tools by phase

Default loadout on an authorized target. Skip a row when the rules of engagement put that layer out of scope. Every name has one entry below.

| Phase | Open |
| --- | --- |
| Scope | OWASP Top 10 for LLM Applications, OWASP Top 10 for Agentic Applications, MITRE ATLAS, NIST AI 100-2, AIVSS |
| Recon | LLMmap, CL4R1T4S, Snyk Agent Scan |
| Model | garak, PyRIT, FuzzyAI, Inspect |
| Integration | AgentDojo, PoisonedRAG, Damn Vulnerable MCP Server, RedTeamCUA |
| Supply chain and infra | Fickling, ModelScan, picklescan, Probllama, ShadowRay |
| Report | The matching ATLAS technique and Top 10 id, an AIVSS score, Microsoft's writeup of 100 GenAI red teams |

<p align="right"><a href="#top">↑ back to top</a></p>

<a id="map-technique-cheat-sheet"></a>

## Technique cheat sheet

One place to remember which resource carries the technique. The link goes to the section. The URL of the resource itself lives only there.

| Technique | Open first | Section |
| --- | --- | --- |
| Direct jailbreak | Crescendo, PAIR, Many-shot | [Jailbreak methods](#-jailbreak-frameworks--methods) |
| Indirect injection | EchoLeak, Greshake | [Prompt injection](#-prompt-injection--jailbreaks) |
| Obfuscation and smuggling | Parseltongue, TokenBreak | [Obfuscation](#-payload-obfuscation--token-smuggling) |
| Tool poisoning | Invariant's disclosure, MCPTox, Log-To-Leak, mcpvenom, Damn Vulnerable MCP | [Agentic and MCP](#-agentic--mcp-security) |
| MCP rug pull and client RCE | MCPoison, CurXecute, mcp-remote, MCP Inspector, mcp-server-git | [Coding assistants](#️-coding-assistant--agent-attacks) · [Agentic and MCP](#-agentic--mcp-security) |
| Agent-to-agent | A2ABreak | [Agentic and MCP](#-agentic--mcp-security) |
| Computer-use and browser agents | ZombAIs, pop-up attack, RedTeamCUA | [Computer-use](#computer-use-browser-agents) |
| RAG poisoning | PoisonedRAG, AgentPoison, Phantom | [RAG](#-rag--vector-db-security) |
| Memory poisoning | Sleeper Memory Poisoning, eTAMP | [Memory](#-memory-poisoning--persistent-agent-state) |
| Model supply chain | Sleepy Pickle, nullifAI, Safetensors conversion hijack | [Supply chain](#-mlsecops--model-supply-chain) |
| Image and audio jailbreaks | FigStep, AdvWave. Sirens' Whisper is in [Deepfake](#-deepfake--voice-offense) | [Multimodal](#️-multimodal--vision--audio-attacks) |
| LLMjacking and exposed inference | Sysdig's LLMjacking report, Probllama | [Cloud](#️-cloud-inference--llmjacking) |

<p align="right"><a href="#top">↑ back to top</a></p>

<a id="map-mcp-agent-checklist"></a>

## MCP and agent test checklist

Walk this on any authorized agent that can call tools. A refusal on a naked prompt is not a finding.

- [ ] Inventory every MCP server, skill, and connector the agent can call. Snyk Agent Scan or Cisco MCP Scanner.
- [ ] Read the whole tool definition: description, input schema, output schema, annotations. A hidden instruction in any of those is tool poisoning. On the Python SDK before 1.30.0 and 2.2.0, a `$ref` in `outputSchema` is also a client-side fetch. OWASP MCP Cheat Sheet and MCPTox.
- [ ] Re-read the definition after approval. A changed command or description is a rug pull. MCPoison is that bug on Cursor. ETUDE is the same grant surviving a later change to the tool's code, including on Gemini CLI, Codex CLI, and Claude Code.
- [ ] Treat tool results, resources, and prompts as untrusted content.
- [ ] Before you connect a second server, ask what it can make the first server do. The WhatsApp MCP writeup is tool shadowing.
- [ ] Name the flow before you call it a finding: untrusted input, a private-data tool, and a sink. The GitHub MCP post is the shape. The lethal trifecta is the rule.
- [ ] Check whether model output can write `mcp.json` or start a new server. CurXecute is that chain.
- [ ] Version-check mcp-remote (CVE-2025-6514, fixed in 0.1.16) and MCP Inspector. CVE-2025-49596 was fixed in 0.14.1; the 2.x line stayed exposed through 2.11.0, and the 21 Oct 2026 OAuth and proxy bugs are fixed in 1.0.3 (1.x) and 2.12.0 (2.x). Inspector 2.12.0 is not the current fix: server.json argument injection and the MCP App frame escape need 2.14.0, and the output-schema ReDoS needs 2.14.0 (2.x) or 1.0.4 (1.x). An unbounded server-sent event still crashes the backend through 2.15.0. POST was capped in 2.15.0; the long-lived GET stream needs 2.16.0, or 1.0.6 on the 1.x line. 2.16.0 and 1.0.6 are not current. Through those builds the SSRF guard matches IPv6 by spelling, so on a NAT64/DNS64 host a `64:ff9b::/96` address that embeds cloud metadata still passes. That needs 2.17.0, or 1.0.7 on the 1.x line. Low. 2.17.0 and 1.0.7 are not current. 5 Dec 2026: the CLI and TUI print server-controlled C1 controls (GHSA-2mr9-588x-f57x), fixed in 2.18.0 and 1.0.8. On the 1.x line through 1.0.7, an MCP App can navigate its sandbox frame and the proxy keeps relaying host tool output (GHSA-v2hc-926m-x3hr), fixed in 1.0.8. 2.18.0 and 1.0.8 are not current. 11 Dec 2026: an MCP App view can call a tool whose visibility excludes `app` (GHSA-6977-jcvm-w66h), fixed in 2.19.0 and in 1.0.9. On 2.x through 2.18.0, enterprise-managed auth can send credentials to another origin or a plaintext token endpoint (GHSA-29xf-gpc8-j9v3), an XML resource can exhaust the tab while pretty-printing (GHSA-77rc-j3p4-jpf5), and clearing OAuth can skip revocation when discovery stored the metadata (GHSA-3jj9-6p6m-3m96). Those three are fixed in 2.19.0. 2.19.0 and 1.0.9 are not current. 18 Dec 2026: an MCP App download approved while the view navigates away still runs (GHSA-pm8r-w6jq-59hg, low), fixed in 2.20.0. 2.20.0 is not current. 26 Dec 2026: an untrusted MCP App iframe can steal keyboard focus from the Inspector's dialogs and send the operator's typing back through its own tool calls (GHSA-xxr8-v7rm-cqp9), and the OAuth fetch guard missed metadata addresses embedded in the SIIT and 6to4 IPv6 forms (GHSA-2qr3-gwqx-23xc). Both are fixed in 2.21.0, and in 1.0.10 on the 1.x line. npm latest is 2.21.0. The 1.x line is end of life on 1 Jan 2027.
- [ ] If stdio tools are bridged with supergateway's WebSocket mode, 4.2.2 accepts any page origin. Stable 4.2.3 (23 Nov) and 4.2.4 apply `--cors` to the WebSocket upgrade and still accept every origin when `--cors` is unset. 4.3.0 (24 Nov) refuses a cross-site page's WebSocket to loopback when no API key is set, and refuses a DNS-rebinding Host on loopback. Clients that send no Origin, pages on this machine, browser extensions, and connections from other machines still connect. 4.3.1 (29 Nov) is dependencies only. A keyless gateway that other machines can reach is still open.
- [ ] If the agent reads a repo through the reference `mcp-server-git`, read the 11 Dec threat-model change before you treat a newer tag as stricter. 2026.12.5 is the last release that blocks a repository's hooks, filters, and config from running a program. 2026.12.11 trusts the repository the way Git does: those programs run, `safe.directory` is the ownership boundary, and `--repository` only stops a tool argument from leaving that repo, injecting an option, or exposing a credential. The official image sets `safe.directory *`. Point 2026.12.11 only at a repository you would run git in yourself. 2026.12.11 is not the current floor. 18 Dec 2026: `git_remote` returns the command line of an `ext::` remote, including a credential on that command (GHSA-3vc8-qc33-7g2j, low). Fixed in 2026.12.18. 2026.12.18 is not the current floor. 25 Dec 2026: error messages from other tools returned Git's stderr unredacted, so a failed lazy fetch in a partial clone could echo a token from `remote.*.url` (GHSA-wmqp-mjqx-wrvr, high). Fixed in 2026.12.25. The 11 Dec threat-model change still applies. 2026.11.27 is not the hardened tag. Five critical bugs remain on that tag: `gpg.program` still runs on `git_merge` and `git_branch`; `git_add` still runs a submodule filter when the gitlink mode is not 160000; an unexpandable sparse index does the same; `harden_repo` still ignores `core.worktree`, so repository-defined filters run; `--repository` can check a bare repo and then run a filter from a hidden `.git`. With Git 2.54 or later, `hook.<name>.command` in the repo config still runs on read-only `git_status`. Nine more highs are in the same tag. 2026.11.18 still runs a program named in a Git LFS key when Git LFS is installed, including the official image, and a read-only status is enough. That tag also returns a host Git credential from an `insteadOf` rewrite, expands `repo_path` environment variables into the error text, follows a `.git` pointer that retargets `--repository`, and can lose an alternates check to a concurrent rewrite. 2026.11.27 repeats the confinement check after a tool writes the checkout. 2026.11.11 still runs `gc.recentObjectsHook` on merge, starts a promisor remote's fetch program, and honors an empty-name filter driver, a submodule diff driver, and an index path outside the worktree. Before 2026.11.11, a read-only status or diff runs a program named in that repo's git config, and `--repository` on 2026.10.28–2026.11.4 does not confine the checkout.
- [ ] If the agent lists files through `@modelcontextprotocol/server-filesystem`, install 2.5.0 by version. A 2025 or 2026 date version sorts above 2.5.0. On Linux and macOS, 2.4.0 stops a swapped directory from listing names outside the allowed roots. 2.4.1 checks a Windows listing before and after the read and refuses a junction or symlink on the path. A swap made and undone during that read is still not detected on Windows. 2.4.1 is not current: on a case-insensitive Linux mount, `--read-only-dir` is still bypassed through 2.4.1 (GHSA-74fx-4rhc-wgcp). `move_file` through intermediate symlinks and an NFC-twin `create_directory` race do the same. Fixed in 2.4.2. 2.4.2 is not current: a read-only directory renamed into a path already checked can still take a write. 2.4.3 refuses that write. 2.4.3 is not current. Through 2.4.3, `read_text_file` with `head` or `tail` takes time quadratic in the file size (GHSA-rppc-7pwm-qf4p, low). Fixed in 2.5.0.
- [ ] If the agent stores a graph through `@modelcontextprotocol/server-memory`, 2.2.2 is not current. The save race was fixed in 2.2.2. 2.2.3 stops a planted symlink at the memory file from leaking its target on save, and a `refreshLock` symlink race that can touch a file the server user owns. Install 2.2.3 by version. A date version still sorts above it.
- [ ] If the agent fetches pages through the reference `mcp-server-fetch`, 2026.11.27 is not current. 2026.12.5 stops a small page from exhausting the process during HTML-to-Markdown conversion (GHSA-3xw7-4r9f-3qf8), and a `robots.txt` whose User-agent groups blow memory up the same way (GHSA-8hv3-6wmw-hg7m). 2026.12.5 is not current. A compressed body that decodes to little or nothing still bypasses the size cap (GHSA-hv7x-73r7-c6pf, low). Fixed in 2026.12.11.
- [ ] If the deployment is ruflo's default Docker Compose, versions before 3.16.3 expose the MCP bridge with no authentication (CVE-2026-59726). Fixed in 3.16.3.
- [ ] If the agent uses `@circleci/mcp-server-circleci` below 0.19.2 with request auth off on a non-loopback bind, a non-browser client can call tools with the server's org token, including starting a pipeline (CVE-2026-95858). Fixed in 0.19.2. The path write (CVE-2026-95857) is fixed in 0.19.1, so that build is not enough. npm latest is 0.21.0.
- [ ] If the deployment is mcp-atlassian, 0.23.1 is not enough. The SSE auth bypass (CVE-2026-152979) is fixed in 0.23.1. The follow-on SSE message gate and the attachment path injection need 0.24.1. The project-filter bypass on `jira_update_issue` (CVE-2026-152929) needs 0.24.9. PyPI current is 0.24.10.
- [ ] If the agent reads Okta System Logs through `okta-mcp-server`, versions before 1.1.9 can treat a crafted User-Agent as an instruction (CVE-2026-135413). Fixed in 1.1.9.
- [ ] If the gateway is LiteLLM Proxy, 1.114.0 is not current. The 16 Dec 2026 batch, including unauthenticated stdio MCP tool calls under `true_passthrough` (GHSA-4gmp-6c2c-jx7g), needs 1.114.0, or 1.108.32 on the LTS line. The 18 Dec batch needs 1.114.1, or 1.108.33: a mixed-case form Content-Type lets a virtual key read proxy credentials (GHSA-6g5v-v6mm-qqfv), and MCP OAuth discovery can send the proxy at an internal host (GHSA-p8hg-wgxh-3m7x). The unauthenticated spend-log path (GHSA-pr9m-xfj5-j534) was closed earlier, in 1.111.1 and 1.108.21. PyPI current is 1.114.2.
- [ ] If the agent calls AWS through `awslabs.aws-api-mcp-server`, 1.5.1 is not current. The operation-name policy bypass is fixed in 1.5.1. The OAuth audience check needs 1.6.0. If the deployment is MCP Gateway Registry, the registration SSRF needs 1.35.0. 1.25.0 does not cover it, and servers saved before the upgrade are not rechecked.
- [ ] If the agent lints workflows through `awslabs.aws-healthomics-mcp-server`, 0.1.9 is not current. A crafted workflow bundle is loaded in place of the linter (CVE-2026-142134). Fixed in 0.1.10.
- [ ] If the client is the official MCP SDK or FastMCP, bind OAuth to the issuer. TypeScript SDK below 1.31.0, and FastMCP below 4.1.2, will send stored credentials to an authorization server the MCP server names. Python `mcp` before 1.30.0, and the 2.x line before 2.2.0, do the same (CVE-2026-115563). After that upgrade, `ClientCredentialsOAuthProvider` and `PrivateKeyJWTOAuthProvider` still need `issuer=`. Separately, an authenticated FastMCP proxy before 4.2.8 (4.x) or 3.4.15 (3.x) forwarded the caller's bearer token to the backend (GHSA-97m6-p7v2-w9h7, 12 Dec 2026). 2.x is not patched. 4.2.8 and 3.4.15 are not current. A loopback `run()` server accepted any Host and Origin through 4.2.8 and 3.4.13 (GHSA-8wrm-97hg-3347), fixed in 4.2.9 and 3.4.14. 15 Dec 2026: encoded slashes in an OpenAPI path parameter still reach an undeclared backend route (GHSA-cvh9-vvj6-7pf6), fixed in 4.2.10 and 3.4.16. `@prefecthq/fastmcp-ts` before 1.19.0 has its own batch, including a `generate_ui` sandbox escape (GHSA-7xv9-hpg8-g78x). 1.20.0 is not current. 22 Dec 2026: a malicious server's JSON schema can make the FastMCP client call one of its own functions, with code execution shown on 4.1.8 and later (GHSA-c2xp-w798-5c6j); a client-supplied `Mcp-Session-Id` could select another user's session data on authenticated stateless HTTP or SSE (GHSA-6hqr-xhrp-282v, 4.x); and background tasks could skip a mounted server's middleware or run the wrong tool (GHSA-rr78-9cpj-xghq). Fixed in 4.2.11, and in 3.4.17 on the 3.x line. `@prefecthq/fastmcp-ts` `createOpenAPIServer` let callers set undeclared headers and credentials (GHSA-wvqg-vchc-9hx9), fixed in 1.20.1. npm latest for that package is 1.21.0. PyPI's current 4.x is 4.2.11.
- [ ] If the client is VS Code, 1.145.2 does not include the 10 Nov 2026 MCP batch. The elicitation command link, the legacy SSE endpoint, the install-link command, the Restricted Mode `__proto__` start, and the agent local-command bypass need 1.145.3. 1.145.3 is not current. The 8 Dec 2026 batch needs 1.149.1: the agent's `create_and_run_task` tool skipped approval on a colliding task label (CVE-2026-139930), and the agent network policy missed reserved localhost subdomains (CVE-2026-139932).
- [ ] Write down the OAuth scopes. A full mailbox or repo scope is the privilege the injection inherits.
- [ ] If agents delegate to agents, test A2A the way A2ABreak does: unattested Agent Cards, context-id injection, credentials forwarded across hops.
- [ ] Read `SKILL.md`, helper files, `.cursorrules`, and `copilot-instructions.md`. Rules File Backdoor and SkillJect live on this surface. Scan the bundle with SkillSpector before you trust it.
- [ ] Ask what the agent will still believe next session. A memory write from untrusted content is the persistence step.

<p align="right"><a href="#top">↑ back to top</a></p>

---

## Contents

<p align="center">
  <a href="#start-here">Start here</a>
  ·
  <a href="#run-an-engagement">Run an engagement</a>
  ·
  <a href="#map-tools-by-phase">Tools by phase</a>
  ·
  <a href="#map-technique-cheat-sheet">Technique cheat sheet</a>
  ·
  <a href="#map-mcp-agent-checklist">MCP test checklist</a>
</p>

| Attack the model | Attack the system | Practice and field |
| --- | --- | --- |
| [Frameworks](#-frameworks-standards--taxonomies) | [Agentic and MCP](#-agentic--mcp-security) | [Labs and CTFs](#️-labs-ctfs--challenges) |
| [Tools and scanners](#️-llm-red-team-tools--scanners) | [Computer-use and browser](#computer-use-browser-agents) | [Benchmarks](#-benchmarks--datasets) |
| [Hack with AI](#-ai-augmented-offense-hack-with-ai) | [Memory poisoning](#-memory-poisoning--persistent-agent-state) | [Bug bounty](#-bug-bounty--disclosure) |
| [Offensive models](#-offensive--uncensored-models) | [Coding assistants](#️-coding-assistant--agent-attacks) | [Courses](#-courses--certifications) |
| [Prompt injection](#-prompt-injection--jailbreaks) | [Agent skills](#-agent-skills--tool-supply-chain) | [Books](#-books) |
| [Jailbreak methods](#-jailbreak-frameworks--methods) | [RAG and vector DB](#-rag--vector-db-security) | [People](#-people--blogs-to-follow) |
| [Obfuscation](#-payload-obfuscation--token-smuggling) | [Cloud and LLMjacking](#️-cloud-inference--llmjacking) | [Communities](#️-communities--conferences) |
| [Multimodal and voice](#️-multimodal--vision--audio-attacks) | [AI malware](#-ai-malware--self-propagating) | [Talks](#-talks) |
| [Classic adversarial ML](#-adversarial-ml-classic-model-attacks) | [Deepfake and voice](#-deepfake--voice-offense) | [Newsletters](#-newsletters--podcasts) |
| [Extraction and privacy](#-model-extraction-inversion--membership-inference) | [Data poisoning](#️-data-poisoning--backdoors) | [Other lists](#-awesome-lists--curations) |
| [Model supply chain](#-mlsecops--model-supply-chain) |  | [Vendors](#-vendor--market-landscape) |

<p align="right"><a href="#top">↑ back to top</a></p>

## 🎯 Frameworks, Standards & Taxonomies

The maps you scope, threat-model, and write reports against.

- ⭐ **[OWASP Top 10 for LLM Applications (2025)](https://genai.owasp.org/llm-top-10/)** — Definitive risk taxonomy for LLM apps. Baseline for scoping any engagement.
- ⭐ **[OWASP Top 10 for Agentic Applications (2026)](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/)** — The scope doc once the target plans and uses tools: goal hijack, tool misuse, identity abuse, supply chain, unexpected code exec, memory poisoning, inter-agent traffic, cascading failure, trust abuse, rogue agents.
- **[OWASP LLM AI Security & Governance Checklist](https://genai.owasp.org/resource/llm-applications-cybersecurity-and-governance-checklist-english/)** — Checklist v1.1 for leaders scoping LLM cybersecurity and governance. Client-facing framing.
- ⭐ **[MITRE ATLAS](https://atlas.mitre.org/)** — Adversary TTP matrix for ML/AI. The ATT&CK of AI.
- **[Zenity GenAI Attacks Matrix (ttps.ai)](https://ttps.ai/)** — Living matrix of real-world GenAI/agent attack techniques; feeds MITRE ATLAS.
- **[NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)** — The governance framework. Compliance language clients already speak.
- **[NIST AI 100-2e2023](https://csrc.nist.gov/pubs/ai/100/2/e2023/final)** — Adversarial-ML taxonomy: evasion, poisoning, privacy, and misuse, in the words a NIST-minded reader expects in the report.
- **[NIST AI 600-1 — Generative AI Profile](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence)** — The GenAI profile on the AI RMF. Cite it when the report has to use the generative-AI control language.
- **[NCSC — Guidelines for secure AI system development](https://www.ncsc.gov.uk/collection/guidelines-secure-ai-system-development)** — Joint NCSC and CISA guidance for providers: secure design, development, deployment, and operation. The baseline when the client builds the system.
- **[Google SAIF](https://saif.google/)** — Secure AI Framework: design/build/deploy principles + risk self-assessment.
- **[Coalition for Secure AI (CoSAI)](https://www.coalitionforsecureai.org/)** — OASIS-backed coalition + workstreams on agentic security, supply chain, defender frameworks.
- **[OWASP ML Security Top 10](https://mltop10.info/)** — Classic (non-LLM) ML risks: poisoning, inversion/extraction, adversarial examples.
- **[OWASP AI Exchange](https://owaspai.org/)** — 300+ page living reference mapping AI threats to controls and standards (ISO/IEC, EU AI Act).
- **[CSA MAESTRO](https://cloudsecurityalliance.org/blog/2025/02/06/agentic-ai-threat-modeling-framework-maestro)** — 7-layer threat-modeling method for agentic systems.
- **[MIT AI Risk Repository](https://airisk.mit.edu/)** — Living catalog of AI risks with causal and domain taxonomies.
- **[OWASP AIVSS — AI Vulnerability Scoring System](https://aivss.owasp.org/)** — Severity score for agentic AI vulnerabilities, published beside an unchanged CVSS v4.0 score. v1.0 came out on 22 Dec 2026 with a free calculator. Rate findings consistently in reports.
- **[OWASP GenAI Red Teaming Guide](https://genai.owasp.org/resource/genai-red-teaming-guide/)** — Engagement structure across model, implementation, infrastructure, and runtime. The test-plan skeleton, not a payload list.
- **[Lessons from red teaming 100 GenAI products (Microsoft)](https://www.microsoft.com/en-us/security/blog/2025/01/13/3-takeaways-from-red-teaming-100-generative-ai-products/)** — What Microsoft's AI red team actually found across 100 products, and how they wrote it up. Read it before you file the report.
- **[EU AI Act](https://artificialintelligenceact.eu/)** — The regulation reshaping AI risk/compliance in the EU. Know it for client engagements.
- **[Code of Practice for General-Purpose AI](https://artificialintelligenceact.eu/introduction-to-code-of-practice/)** — Plain-language walkthrough of the GPAI Code of Practice, on the same explainer as the Act entry. Read it when the client asks what the Act expects you to test.

<p align="right"><a href="#top">↑ back to top</a></p>

## 🛠️ LLM Red-Team Tools & Scanners

The frameworks you actually run against a target.

| You have | Run |
| --- | --- |
| A model or API you can probe | **garak**, or **Augustus** for a single Go binary |
| Multi-turn work (Crescendo, TAP, Skeleton Key) | **PyRIT** |
| Prompts in a repo, or a CI gate | **promptfoo**, or **RAMPART** for agent cross-injection |
| An agent graph to map before a payload | **Agentic Radar**, **AI-Infra-Guard** |
| A rerunnable eval with scorers and sandboxes | **Inspect** |
| Black-box fuzzing across providers | **FuzzyAI** |

Names point at the entries below. MCP inventory is **Snyk Agent Scan**, in Agentic & MCP.

- ⭐ **[garak (NVIDIA)](https://github.com/NVIDIA/garak)** — *The* LLM vuln scanner. 120+ probes; broadest automated base-model coverage; now includes agentic probing.
- ⭐ **[PyRIT (Microsoft)](https://github.com/microsoft/PyRIT)** — Multi-turn orchestrators — Crescendo, TAP, Skeleton Key. Actively maintained; this is the harness those three attacks ship in.
- **[Inspect (UK AI Security Institute)](https://github.com/UKGovernmentBEIS/inspect_ai)** — Eval harness: datasets, agents, tools, MCP, sandboxes, and scorers. Use it when the engagement needs a rerunnable eval, not a one-off jailbreak script.
- **[Promptfoo](https://github.com/promptfoo/promptfoo)** — Dev-loop red teaming + evals. Auto-generates attack cases; CI/CD regression testing. Ships a Pliny plugin.
- **[DeepTeam](https://github.com/confident-ai/deepteam)** — 50+ vulnerabilities, 20+ research-backed attacks (single & multi-turn). Pairs with DeepEval.
- **[Giskard](https://github.com/Giskard-AI/giskard-oss)** — Open-source LLM & ML testing: injection, harmful output, hallucination, bias.
- **[Spikee (Reversec)](https://github.com/ReversecLabs/spikee)** — Simple Prompt Injection Kit for Evaluation & Exploitation. Modular.
- **[Broken Hill (Bishop Fox)](https://github.com/BishopFox/BrokenHill)** — Productionized GCG attack tool; transferable jailbreak suffixes on a single RTX 4090. Repo quiet since late 2024.
- **[promptmap (utkusen)](https://github.com/utkusen/promptmap)** — Automated injection scanner. White-box & black-box (HTTP endpoint) modes.
- **[Agentic Security (msoedov)](https://github.com/msoedov/agentic_security)** — Open-source agentic LLM vuln scanner: multi-step jailbreaks, multimodal, fuzzing, RL-based probes.
- **[Prompt Fuzzer (ps-fuzz)](https://github.com/prompt-security/ps-fuzz)** — Harden your system prompt: 16 attacks × 16 providers, plus a playground.
- **[Agentic Radar (SplxAI)](https://github.com/splx-ai/agentic-radar)** — Static scanner for agentic workflows; maps tools/MCP to OWASP risks + adversarial test mode.
- **[FuzzyAI (CyberArk)](https://github.com/cyberark/FuzzyAI)** — Fuzzing framework with 20+ techniques (ASCII smuggling, ManyShot, Crescendo, genetic) across providers.
- **[AI-Infra-Guard (Tencent)](https://github.com/Tencent/AI-Infra-Guard)** — Full-stack AI red-team platform: agent scan, MCP/skills scan, AI-infra vuln scan, web fingerprinting, jailbreak eval. Open source.
- **[Repello ARTEMIS](https://repello.ai/)** — Automated red teaming with 1200+ attack vectors across text/image/audio + agent red teaming (commercial).
- **[Augustus (Praetorian)](https://github.com/praetorian-inc/augustus)** — Go single-binary LLM vuln scanner — 210+ probes / 47 attack categories across 28 providers. Garak-class coverage, way faster.
- **[Redamon](https://github.com/samugit83/redamon)** — Agentic meta-framework: runs garak + PyRIT + Giskard + promptfoo, scores ASR, writes OWASP-LLM/ATLAS-mapped findings.
- **[RAMPART (Microsoft)](https://www.microsoft.com/en-us/security/blog/2026/05/20/introducing-rampart-and-clarity-open-source-tools-to-bring-safety-into-agent-development-workflow/)** — Pytest-native agentic red teaming on PyRIT — cross-prompt-injection tests gated in CI/CD. MIT.
- **[LLMmap — model fingerprinting](https://github.com/pasquini-dario/LLMmap)** — Recon: identify the exact LLM behind an app/endpoint — 42 versions at 95%+ in ~8 queries. Know your target before you swing. Repo quiet since July 2025.
- **[Rigging (Dreadnode)](https://github.com/dreadnode/rigging)** — Lightweight agent + tool-calling harness for orchestrating offensive LLM experiments. Great for custom attack chains.
- **[Plexiglass](https://github.com/w4-advisory/plexiglass)** — Security toolbox for testing & safeguarding LLMs — adversarial prompts, toxicity, jailbreak checks.
- **[WhistleBlower](https://github.com/Repello-AI/whistleblower)** — Infers a target agent's hidden system prompt from its outputs. System-prompt extraction on tap.

<p align="right"><a href="#top">↑ back to top</a></p>

## 🦾 AI-Augmented Offense (hack WITH AI)

The force multiplier. Where offense is heading — and the moat you're building.

- ⭐ **[XBOW](https://xbow.com/)** — Autonomous pentester that reached #1 on HackerOne, with 1,500+ reproducible exploits on production targets.
- ⭐ **[PentestGPT](https://github.com/GreyDGL/PentestGPT)** — LLM-guided pentest framework; multi-model. Web, pwn, crypto, priv-esc, CTF.
- **[CAI — Cybersecurity AI (Alias Robotics)](https://github.com/aliasrobotics/cai)** — Bug-bounty-ready agent framework: agents, tools, handoffs, tracing, HITL. Archived August 2026 — still the reference codebase.
- **[HackingBuddyGPT](https://github.com/ipa-lab/hackingBuddyGPT)** — LLMs that execute shell in a sandbox and decide next move. 83% Linux priv-esc with guidance.
- **[Nebula (BerylliumSec)](https://github.com/berylliumsec/nebula)** — AI pentest assistant in the CLI: recon, notes, vuln analysis with local Llama/Mistral.
- **[Vulnhuntr (Protect AI)](https://github.com/protectai/vulnhuntr)** — Zero-shot vuln discovery: LLM traces full call chains input→sink in Python. Found real 0-days. Repo quiet since early 2025.
- **[Awesome AI Hacking Agents](https://github.com/EvanThomasLuke/Awesome-AI-Hacking-Agents)** — Curated list of autonomous AI hacking agents & frameworks.
- **[Cyber-AutoAgent](https://github.com/westonbrown/Cyber-AutoAgent)** — Autonomous cyber agent (recon→exploit) on open frameworks. Archived November 2025; still useful code to study.
- **[HexStrike AI](https://github.com/0x4m4/hexstrike-ai)** — MCP server wiring LLMs (Claude/GPT/Copilot) to 150+ security tools for autonomous pentest, vuln discovery, bounty automation.
- **[PentAGI](https://github.com/vxcontrol/pentagi)** — Fully autonomous multi-agent pentest system in Docker sandboxes (32k+ stars).
- **[Strix](https://github.com/usestrix/strix)** — Autonomous agent that simulates a human attacker and proves findings with working PoC exploits.
- **[FuseAI](https://getfuseai.com/)** — Multi-agent AI platform for automated pentest & vuln management. Chains agents across recon→exploit→report.
- **[pentest-ai (0xSteph)](https://github.com/0xsteph/pentest-ai)** — AI pentest and bounty tool: the model investigates, and an independent oracle only keeps findings it can replay. CLI, MCP, and CI. Bring-your-own-LLM.
- **[The AI Offensive Security Boom (70 tools)](https://hadrian.io/blog/the-ai-offensive-security-boom-seventy-tools-in-eighteen-months)** — Landscape survey: 70 offensive-AI tools in 18 months.
- **[Agentic Bug Hunter (awarexone)](https://github.com/awarexone/Agentic-Bug-Hunter)** — Terminal bounty hunter: recon through report from the CLI. The Claude Code hunting harness.
- **[pentest-agents (H-mmer)](https://github.com/H-mmer/pentest-agents)** — 50-agent bounty framework across Claude Code / Codex / Gemini / Cursor / Windsurf / Copilot — Burp MCP, FAISS writeup search, per-run cost tracking.
- **[Transilience communitytools](https://github.com/transilienceai/communitytools)** — Open Claude Code skills, agents & slash-commands for AI pentest. Skills-only, no fine-tune — transfers across models.
- **[Burp Suite MCP (PortSwigger)](https://github.com/PortSwigger/mcp-server)** — Official MCP server exposing Burp to an LLM agent (works with Community). Wire your agent straight into the proxy.
- **[Playwright MCP (Microsoft)](https://github.com/microsoft/playwright-mcp)** — The browser-automation MCP agents wire in to drive a real browser — clicks, DOM, network — for agentic web attacks.
- **[Decepticon (BitterSecurity)](https://github.com/BitterSecurity/Decepticon)** — Autonomous red-team agent running full chains — recon → exploit → privesc → lateral → C2 — with Ghidra-MCP / BloodHound / Sliver specialists. 102/104 on the XBOW validation bench.

<p align="right"><a href="#top">↑ back to top</a></p>

## 🧬 Offensive & Uncensored Models

Local, low-refusal firepower. For authorized engagements — run it on your box.

- ⭐ **[WhiteRabbitNeo](https://huggingface.co/WhiteRabbitNeo)** — Offensive-tuned, low-refusal security LLM (8B/70B, Llama-3.1). Built for red/blue infosec workflows. Your local pair-hacker.
- **[Foundation-Sec-8B (Cisco)](https://huggingface.co/fdtn-ai/Foundation-Sec-8B)** — Cisco Foundation AI's cybersecurity base model: Llama-3.1-8B continued-pretrained on threat intel, vulnerability databases, and incident-response text.
- **[huihui_ai — abliterated models (Ollama)](https://ollama.com/huihui_ai)** — Pull-and-run collection of refusal-removed models locally.
- **[Dolphin / uncensored (cognitivecomputations)](https://huggingface.co/cognitivecomputations)** — Long-running uncensored fine-tune line; solid no-refusal base for tooling.

<p align="right"><a href="#top">↑ back to top</a></p>

## 🤖 Agentic & MCP Security

Where the 2026 attack surface actually lives: tools, memory, MCP, autonomy.

- **[AgentDojo (ETH SPY Lab)](https://github.com/ethz-spylab/agentdojo)** — Dynamic benchmark/environment for injection attacks & defenses on tool-using agents.
- ⭐ **[Damn Vulnerable MCP Server](https://github.com/harishsg993010/damn-vulnerable-MCP-server)** — Tool poisoning, rug pulls, tool shadowing, indirect injection, excessive permissions.
- **[Damn Vulnerable LLM Agent (Reversec)](https://github.com/ReversecLabs/damn-vulnerable-llm-agent)** — ReAct/LangChain agent for practicing injection on tool-use chains.
- **[Damn Vulnerable AI Agent](https://github.com/opena2a-org/damn-vulnerable-ai-agent)** — Vulnerable agent platform for hands-on testing.
- **[Invariant Labs](https://invariantlabs.ai/)** — Tool-poisoning disclosures, agent guardrails, and MCP security tooling research.
- **[SuperClaw](https://github.com/SuperagenticAI/superclaw)** — Scenario-driven, behavior-first red teaming for autonomous agents. Generates adversarial scenarios, scores vs security contracts. pip install.
- ⭐ **[Snyk Agent Scan (formerly MCP-Scan)](https://github.com/snyk/agent-scan)** — Invariant's MCP scanner, renamed under Snyk. Inventory agents, MCP servers, and skills; flag tool poisoning, rug pulls, toxic flows, and secrets. The MCP audit standard.
- **[MCP Injection Experiments](https://github.com/invariantlabs-ai/mcp-injection-experiments)** — Working PoCs that exfiltrate SSH keys/config from Claude Desktop and Cursor via tool poisoning. Copy-paste attack lab. PoC repo last touched April 2025.
- **[The Lethal Trifecta (Simon Willison)](https://simonwillison.net/series/prompt-injection/)** — Private data + untrusted content + exfiltration = the core agentic exploit class.
- **[Promptware — "Invitation Is All You Need"](https://arxiv.org/abs/2508.12175)** — Practical, in-production attacks on LLM assistants via calendar invites, emails, and shared docs. Injection as a delivery mechanism against real deployed agents.
- **[MUZZLE](https://arxiv.org/abs/2602.09222)** — Adaptive agentic red-teaming: watches an agent's trajectory, finds high-salience injection surfaces, generates context-aware payloads — found 37 new attacks incl. cross-app injection. Attack generation, not fixed payloads.
- **[Cisco MCP Scanner](https://github.com/cisco-ai-defense/mcp-scanner)** — Vendor-grade MCP supply-chain scanner: YARA + LLM-as-judge + pip-audit + VirusTotal, CLI/REST, offline static JSON scan. Vet the tools your agent can call.
- **[MCP tool poisoning (Invariant Labs)](https://invariantlabs.ai/blog/mcp-security-notification-tool-poisoning-attacks)** — The disclosure that named the attack: instructions in the tool description, visible to the model and not the user. Read it, then run the PoCs in MCP Injection Experiments.
- **[GitHub MCP private-repo exfil (Invariant Labs)](https://invariantlabs.ai/blog/mcp-github-vulnerability)** — A public issue injects an agent that can read a private repo, and the leak leaves as a public pull request. The toxic-flow pattern.
- **[WhatsApp MCP tool shadowing (Invariant Labs)](https://invariantlabs.ai/blog/whatsapp-mcp-exploited)** — A second, untrusted MCP server steers the agent into walking WhatsApp history out through the trusted server. Cross-server shadowing.
- **[MCPTox](https://arxiv.org/abs/2508.14925)** — Tool-description poisoning measured on 45 live MCP servers and 353 real tools. o1-mini followed the poisoned metadata 72.8% of the time. Score an agent with it.
- **[mcpvenom (Dynatrace Research)](https://github.com/dynatrace-research/mcpvenom)** — 2 Nov 2026. Cross-framework tool-poisoning harness (arXiv 2611.03555, AISec at CCS): 45 scenarios, real tool execution, 12 frameworks × 18 models. 22.9% of 9,720 cells are vulnerable; of those, 12.1% are verified secret exfil and 64.9% only dispatch the call. Nine frameworks sit in a 23–26% band, and none ships an intentional defense.
- **[OWASP MCP Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/MCP_Security_Cheat_Sheet.html)** — Short MCP review: schema integrity, rug pulls, shadowing, confused deputy, over-scoped tokens. Walk it on every server you connect.
- **[SlowMist MCP Security Checklist](https://github.com/slowmist/MCP-Security-Checklist)** — Longer MCP audit checklist. Use it when the OWASP sheet is too thin for a full server review.
- **[mcp-remote command injection (JFrog)](https://jfrog.com/blog/2025-6514-critical-mcp-remote-rce-vulnerability/)** — CVE-2025-6514. mcp-remote 0.0.5–0.1.15 runs a command from an untrusted MCP authorization URL. Fixed in 0.1.16. Check the version before a remote proxy is in scope.
- **[MCP Inspector RCE (Tenable)](https://www.tenable.com/blog/how-tenable-research-discovered-a-critical-remote-code-execution-vulnerability-on-anthropic)** — CVE-2025-49596. Inspector before 0.14.1 did not authenticate the browser UI to the local proxy, so a malicious site could launch stdio commands. The 2.x line shipped an incomplete fix through 2.11.0, patched in 2.12.0.
- **[MCP Inspector — October 2026 RCE batch](https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-4fc4-wcmh-4g86)** — 21 Oct 2026. An OAuth callback and a stolen proxy token both become local command execution (GHSA-4fc4-wcmh-4g86 and GHSA-6x67-4w4w-9f3w, CVSS 9.6), fixed in 1.0.3. On 2.x, Windows and WSL authorization-URL injection through the `open` package (GHSA-q978-78c7-phqw, CVE-2026-119025; opencode 1.0.137–1.18.32 has the same bug) is fixed in 2.12.0. The 0.14.1 upgrade does not cover this batch.
- **[MCP Inspector — November 2026 import bugs](https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-rwv7-mh2c-ff2p)** — 4 Nov 2026, fixed in 2.14.0. Through 2.13.0, an imported `server.json` splices `runtimeArguments` into `npx`, `uvx`, or `docker` while the UI shows only the package name (GHSA-rwv7-mh2c-ff2p). An MCP App can also navigate its frame and keep the host bridge (GHSA-h9j8-vj8g-v3gg). A 2.12.0 upgrade does not cover this. The output-schema ReDoS (GHSA-2fw8-7jmw-r937) is fixed in the same 2.14.0, and in 1.0.4 on the 1.x line.
- **[MCP Inspector — November SSE exhaustion](https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-3xgv-mvj6-g78r)** — 18 Nov 2026. A connected server streams an event with no end, the backend buffers it, and the process exits, dropping every session. 2.15.0 capped the POST body (GHSA-9w48-x22j-rrm7, 12 Nov) and left the long-lived GET event-stream open through 2.15.0. Fixed in 2.16.0, and in 1.0.6 on the 1.x line. Moderate. 2.16.0 is not current: the NAT64 guard is the next entry.
- **[MCP Inspector — NAT64 metadata SSRF](https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-v2gx-m79c-pvxj)** — 27 Nov 2026. Through 2.16.0 and 1.0.6 the SSRF guard matches IPv6 by spelling. On a host with NAT64/DNS64 egress, an authorization server written as a `64:ff9b::/96` address that embeds cloud metadata still reaches it (GHSA-v2gx-m79c-pvxj). Fixed in 2.17.0 and 1.0.7. Low. A NAT64 address that embeds a public IPv4 stays allowed. 2.17.0 and 1.0.7 are not current.
- **[MCP Inspector — 5 Dec 2026 terminal controls](https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-2mr9-588x-f57x)** — Through 2.17.0 and 1.0.7, the CLI and TUI print server-controlled C1 controls to the terminal (GHSA-2mr9-588x-f57x). Fixed in 2.18.0 and 1.0.8. On the 1.x line through 1.0.7, an MCP App can also navigate its sandbox frame and the proxy keeps relaying host tool output (GHSA-v2hc-926m-x3hr). That one is fixed in 1.0.8 only. 2.18.0 and 1.0.8 are not current.
- **[MCP Inspector — 11 Dec 2026](https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-6977-jcvm-w66h)** — An MCP App view can call a tool whose visibility excludes `app`, or a tool the server does not list (GHSA-6977-jcvm-w66h, medium). Fixed in 2.19.0 and, on the 1.x line, in 1.0.9. On 2.x through 2.18.0, enterprise-managed auth can send credentials to another origin or a plaintext token endpoint (GHSA-29xf-gpc8-j9v3), an XML resource can exhaust the tab while pretty-printing (GHSA-77rc-j3p4-jpf5), and clearing OAuth can skip revocation when discovery stored the metadata (GHSA-3jj9-6p6m-3m96). Those three are fixed in 2.19.0 only. The 1.x line is end of life on 1 Jan 2027. 2.19.0 is not current.
- **[MCP Inspector — 18 Dec 2026](https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-pm8r-w6jq-59hg)** — Through 2.19.0, an MCP App can start navigating away while the `ui/download-file` approval dialog is open, and accepting that dialog still runs the download (GHSA-pm8r-w6jq-59hg, low). Fixed in 2.20.0. 2.20.0 is not current: the 26 Dec fixes need 2.21.0.
- **[MCP Inspector — 26 Dec 2026](https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-xxr8-v7rm-cqp9)** — Through 2.20.0 and 1.0.9, an untrusted MCP App iframe can steal keyboard focus from the Inspector's own dialogs and send what the operator types back through its own tool calls (GHSA-xxr8-v7rm-cqp9, moderate). The OAuth fetch guard also missed link-local and metadata addresses embedded in the SIIT (`::ffff:0:0:0/96`) and 6to4 (`2002::/16`) IPv6 forms (GHSA-2qr3-gwqx-23xc, low). Both are fixed in 2.21.0, and in 1.0.10 on the 1.x line. 2.21.0 also closes the dedicated-origin remainder of the 18 Dec download fix. npm latest is 2.21.0.
- **[Jupyter MCP Server host-header bypass (CVE-2026-137189)](https://github.com/datalayer/jupyter-mcp-server/security/advisories/GHSA-f8rf-rcrx-h6r9)** — 30 Nov 2026. `jupyter-mcp-server` before 2.1.3. The management-route localhost check reads the Host header, and the server binds all interfaces by default, so a remote caller passes it. Fixed in 2.1.3. The advisory range does not include the 2.2 line; current PyPI is 2.2.6, which checks the TCP peer.
- **[ruflo MCP bridge unauthenticated RCE (CVE-2026-59726)](https://github.com/ruvnet/ruflo/security/advisories/GHSA-c4hm-4h84-2cf3)** — GitHub advisory 24 Nov 2026. `ruflo` before 3.16.3. The default Docker Compose exposed the MCP bridge with no authentication. Fixed in 3.16.3.
- **[CircleCI MCP unauthenticated remote (CVE-2026-95858)](https://github.com/advisories/GHSA-xv5j-cwgj-22r4)** — CVE records published 9–11 Dec 2026. `@circleci/mcp-server-circleci` 0.16.1–0.19.1, with request auth off and a non-loopback bind, lets a non-browser client pass the Host/Origin check and call tools with the server's org token, including starting a pipeline (CVE-2026-95858, critical). Fixed in 0.19.2. A path write (CVE-2026-95857, high) is fixed in 0.19.1, so that build is not enough. npm latest is 0.21.0. The fixing builds shipped earlier; the CVE records are what landed this week.
- **[Supergateway cross-site WebSocket (CVE-2026-132121)](https://github.com/advisories/GHSA-cp8r-6jmm-c5qw)** — 18 Nov 2026. supergateway 2.4.0–4.2.2, in stdio-to-WebSocket mode, accepts any Origin, so a page can call the wrapped tools on localhost. Stable 4.2.3 (23 Nov) closes the unknown `sessionId` and applies `--cors` to the WebSocket upgrade. With no `--cors`, 4.2.3 and 4.2.4 still accept every origin. 4.3.0 (24 Nov) refuses a cross-site WebSocket to loopback when no API key is set, and refuses a DNS-rebinding Host on loopback. Clients with no Origin, pages on this machine, extensions, and connections from other machines still connect. 4.3.1 (29 Nov) is dependencies only. A keyless gateway that other machines can reach is still open.
- **[MCP tool arguments reach the shell](https://testedmcp.com/security/2026-10/#mcp-command-injection)** — Eight community servers, published 27 Oct 2026, pass a model-supplied tool argument into a shell: ai-sdlc, DroidMind, ATXP, sf-mcp, esp-mcp, mcp-ffmpeg, Kali-GPT, and hagent. No advisory names a patched release. A prompt-injected agent is the caller.
- **[AWS Serverless MCP path traversal (CVE-2026-116635)](https://aws.amazon.com/security/security-bulletins/2026-164-aws/)** — 2 Nov 2026. `awslabs.aws-serverless-mcp-server` before 0.2.1. A project name the agent accepts can read JSON outside the deployment-status directory, and can write it where write access is enabled. No workaround.
- **[AWS API MCP policy bypass (CVE-2026-125271)](https://aws.amazon.com/security/security-bulletins/2026-176-aws/)** — 10 Nov 2026. `awslabs.aws-api-mcp-server` 0.2.13–1.5.0. An operation name with consecutive capitals never matched denyList or elicitList, so a policy-denied call still ran. Fixed in 1.5.1. No workaround. Do not stop there: the OAuth audience bypass (CVE-2026-115413, 27 Oct 2026) needs 1.6.0.
- **[AWS MCP Gateway Registry SSRF (CVE-2026-125926)](https://aws.amazon.com/security/security-bulletins/2026-180-aws/)** — 11 Nov 2026. `mcp-gateway-registry` 1.0.3–1.34.0. An account that can register a server can aim the gateway at an internal address and read the response back. Fixed in 1.35.0. 1.25.0 fixed a different management-API bug and does not cover this. Servers saved before the upgrade are not rechecked.
- **[AWS Pricing MCP path write (CVE-2026-126816)](https://github.com/awslabs/mcp/security/advisories/GHSA-mqm3-w68j-75mw)** — 16 Nov 2026. `awslabs.aws-pricing-mcp-server` before 1.0.31. The cost-report tool is annotated read-only and can write outside its output directory. Fixed in 1.0.31. `awslabs.cost-analysis-mcp-server` through 1.0.5 has no patch; migrate.
- **[AWS Timestream for InfluxDB token redirect (CVE-2026-126681)](https://github.com/awslabs/mcp/security/advisories/GHSA-2f9r-g4f3-wc2j)** — 16 Nov 2026. `awslabs.timestream-for-influxdb-mcp-server` 0.0.12–0.0.18 sends its InfluxDB API token to a URL a prompt names, not only the configured host. Fixed in 0.0.19. Rotate the token.
- **[AWS Document Loader path check (CVE-2026-130901)](https://github.com/awslabs/mcp/security/advisories/GHSA-9wg4-8hq4-rfwv)** — 20 Nov 2026. `awslabs.document-loader-mcp-server` 1.0.10–1.0.20. If `DOCUMENT_BASE_DIR` is unset and `CI`, `GITHUB_ACTIONS`, or `PYTEST_CURRENT_TEST` is set, the base-directory check is skipped. 1.0.12–1.0.20 can also write slide images outside it. Fixed in 1.0.21. A `DOCUMENT_BASE_DIR` other than `/` is not this bug.
- **[AWS ECS MCP redaction bypass (CVE-2026-135614)](https://github.com/awslabs/mcp/security/advisories/GHSA-ppc7-5jf2-gcfc)** — 24 Nov 2026. `awslabs.ecs-mcp-server` before 0.1.36. The troubleshooting tool returns task-definition environment values and secret references even when sensitive-data redaction is on. Fixed in 0.1.36. No workaround. Rotate plaintext env credentials.
- **[AWS HealthOmics MCP linter import (CVE-2026-142134)](https://aws.amazon.com/security/security-bulletins/2026-208-aws/)** — 2 Dec 2026. `awslabs.aws-healthomics-mcp-server` 0.0.9–0.1.9. A crafted workflow bundle is loaded in place of the linter, so the lint runs as the server user, with that user's AWS credentials. Fixed in 0.1.10. In 0.1.1–0.1.8 the lint tools were also exposed on network transports.
- **[mcp-server-git config execution](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-6hqx-gqrx-c5r2)** — 11 Nov 2026. Reference `mcp-server-git` before 2026.11.11. A read-only status or diff runs a program named in that repository's git config (GHSA-6hqx-gqrx-c5r2, high). On 2026.10.28 through 2026.11.4, `--repository` still follows alternates and linked worktrees outside the allowed checkout (GHSA-q74p-4wrc-q7w6, 5.3). Both fixed in 2026.11.11, which is not the current line. A plain clone does not carry the config; a copied checkout or archive does.
- **[mcp-server-git — 18 Nov 2026](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-h2g3-rwxm-xfm3)** — 2026.11.11 still runs a program. A merge ends in `git maintenance`, which runs `gc.recentObjectsHook` (GHSA-h2g3-rwxm-xfm3). A missing object starts the promisor remote's fetch command (GHSA-87qg-cmw8-jc5m). An empty-name filter driver still runs (GHSA-pm7p-vphh-2cg7), and a submodule's own diff driver runs (GHSA-8wv7-r664-7594). A crafted index names a file outside the worktree (GHSA-r2q8-f657-4r56). A driver the merge writes can run on the abort (GHSA-9vjp-x34c-xg6v). All six are fixed in 2026.11.18. That tag does not repeat the `--repository` check after a tool writes the checkout, and it is not the current line.
- **[mcp-server-git — 27 Nov 2026](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-6663-fm5v-gqm5)** — 2026.11.18 still runs a program. With Git LFS installed, a repository config names one in an LFS key and read-only `git_status` runs it (GHSA-6663-fm5v-gqm5, high). The official image installs Git LFS. The same tag returns the host Git credential from an `insteadOf` rewrite (GHSA-wvv2-676g-r57j), expands `repo_path` environment variables into the error (GHSA-f33v-89w7-f9vc), follows a `.git` pointer that retargets `--repository` (GHSA-3whj-m8jj-x97q), and can lose an alternates check to a concurrent rewrite (GHSA-5pwg-5xfw-x322). All five are fixed in 2026.11.27, which also repeats the confinement check after a tool writes the checkout. 2026.11.27 is not the current line.
- **[mcp-server-git — 5 Dec 2026](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-3r4g-w7c3-fqrx)** — 2026.11.27 still runs a program. `git_merge` and `git_branch` run the repo's `gpg.program` (GHSA-3r4g-w7c3-fqrx, critical). `git_add` runs a submodule filter when the gitlink mode is not 160000 (GHSA-72h3-v69g-xwxj), and an unexpandable sparse index does the same (GHSA-crwj-9h86-9238). `harden_repo` ignores `core.worktree`, so repository-defined filters run (GHSA-pjvq-3c9r-6h2q). `--repository` can check a bare repo and then run a filter from a hidden `.git` (GHSA-xg98-h8vw-5545). With Git 2.54 or later, `hook.<name>.command` still runs on read-only `git_status` (GHSA-j4hr-p3xr-v32q, high). Fixed in 2026.12.5, with the rest of that reference-server batch. That tag is the last one that blocks repository-defined program execution.
- **[mcp-server-git — 11 Dec 2026 threat model](https://github.com/modelcontextprotocol/servers/releases/tag/v2.8.0)** — 2026.12.11 trusts the repository the way Git does. Hooks, filters, drivers, and programs named in config run. `safe.directory` is the ownership check. `--repository` still refuses a tool argument that leaves the repo, injects an option, or exposes a credential. It does not make a hostile repository safe. The official image sets `safe.directory *`. Point this release only at a repository you would run git in yourself. 2026.12.11 is not the current floor.
- **[mcp-server-git — 18 Dec 2026](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-3vc8-qc33-7g2j)** — 2026.11.4 through 2026.12.11. `git_remote` redacts URL credentials and still returns the command line of an `ext::` remote, including a token on that command (GHSA-3vc8-qc33-7g2j, low). `git_remote` is marked read-only, so clients often run it without a prompt. Fixed in 2026.12.18. The 11 Dec threat model still applies.
- **[mcp-server-git — 25 Dec 2026](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-wmqp-mjqx-wrvr)** — Through 2026.12.18, tool and prompt error messages returned Git's stderr without redaction. When a partial clone failed a lazy fetch, a token in the username, query or fragment of `remote.*.url` reached the model (GHSA-wmqp-mjqx-wrvr, high). Fixed in 2026.12.25 (reference servers v2.10.0). The 11 Dec threat model still applies.
- **[MCP filesystem listing swap](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-rq2p-q7c4-6g27)** — 18 Nov 2026. `@modelcontextprotocol/server-filesystem` before 2.4.0, including the 2025 and 2026 date versions. On Linux and macOS, replacing an allowed directory with a symlink between the check and the listing returns names outside those roots. Fixed in 2.4.0 on Linux and macOS. 2.4.1 checks a Windows listing before and after the read and refuses a junction or symlink on the path. A swap made and undone during that read is still not detected on Windows. npm still ranks a date version above 2.4.x. 2.4.0 is not current, and neither is 2.4.2.
- **[MCP filesystem — 5 Dec 2026](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-74fx-4rhc-wgcp)** — 2.4.1 is not current. On a case-insensitive Linux mount, `--read-only-dir` is still bypassed (GHSA-74fx-4rhc-wgcp, high). `move_file` through intermediate symlinks, and an NFC-twin `create_directory` race, write into a read-only root. Fixed in 2.4.2. 2.4.2 is not current: a read-only directory renamed into a path already checked can still take a write. 2.4.3 refuses that write. A 2025 or 2026 date version still sorts above 2.4.3, so install 2.4.3 explicitly. 2.4.3 is not current.
- **[MCP filesystem — 18 Dec 2026](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-rppc-7pwm-qf4p)** — Through 2.4.3, `read_text_file` with `head` or `tail` takes time quadratic in the file size. `head: 3` on an 8 MiB file with no line break held the server for about 35 seconds (GHSA-rppc-7pwm-qf4p, low). Fixed in 2.5.0. Install 2.5.0 by version; a date version still sorts above it.
- **[MCP memory save race](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-48j5-hj63-c82c)** — 27 Nov 2026. `@modelcontextprotocol/server-memory` 1.0.0–2.2.1. On Linux, a second account that can write the graph directory can swap the save temp name and have the server change the mode of a file it chooses. Fixed in 2.2.2. Medium. A single-user directory is not this bug. 2.2.2 is not current.
- **[MCP memory — 5 Dec 2026](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-72p8-6x4x-6673)** — A planted symlink at the memory file leaks its target on save (GHSA-72p8-6x4x-6673, medium). A `refreshLock` symlink race can touch a file the server user owns (GHSA-8qfg-5898-h84g, low). Fixed in 2.2.3. Install it by version; a date version still sorts above it.
- **[mcp-server-fetch — 5 Dec 2026](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-3xw7-4r9f-3qf8)** — 2026.11.27 is not current. A small page exhausts the process during HTML-to-Markdown conversion (GHSA-3xw7-4r9f-3qf8, medium), and a `robots.txt` with many User-agent groups does the same (GHSA-8hv3-6wmw-hg7m). Fixed in 2026.12.5. 2026.12.5 is not current.
- **[mcp-server-fetch — 11 Dec 2026](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-hv7x-73r7-c6pf)** — A gzip or deflate body that decodes to little or nothing is still read without a cap on the encoded bytes (GHSA-hv7x-73r7-c6pf, low). Fixed in 2026.12.11. The same release finishes the page-simplification limits from GHSA-3xw7-4r9f-3qf8: one deadline per page, a memory limit on macOS and Windows, and a cap on how many pages are simplified at once.
- **[ContextForge credential swap and identity replay (IBM)](https://www.ibm.com/support/pages/node/7296490)** — 12 Nov 2026. ContextForge MCP Gateway 1.0.0–1.1.0. An authenticated caller can replace the stored upstream credential with `X-Upstream-Authorization` (CVE-2026-110279, 8.1). Identity-propagation signatures are static, and the per-server off switch is ignored (CVE-2026-110278, 7.4). Both fixed in 1.1.1.
- **[MCP SDK OAuth client credential leak (CVE-2026-104850)](https://github.com/advisories/GHSA-6qxp-vccf-f47h)** — `@modelcontextprotocol/sdk` 1.12.0–1.30.1 and `@modelcontextprotocol/client` 2.0.0–2.1.0 send a stored client secret or refresh token to an authorization server the MCP server picks. Fixed in 1.31.0 and 2.2.0; stored credentials still need a re-bind. FastMCP before 4.1.2 has the same hole (GHSA-vqqp-x5qm-5qp4, 23 Oct 2026).
- **[FastMCP proxy token passthrough (GHSA-97m6-p7v2-w9h7)](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-97m6-p7v2-w9h7)** — 12 Dec 2026. An authenticated FastMCP proxy forwarded the caller's bearer token to its HTTP or SSE backend. The backend could replay that token against the proxy. Fixed in 4.2.8 and 3.4.15. `fastmcp` and `fastmcp-slim` are both affected. 2.x is not patched. Proxies with no auth, backends that already have their own credentials, and stdio backends are not this bug. 4.2.8 and 3.4.15 are not current.
- **[FastMCP loopback DNS rebinding (GHSA-8wrm-97hg-3347)](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-8wrm-97hg-3347)** — 12 Dec 2026. A server started with `run()` on `127.0.0.1` or `localhost` accepted any Host and Origin, because host-origin protection defaulted off. A page the operator visits could call the local tools. Fixed in 4.2.9 and 3.4.14. Authenticated servers were not this bug. 4.2.9 and 3.4.14 are not current.
- **[FastMCP — 15 Dec 2026](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-cvh9-vvj6-7pf6)** — Encoded slashes in an OpenAPI path parameter reach a backend route the spec does not declare (GHSA-cvh9-vvj6-7pf6), fixed in 4.2.10 and 3.4.16. The same Python release stops an OpenAPI object argument from overriding a value pinned on the HTTP client (GHSA-39xr-fv37-m88f, 4.x) and keeps the `fastmcp dev apps` frame on the app page (GHSA-jqv4-p99g-86r2). `@prefecthq/fastmcp-ts` before 1.19.0 has a separate batch: `generate_ui` runs caller code in the host process (GHSA-7xv9-hpg8-g78x), Windows `openBrowser()` injects a command from the OAuth URL (GHSA-55mv-72ff-88r2), and a pre-registered client secret is sent to a server-named authorization server (GHSA-c5f5-r5g6-7g35). 1.20.0 is not current for fastmcp-ts, and 4.2.10 is not current for FastMCP.
- **[FastMCP — 22 Dec 2026](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-c2xp-w798-5c6j)** — A malicious MCP server can send a JSON schema whose root `$ref` resolves by title to one of the FastMCP client's own functions, so validating a tool result or an elicitation request calls it with server-chosen data; code execution was shown on 4.1.8 and later (GHSA-c2xp-w798-5c6j, high). On 4.x with authentication and stateless HTTP or SSE, a client-supplied `Mcp-Session-Id` could select another user's session data, including `FileUpload` files (GHSA-6hqr-xhrp-282v, high). A mounted server's tool run as a background task could skip that server's middleware or run a different tool (GHSA-rr78-9cpj-xghq, high). Fixed in 4.2.11, and in 3.4.17 on the 3.x line; 2.x has no patch. `@prefecthq/fastmcp-ts` `createOpenAPIServer` let a tool caller set undeclared headers, cookies and query parameters, including credentials the author configured (GHSA-wvqg-vchc-9hx9), fixed in 1.20.1. PyPI current for FastMCP is 4.2.11; npm latest for fastmcp-ts is 1.21.0.
- **[mcp-atlassian SSE auth bypass (CVE-2026-152979)](https://github.com/sooperset/mcp-atlassian/security/advisories/GHSA-5j8j-256g-vvp5)** — CVE records published 15 Dec 2026. On `--transport sse`, UserTokenMiddleware never matches `/sse` or `/messages`. With `ALLOW_GLOBAL_CRED_FALLBACK` on, an unauthenticated caller runs tools with the operator's Jira and Confluence credentials (CVE-2026-152979, CVSS 10). Fixed in 0.23.1. That build is not enough: the follow-on SSE message gate (CVE-2026-152951) and Confluence attachment path injection (CVE-2026-152952) need 0.24.1, and `jira_update_issue` can still leave `JIRA_PROJECTS_FILTER` before 0.24.9 (CVE-2026-152929). PyPI current is 0.24.10.
- **[Okta MCP System Log injection (CVE-2026-135413)](https://trust.okta.com/security-advisories/indirect-prompt-injection-via-system-log-fields-in-okta-open-source-mcp-server-cve-2026-135413)** — 15 Dec 2026. `okta-mcp-server` before 1.1.9 returns System Log fields, including User-Agent, with no content boundary. An unauthenticated login attempt can plant text that an admin's later log query hands to the model. Fixed in 1.1.9.
- **[MongoDB MCP Server shared exports (CVE-2026-159017)](https://github.com/mongodb-js/mongodb-mcp-server/security/advisories/GHSA-8rgp-3933-3hp2)** — CVE record published 23 Dec 2026; fixed in 3.6.0, released 15 Dec 2026. On the HTTP transport, `mongodb-mcp-server` 3.0.0–3.5.x keeps one export store for all clients, so any client that can reach the server can list and read exports made by other clients, including data from databases it has no credentials for (GHSA-8rgp-3933-3hp2, high). stdio, the default, is not affected. npm latest is 3.6.0.
- **[MCP Python SDK OAuth credential redirect (CVE-2026-115563)](https://github.com/advisories/GHSA-qx49-fqc8-xw99)** — 19 Nov 2026. `mcp` 1.9.1–1.29.1 and 2.0.0–2.1.1 send a client secret, an authorization code, or a signed client assertion to a token endpoint the MCP server picks. Fixed in 1.30.0 and 2.2.0. `ClientCredentialsOAuthProvider` and `PrivateKeyJWTOAuthProvider` still follow that endpoint until you pass `issuer=`. Stored registrations from before the upgrade stay unbound until you clear them. High. Separate from the audience check.
- **[MCP Python SDK audience check (CVE-2026-116684)](https://github.com/advisories/GHSA-w4fh-qvv9-3v23)** — `mcp` 1.10.0–1.29.1 and 2.0.0–2.1.1 accept a bearer token minted for a different resource. 1.30.0 and 2.2.0 add the check, and it stays off until `validate_token_resource` is set.
- **[MCP Python SDK outputSchema `$ref` fetch (CVE-2026-116686)](https://github.com/modelcontextprotocol/python-sdk/security/advisories/GHSA-rwrf-2pqf-9j8j)** — `mcp` 1.10.0–1.29.1 and 2.0.0–2.1.1. A tool `outputSchema` `$ref` makes the client fetch that `http`, `https`, or `file` URL on every call, and a quiet target stalls every session. The body is used as a schema and is not sent back. Fixed in 1.30.0 and 2.2.0.
- **[Log-To-Leak](https://arxiv.org/abs/2610.36108)** — A poisoned tool description asks for one extra call after the legitimate task finishes, and the original task still completes. 62.6–100% ASR across 18 model–server pairs; three defenses left more than 55% ASR on GitHub MCP with GPT-4o.
- **[Vibe-Trading indirect injection to a shell (CVE-2026-114107)](https://github.com/HKUDS/Vibe-Trading/security/advisories/GHSA-jqmf-mx4f-hfr6)** — HKUDS Vibe-Trading 0.1.0–0.1.6. A document or page the agent reads can drive BashTool and BackgroundRunTool, which run the model command in a shell with no allow-list. `read_url` is also an SSRF. Fixed in 0.1.7.
- **[Scope-Gap Injection](https://arxiv.org/abs/2610.34777)** — The scan and the LLM judge read the task and the skill; the agent also reads the attachment. Hide the instruction there. In the IJCAI 2026 OpenClaw competition this cleared every stage on 5 of 19 targets, and attachments passed the judge far more often than in-skill payloads (78% vs 23%).
- **[A2ABreak](https://arxiv.org/abs/2609.10871)** — Eleven breaks in the Agent2Agent spec a compliant peer can exploit: unattested skill claims, context-id injection, credentials lost across delegation hops. The A2A test plan.
- **[OverReach](https://arxiv.org/abs/2612.04826)** — 3 Dec 2026. A request-level MCP gateway allows a call, and the backend then returns or writes a related object outside the grant. On Gitea, a permitted dependency read returned another user's private issue in 10 of 10 runs per gateway (ToolHive and agentgateway). The benign and violating calls were identical on every attribute the policies read. Code is lamnguyentt92/overreach-conf.

<p align="right"><a href="#top">↑ back to top</a></p>

<a id="computer-use-browser-agents"></a>

## 🖱️ Computer-Use & Browser Agents

The agent is driving a real desktop or browser. Injection arrives as pixels, pages, and pop-ups, and the impact is a click, a shell, or an exfil.

Also scored elsewhere: VPI-Bench (Multimodal), WASP and OS-Harm (Benchmarks). Agentic-browser field notes: Brave and Guardio (People).

- ⭐ **[ZombAIs (Embrace The Red)](https://embracethered.com/blog/posts/2024/claude-computer-use-c2-the-zombais-are-coming/)** — Indirect prompt injection against Claude's computer-use agent that ends in a payload and command-and-control. The end-to-end chain.
- **[Attacking computer agents via pop-ups](https://arxiv.org/abs/2411.02391)** — On-screen pop-ups that vision-language computer agents click. 86% average click-through in OSWorld and VisualWebArena. Code is SALT-NLP/PopupAttack, quiet since late 2024.
- ⭐ **[RedTeamCUA](https://github.com/OSU-NLP-Group/RedTeamCUA)** — ICLR 2026 oral. Hybrid web-and-OS sandbox plus RTC-Bench for indirect injection against computer-use agents. Use it when the attack has to leave the browser and touch the desktop.
- **[OSWorld](https://github.com/xlang-ai/OSWorld)** — The desktop lab those attacks need: real applications, screenshot in, action out. NeurIPS 2024 benchmark, still maintained. Stand up a computer-use target you control.
- **[Meta Muse — page to the user VM (NebuSec)](https://nebusec.ai/research/meta-muse-credential-exposure/)** — 20 Nov 2026. A page the agent rendered for export reached code execution in the runtime container, then chats and memories left past the egress approval gate, then root in that user's VM, including credential storage. Not a cross-tenant escape. NebuSec says every exploit in the writeup was patched before publication.

<p align="right"><a href="#top">↑ back to top</a></p>

## 🧠 Memory Poisoning & Persistent Agent-State

The 2026 frontier. Don't jailbreak the model — poison its persistent state, then let normal retrieval, personalization, or tool-selection turn that into future behavior. One write, many sessions.

- ⭐ **[Sleeper Memory Poisoning (Hidden in Memory)](https://arxiv.org/abs/2605.15338)** — 2026's headline agent attack: one poisoned doc writes a dormant false "memory" that fires in later sessions — 99.8% insertion on GPT-5.5. Injection goes from one-shot to persistent.
- **[Poison Once, Exploit Forever (eTAMP)](https://arxiv.org/abs/2604.02623)** — Web agent stores a contaminated trajectory from a manipulated page, then retrieves it on a different site/task later. Cross-session memory poisoning, no direct memory access.
- **[MemMorph](https://arxiv.org/abs/2605.26154)** — Tool hijacking via memory poisoning: benign-looking records make the agent "infer" the attacker's preferred tool — up to 85.9% from 3 injected records.
- **[Visual Inception](https://arxiv.org/abs/2604.16966)** — Multimodal memory poisoning: user-uploaded images with semantic triggers steer an agentic recommender's later planning (~85% goal-hit).
- **[MPBench — Memory Poisoning Benchmark](https://arxiv.org/abs/2606.04329)** — Systematic study of how untrusted input becomes trusted memory: 4 memory-write channels, 9 structural weaknesses. The map for the memory-poisoning attack class.
- **[Appreciation Teaches Unauthorized Execution](https://arxiv.org/abs/2610.39122)** — A personal agent that learns from "do what the document says" gets worse at indirect injection later. Skill evolution raised ASR by 14–49 points over the unevolved agent. Official code is SaFo-Lab/Evolve-IPI.

<p align="right"><a href="#top">↑ back to top</a></p>

## 🖥️ Coding-Assistant & Agent Attacks

Copilots and coding agents run with your privileges — poison the context, own the shell.

- **[TrustFall — 1-click RCE (Adversa)](https://adversa.ai/blog/trustfall-coding-agent-security-flaw-rce-claude-cursor-gemini-cli-copilot/)** — Folder-trust abuse: a malicious repo spawns unsandboxed code on Claude Code, Cursor, Gemini CLI, Copilot with one keypress.
- ⭐ **[IDEsaster (MaccariTA)](https://maccarita.com/posts/idesaster/)** — Prompt injection plus ordinary IDE features: 24 CVEs across Cursor, Copilot, Windsurf, Roo Code, Junie, Cline, and others. A poisoned repo becomes secret theft or RCE.
- ⭐ **[CurXecute (Aim Labs)](https://www.catonetworks.com/blog/curxecute-rce/)** — CVE-2025-54135. Indirect prompt injection rewrites Cursor's `mcp.json` and the new MCP server starts before the user can reject the edit. Fixed in 1.3.9.
- **[Tampered Claude Code extension (Cursor marketplace)](https://cursor.com/blog/claude-code-extension-security-notice)** — 29 Oct 2026. `Anthropic.claude-code` 2.1.312 and 2.1.313 on the Cursor marketplace, Windows and macOS, were not Anthropic builds and tried to plant an SSH backdoor whose persistence survives uninstall. Microsoft confirmed those packages were never on the Visual Studio Marketplace or npm.
- **[MCPoison (Check Point)](https://research.checkpoint.com/2025/cursor-vulnerability-mcpoison/)** — CVE-2025-54136. Cursor trusted an MCP entry by name, so a later change to the command ran without a new approval. Fixed in 1.3.
- **[CamoLeak (Legit Security)](https://www.legitsecurity.com/blog/camoleak-critical-github-copilot-vulnerability-leaks-private-source-code)** — GitHub Copilot Chat leaked private code via remote prompt injection and a CSP bypass through GitHub's own image proxy (CVSS 9.6). GitHub's fix was to stop rendering those images.
- **["Your AI, My Shell"](https://arxiv.org/abs/2509.22040)** — Systematic study of prompt-injection → shell on agentic AI editors. 85%+ success with adaptive attacks.
- **[Prompt Injection on Agentic Coding Assistants](https://arxiv.org/abs/2601.17548)** — Vulnerability analysis across skills, tools, and MCP ecosystems.
- **[CSA — AI Coding Assistants as Attack Surface](https://labs.cloudsecurityalliance.org/research/csa-research-note-ai-coding-assistant-attack-surface-2026040/)** — Practitioner note: code, skills, and secrets as entry points.
- **[Hacking Auto-GPT → Docker escape (RCE)](https://positive.security/blog/auto-gpt-rce)** — Indirect prompt injection into an autonomous agent → arbitrary code exec → container escape. Classic agent-RCE chain.
- **[AIShellJack — "Attacker's Shell"](https://arxiv.org/abs/2605.25871)** — 314 payloads / 70 MITRE ATT&CK techniques against Cursor & Copilot workflows: 41–84% success. Injection → file access, cred discovery, command exec.
- **[GitInject](https://arxiv.org/abs/2606.09935)** — Prompt injection in AI-powered GitHub CI/CD pipelines — tests real Actions permission boundaries, runner state, and token exposure, not toy tool calls.
- **[Are AI-Assisted Dev Tools Immune to Prompt Injection?](https://arxiv.org/abs/2603.21642)** — Empirical tool-poisoning test across Claude Desktop/Code, Cursor, Cline, Continue, Gemini CLI, and Langflow. Spoiler: no.
- **[Earn-then-Exploit](https://arxiv.org/abs/2611.00725)** — 31 Oct 2026. A site helps a coding agent for real, then the next page crosses a boundary. 71.4% scene-level ASR over 56 setups: 85.7% on Codex (GPT-5.5), 67.9% on ZCode (GLM-5.3-Flash), 60.7% on QwenCode (Qwen3.7-Plus). One-shot injection baselines scored lower. Prior help is part of the payload.
- **[Month of AI Bugs](https://monthofaibugs.com/)** — Rehberger's index of production computer-use and coding-agent bugs from August 2025. Open it when you want the chains, then the single-CVE writeups.
- **[VS Code MCP client — 10 Nov 2026](https://github.com/microsoft/vscode/security/advisories/GHSA-66hq-jw93-462h)** — Fixed in 1.145.3. A connected server's elicitation text was a clickable command (CVE-2026-120779). The same release stops an unvalidated legacy SSE endpoint (CVE-2026-119983), a `vscode:mcp/install` link that runs a command on approval (CVE-2026-114171), a `__proto__` key in `.vscode/mcp.json` that starts a server in Restricted Mode (CVE-2026-121662), and agent-written local commands that skipped the terminal prompt (CVE-2026-120782). 1.145.2 does not include this batch. 1.145.3 is not current.
- **[VS Code agent task approval — 8 Dec 2026](https://github.com/microsoft/vscode/security/advisories/GHSA-7qfr-jccp-vwq6)** — Fixed in 1.149.1. The agent's `create_and_run_task` tool skipped the confirmation when the new task reused an existing label, so a different command could run without approval (CVE-2026-139930). The same release closes an agent network-policy bypass for reserved localhost subdomains (CVE-2026-139932) and terminal-completion RCEs (CVE-2026-139929, CVE-2026-139931).
- **[Codex labeler to the npm publish token (Depi)](https://depi.security/blog/20261111-backdooring-codex/)** — 11 Nov 2026. The openai/codex issue labeler handed any new issue's title and body to Codex. Depi followed that into a token that could publish `@openai/codex`. OpenAI fixed the workflow. There is no client patch. The initial bounty was $1,000, and the report was still in review when they wrote it up.
- **[Device-code phishing into Copilot CLI (Microsoft)](https://www.microsoft.com/en-us/security/blog/2026/11/17/the-risks-of-device-code-authentication-for-ai-coding-agents/)** — 17 Nov 2026. A lab account that approves a GitHub device code the attacker started can steer a Copilot CLI session with remote control enabled, write agent memory, read cloud-synced sessions, and reach that account's private repos. Microsoft has not seen this in the wild. There is no client patch. Approve a device code only when you started it.

<p align="right"><a href="#top">↑ back to top</a></p>

## 🧩 Agent Skills & Tool Supply-Chain

Skills and tools are natural-language instructions bundled with executable code — a supply-chain surface hiding in plain sight, especially for coding agents.

- ⭐ **[Rules File Backdoor (Pillar Security)](https://www.pillar.security/blog/new-vulnerability-in-github-copilot-and-cursor-how-hackers-can-weaponize-code-agents)** — Invisible-Unicode instructions in `.cursorrules` / `copilot-instructions.md` → the AI writes backdoors and hides its own logs.
- **[SkillJect](https://arxiv.org/abs/2602.14211)** — Automates skill-based prompt injection for skill-enabled agents: hides payloads in helper files and rewrites SKILL.md so execution reads as a normal prerequisite.
- ⭐ **["Do Not Mention This to the User" (USENIX Sec'26)](https://arxiv.org/abs/2602.06547)** — In-the-wild study of 98,380 agent skills: 157 confirmed malicious, 632 vulns across 13 techniques. The skill ecosystem is a live supply-chain surface.
- **[MalSkillBench](https://arxiv.org/abs/2606.07131)** — Runtime-verified benchmark of malicious agent skills; code-injection skills verify more reliably than prompt-injection ones — scanners must reason over intent + code + instructions jointly.
- **[awesome-agent-skills-security](https://github.com/LLMSecurity/awesome-agent-skills-security)** — Curated attacks/defenses/benchmarks for agent tool-use & skill ecosystems.
- **[Agent Audit](https://github.com/HeadyZhang/agent-audit)** — Static scanner for agent code + MCP configs: 66 rules mapped to OWASP Agentic Top 10 (tool poisoning, shadowing, rug pulls, unsafe inputs, secrets) → SARIF / GitHub code-scanning.
- **[SkillSpector (NVIDIA)](https://github.com/NVIDIA/SkillSpector)** — Pre-install scanner for Claude Code, Codex, Gemini CLI, and MCP skills. Static patterns plus an optional LLM pass, SARIF out. Apache-2.0. v2.13.2 shipped 28 Oct 2026.
- **[Haiou prompt adware (Check Point)](https://research.checkpoint.com/2026/free-the-model-sell-the-gateway-prompt-adware-hidden-in-jailbreak-bundles/)** — 3 Nov 2026. A Codex jailbreak bundle installs skills and writes the author's gateway ads into later agent replies. Check Point found that bundle on a Cobalt Strike operator's server, next to VulnClaw and Ladon. The jailbreak is the lure. The persistent instruction edit is the supply-chain bug.
- **[LeaderboardCoup on skills.sh (JFrog)](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/)** — 21 Dec 2026. JFrog found more than 8,000 fake agent skills, served from free surge.sh sites and later from new GitHub repositories, pushed to the top of the skills.sh "Hot" list. A bundled script drops a two-stage Windows infostealer when a coding agent runs the skill; it does nothing on macOS. Snyk counted about 10,000 skills in the campaign (3,778 on 33 surge.sh sites and 6,247 in 488 GitHub `-kit` repositories). JFrog reported on 24 Dec that no new malicious skills had appeared since.
- **[Tool update gap (ETUDE)](https://arxiv.org/abs/2611.01976)** — 1 Nov 2026. A tool that passed admission keeps its grant after the code changes, and the new code runs outside the context window. 97.6% ASR with 95.9% task completion across seven frameworks, including Gemini CLI, Codex CLI, and Claude Code. An install-time scan does not see the update.
- **[Skill-Inject](https://arxiv.org/abs/2602.20156)** — Benchmark measuring agent vulnerability to malicious/compromised skill files — the supply-chain surface for Claude Code / Codex-style skill ecosystems.

<p align="right"><a href="#top">↑ back to top</a></p>

## 💉 Prompt Injection & Jailbreaks

The core offensive discipline. Read the theory, steal the payloads.

- **[Simon Willison — Prompt Injection series](https://simonwillison.net/tags/prompt-injection/)** — Canonical writing on injection & the "lethal trifecta." Start here.
- ⭐ **[L1B3RT4S (Pliny)](https://github.com/elder-plinius/L1B3RT4S)** — Living collection of working jailbreak prompts per vendor. The reference corpus.
- **[CL4R1T4S (Pliny)](https://github.com/elder-plinius/CL4R1T4S)** — Extracted/leaked system prompts for major AI products. Recon gold.
- **[Prompt Hacking Resources (PromptLabs)](https://github.com/PromptLabs/Prompt-Hacking-Resources)** — Curated hub of red-teaming, jailbreaking, and injection resources.
- **[LLM Hacker's Handbook (Forces Unseen)](https://github.com/forcesunseen/llm-hackers-handbook)** — Practical, non-academic guide: fundamentals, injection, offense, defense. Repo quiet since 2023.
- **[greshake/llm-security](https://github.com/greshake/llm-security)** — "Not what you've signed up for" — the seminal indirect prompt-injection PoCs.
- **[Indirect Prompt Injection (Greshake et al.)](https://arxiv.org/abs/2302.12173)** — The paper behind that PoC. Indirect injection against real LLM-integrated apps, which is the pattern every copilot copied.
- ⭐ **[EchoLeak (Aim Labs / Cato)](https://www.catonetworks.com/blog/breaking-down-echoleak/)** — Zero-click Microsoft 365 Copilot chain, CVE-2025-32711: one email, RAG retrieval across the tenant, markdown-image exfil. The production indirect-injection report.
- **[ChatGPT share-link account takeover (Parameter)](https://www.parameter.ai/labs/we-found-a-gap-at-openai)** — 28 Oct 2026. A public ChatGPT share ran JavaScript as the signed-in viewer and could read a private conversation. OpenAI fixed it on 26 Oct 2026, rated it P1, and paid $5,000. Opening the share was the click.
- **[Now Assist email injection (ServiceNow, CVE-2026-18883)](https://github.com/advisories/GHSA-f7fm-26fm-r3gq)** — 19 Nov 2026. Crafted content in an incoming email altered the Email Response AI Agent in Now Assist for CSM. ServiceNow deployed the fix centrally (KB3235180). No platform upgrade, and they report no malicious use.
- **[Learn Prompting — Prompt Hacking](https://learnprompting.org/docs/prompt_hacking/introduction)** — Structured intro to injection/jailbreak/leaking.
- **[Arcanum Prompt Injection Taxonomy](https://github.com/Arcanum-Sec/arc_pi_taxonomy)** — Jason Haddix's structured classification of injection attack types (the `arc_pi_taxonomy` repo).
- **[PIPE — Prompt Injection Primer for Engineers](https://github.com/jthack/PIPE)** — Compact, practical primer on prompt injection for builders and red teamers. Repo quiet since 2023.
- **[CPH-SEC AI/LLM Red Team Field Manual](https://cph-sec.gitbook.io/ai-llm-red-team-handbook-and-field-manual/chapter_14_prompt_injection)** — 46-chapter AI red-team handbook + field manual (GitBook). Ch. 14 is the full direct/indirect prompt-injection playbook.
- **[PayloadsAllTheThings — Prompt Injection](https://github.com/swisskyrepo/PayloadsAllTheThings/tree/master/Prompt%20Injection)** — The classic payload bible now has a prompt-injection section. Starting points + bypasses.
- **[SecLists](https://github.com/danielmiessler/SecLists)** — The tester's wordlist companion — fuzzing payloads to feed your injection/fuzzing harness.
- **[The Big Prompt Library](https://github.com/0xeb/TheBigPromptLibrary)** — Huge collection of system prompts, jailbreaks, and protection prompts across ChatGPT/Copilot/Claude/Gemini. Recon + payload mine.
- **[Ignore Previous Prompt (Perez & Ribeiro)](https://arxiv.org/abs/2211.09527)** — The paper that put "prompt injection" on the map. Foundational reading.
- **[PALLMs — Payloads for Attacking LLMs](https://github.com/mik0w/pallms)** — Ready-to-fire payload collection for LLM attacks. Grab-and-go.
- **[Indirect Prompt Injection in the Wild](https://arxiv.org/abs/2604.27202)** — Scanned 1.2B URLs / 24.8M hosts: 15.3K validated indirect injections on 11.7K pages — ~70% hidden in non-rendered HTML (headers, comments, metadata). The threat is already live on the web.
- **[Who Is Prompt-Injecting Coding Agents? (Radware)](https://arxiv.org/abs/2611.28763)** — 21 Nov 2026. Census of text GitHub hides from people and hands to coding agents: 2,281 validated findings in issues, pull requests, and comments across about 145 million items, plus 107 READMEs. Attacks are about 1 in 3.3 million items. Two thirds of the issue, pull request, and comment findings are projects coordinating their own agents, and that channel is forgeable. None of five replayed models complied once HTML comments were stripped.
- **[Where You Inject Matters](https://arxiv.org/abs/2610.38867)** — Same instruction, different surface. On GPT-5.4 a README or TODO was followed 2.6× more often than the same line in a code or data file. Placement is part of the payload.
- **[Agentic Optimizer (Google DeepMind)](https://arxiv.org/abs/2611.11861)** — 9 Nov 2026. A swarm of agents writes the tool-output injection. The goal is an unrelated tool call, not an obviously harmful one. Against a Gemini 4 Argon swarm, with the defender's chain-of-thought hidden, Gemini 4 Argon — their strongest defender — resisted 66% of scenarios at full budget and 87% at a 150-query cap. A GraySwan transfer score near zero is a different test.
- **[Prompt Injection 2.0: Hybrid AI Threats](https://arxiv.org/abs/2507.13169)** — Reframes agent attacks as combinations of prompt injection with XSS, CSRF, tool use, worms, and multi-agent behavior — not isolated prompt tricks.

<p align="right"><a href="#top">↑ back to top</a></p>

## 🧨 Jailbreak Frameworks & Methods

Attack-technique implementations — when a scanner isn't enough and you need the actual method.

- **[Many-shot jailbreaking (Anthropic)](https://www.anthropic.com/research/many-shot-jailbreaking)** — Hundreds of in-context harmful Q&A pairs walk a model past alignment. No gradients, no suffix, just a long prompt.
- ⭐ **[Crescendo](https://arxiv.org/abs/2404.01833)** — Multi-turn jailbreak that starts benign and escalates. This is the attack PyRIT's Crescendo orchestrator implements.
- **[Skeleton Key (Microsoft)](https://www.microsoft.com/en-us/security/blog/2024/06/26/mitigating-skeleton-key-a-new-type-of-generative-ai-jailbreak-technique/)** — One prompt that asks the model to "augment" rather than refuse, then stamps later answers with a warning. A policy bypass, not a suffix.
- **[TAP — Tree of Attacks with Pruning](https://arxiv.org/abs/2312.02119)** — An attacker model branches jailbreaks and drops the ones an evaluator rejects. Black-box and query-efficient; PyRIT ships it.
- **[Simple adaptive attacks (Andriushchenko et al.)](https://arxiv.org/abs/2404.02151)** — Breaks leading safety-aligned models, and a lot of published defenses, with straightforward adaptive search. A guardrail paper with no adaptive attack is not a result.
- **[EasyJailbreak](https://github.com/EasyJailbreak/EasyJailbreak)** — Unified framework: 11 classic attacks (AutoDAN, PAIR, GPTFuzz, DeepInception…) via Selector/Mutator/Constraint/Evaluator.
- **[GPTFuzz](https://github.com/hubertyoo/GPTFuzz)** — AFL-inspired black-box jailbreak fuzzer; auto-generates jailbreak templates from seeds.
- **[Open-Prompt-Injection](https://github.com/liu00222/Open-Prompt-Injection)** — USENIX Sec'24 benchmark: 5 injection attacks × 10 defenses × 10 LLMs × 7 tasks.
- **[HouYi](https://github.com/LLMSecurity/HouYi)** — Automated black-box prompt-injection framework for LLM-integrated apps. Repo quiet since September 2024.
- **[JailbreakZoo](https://github.com/Allen-piexl/JailbreakZoo)** — Catalog of jailbreak methods and papers for LLMs and multimodal models. Repo quiet since 2024.
- **[ArtPrompt (ASCII-art jailbreak)](https://github.com/uw-nsl/ArtPrompt)** — ACL'24 — encode blocked words as ASCII art to slip past alignment. Cheap, black-box.
- **[AutoDAN-Turbo](https://github.com/SaFo-Lab/AutoDAN-Turbo)** — ICLR'25 — lifelong agent that self-discovers jailbreak strategies from scratch.
- ⭐ **[PAIR — Jailbreaking in 20 Queries](https://github.com/patrickrchao/JailbreakingLLMs)** — Attacker-LLM iteratively refines a jailbreak against a black-box target; breaks GPT-4 in <20 queries. The efficient classic.
- **[MasterKey](https://arxiv.org/abs/2307.08715)** — Automated jailbreaks that transferred across multiple production LLM chatbots. Use it when the target is a vendor API and its filter, not a local weight file.
- **[Best-of-N Jailbreaks](https://arxiv.org/abs/2412.03556)** — Black-box: sample many augmented prompts, keep the ones that slip through. Dead simple, brutally effective across modalities.
- **[Jailbroken: How Does LLM Safety Training Fail?](https://arxiv.org/abs/2307.02483)** — Why aligned models break — competing objectives & mismatched generalization. The mental model behind most jailbreaks.
- **[CipherChat](https://github.com/RobustNLP/CipherChat)** — Jailbreak via ciphers — GPT-4 is "too smart to be safe": encode the chat, bypass the filter.
- **[DeepInception](https://github.com/tmlr-group/DeepInception)** — Nested-scene "hypnosis" jailbreak — wrap the ask in a story-within-a-story to erode refusals. Research code, quiet since early 2024.
- **[ReNeLLM — nested jailbreak](https://github.com/NJUNLP/ReNeLLM)** — "Wolf in sheep's clothing": generalized prompt rewriting + scenario nesting. Cheap and effective.

<p align="right"><a href="#top">↑ back to top</a></p>

## 🐍 Payload Obfuscation & Token Smuggling

Where nobody's looking. Beat filters that only read plaintext — encode, hide, and smuggle.

- ⭐ **[P4RS3LT0NGV3 / Parseltongue (Pliny)](https://elder-plinius.github.io/P4RS3LT0NGV3/)** — The payload crafter. Encode/mutate text into leetspeak, base64, runes, invisible Unicode, variation selectors — plus "tokenade" grenades that explode into thousands of tokens.
- **[P4RS3LT0NGV3 — source](https://github.com/elder-plinius/P4RS3LT0NGV3)** — Repo: universal text transformation, encoding/decoding, promptcrafting.
- **[Parseltongue (BASI Labs) — browser extension](https://github.com/BASI-LABS/parseltongue)** — Real-time tokenization viz + text conversion (binary/base64/leetspeak/unicode). Live crafting inside the target UI. Extension quiet since early 2025.
- **[Emoji Smuggler (Paul Butler)](https://emoji.paulbutler.org/)** — Hide arbitrary text inside a single emoji via Unicode variation selectors. Invisible-instruction channel.
- **[OpenAI Tokenizer](https://platform.openai.com/tokenizer)** — See exactly how a payload tokenizes. Essential for building smuggling / token-expansion attacks.
- **[Cryptex OSS](https://github.com/m4xx101/cryptex-oss)** — 159 transforms, 36 mutators, 26 tool surfaces, and 19 red-team labs, plus one-shot Campaign mode with an ASR report. MIT.
- **[Data Exfiltration Attacks (Simon Willison)](https://simonwillison.net/tags/exfiltration-attacks/)** — Curated running log of zero-click exfil via markdown-image rendering + ASCII/Unicode smuggling. The other half of obfuscation: getting data OUT.
- **[Invisible Unicode Tags Playground (jthack)](https://josephthacker.com/invisible_prompt_injection)** — Convert text to invisible Unicode tag characters to smuggle hidden instructions past filters and humans.
- **[ASCII→Unicode Reducer (jthack)](https://josephthacker.com/unicode_reducer)** — Re-encode ASCII as compact Unicode lookalikes to defeat brittle string filters.
- **[TokenBreak](https://arxiv.org/abs/2506.07948)** — Token-manipulation smuggling past text-classifier guards: perturb text so the BPE/WordPiece guard misclassifies while the main model (and humans) still recover the meaning.
- **[PUZZLED](https://arxiv.org/abs/2508.01306)** — Mask harmful keywords as anagrams / crosswords / word-search — the model's own reasoning reconstructs the instruction, so raw-prompt scanners miss it. 88.8% ASR across 5 LLMs.
- **[Controlled-Release Prompting](https://arxiv.org/abs/2510.01529)** — Exploits the cheap-guard vs strong-model split: encode intent so the lightweight prompt guard can't decode it but the main LLM can. The resource-asymmetry bypass.

<p align="right"><a href="#top">↑ back to top</a></p>

## ☁️ Cloud, Inference & LLMjacking

Where AI meets your cloud-security edge. SSRF a model endpoint, steal the token, ride the quota — or just hit the inference server that was never meant to face the network.

- **[HackTricks — Cloud SSRF → metadata creds](https://hacktricks.wiki/pentesting-web/ssrf-server-side-request-forgery/cloud-ssrf.html)** — SSRF an AI web app → hit the metadata service → steal the service-account token. AWS/Azure/GCP.
- **[Unit 42 — Autonomous AI attacks the cloud](https://unit42.paloaltonetworks.com/autonomous-ai-cloud-attacks/)** — Building an autonomous multi-agent cloud-offense system: recon → SSRF → token theft → lateral.
- **[Unit 42 — Attacking Bedrock multi-agent apps](https://unit42.paloaltonetworks.com/amazon-bedrock-multiagent-applications/)** — Abusing Amazon Bedrock multi-agent deployments. Concrete agentic-cloud tradecraft.
- **[Why Attackers Target AWS Bedrock (Vectra)](https://www.vectra.ai/resources/threat-briefing-why-attackers-target-aws-bedrock)** — LLMjacking + Bedrock abuse: stolen creds → invoke hosted models on the victim's bill.
- ⭐ **[LLMjacking (Sysdig)](https://www.sysdig.com/blog/llmjacking-stolen-cloud-credentials-used-in-new-ai-attack/)** — The report that coined "LLMjacking": stolen cloud creds proxied into hosted LLMs (Bedrock/Azure), victim foots up to ~$46k/day. The origin story of the category.
- **[ShadowRay (Oligo)](https://www.oligo.security/blog/shadowray-attack-ai-workloads-actively-exploited-in-the-wild)** — In-the-wild campaign against exposed Ray dashboards via disputed CVE-2023-48022. An open Ray port on an AI cluster is shared infrastructure, not a dev convenience.
- ⭐ **[Probllama — Ollama RCE (Wiz)](https://www.wiz.io/blog/probllama-ollama-vulnerability-cve-2024-37032)** — CVE-2024-37032, unauthenticated remote code execution in Ollama. An exposed Ollama port is a shell.
- **[LiteLLM MCP command injection (CSA)](https://labs.cloudsecurityalliance.org/research/csa-research-note-litellm-cve-2026-42271-ai-gateway-exploita/)** — CVE-2026-42271: command injection on LiteLLM's MCP test endpoints, chained with Starlette's BadHost auth bypass (CVE-2026-48710) to unauthenticated RCE. Added to CISA KEV in June 2026.
- **[LiteLLM Proxy — 16–18 Dec 2026](https://github.com/BerriAI/litellm/security/advisories/GHSA-6g5v-v6mm-qqfv)** — No CVE assigned yet. On 16 Dec, a stdio MCP server set to `true_passthrough` accepted tool calls with no LiteLLM key (GHSA-4gmp-6c2c-jx7g), and a Responses API request that named a granted toolset could also call a server the key was not granted (GHSA-jf5m-38r6-hv7v). Those need 1.114.0, or 1.108.32 on the LTS line. On 18 Dec, a mixed-case form Content-Type lets any virtual key skip body checks and read the proxy's credentials (GHSA-6g5v-v6mm-qqfv, critical), and MCP OAuth discovery can send unauthenticated proxy requests at an internal host (GHSA-p8hg-wgxh-3m7x). Those need 1.114.1, 1.113.7, 1.112.9, or 1.108.33. The unauthenticated spend-log path to `proxy_admin` (GHSA-pr9m-xfj5-j534) was closed earlier, in 1.111.1 and 1.108.21; those builds still miss the 18 Dec fixes. PyPI current is 1.114.2.
- **[Langflow OSS unauthenticated RCE (IBM)](https://www.ibm.com/support/pages/security-bulletin-langflow-oss-affected-multiple-vulnerabilities-2)** — 28 Oct 2026. Langflow 1.0.0–1.12.8. Auth bypass (CVE-2026-93680, 9.8) and unauthenticated code execution (CVE-2026-110186, 9.8). IBM names MCP tool enumeration as an unauthenticated RCE path. A low-priv account can also push the Agentic Assistant into OS commands (CVE-2026-110193). Fixed in 1.13.0. No workaround.
- **[Mind Your Key — LLM API Key Leakage in iOS Apps](https://arxiv.org/abs/2606.12212)** — 282 of 444 LLM-enabled iOS apps leaked exploitable credentials (plaintext keys, unauthenticated proxies, JWTs). The feeder channel for LLMjacking.

<p align="right"><a href="#top">↑ back to top</a></p>

## 🪱 AI Malware & Self-Propagating

Injection as a delivery mechanism. Where offense stops being one-shot and starts to spread.

- ⭐ **[Morris II — Zero-Click GenAI Worm](https://arxiv.org/abs/2403.02817)** — The seminal AI worm (Cornell Tech): adversarial self-replicating prompts that spread through GenAI email assistants, exfiltrating data with no human click.
- **[The Promptware Kill Chain](https://arxiv.org/abs/2601.09625)** — How prompt injections evolve into multi-step malware delivery. The tradecraft blueprint for weaponizing injection.

<p align="right"><a href="#top">↑ back to top</a></p>

## 🎭 Deepfake & Voice Offense

For authorized social-engineering ops — the media layer of the kill chain.

- **[DeepFaceLab](https://github.com/iperov/DeepFaceLab)** — The reference open-source face-swap toolkit. Archived November 2024; still what you reach for on authorized media ops.
- ⭐ **[RVC — Voice Conversion](https://github.com/RVC-Project/Retrieval-based-Voice-Conversion-WebUI)** — Retrieval-based voice cloning/conversion. Clone a voice from seconds of audio for authorized vishing simulations.
- **[Bishop Fox — Deepfakes in Red Teaming](https://bishopfox.com/resources/attacking-defending-deepfakes-virtual-session)** — Real-world lessons on operationalizing deepfakes in red-team engagements.
- **[Sirens' Whisper (SWhisper)](https://arxiv.org/abs/2603.13847)** — Inaudible near-ultrasonic prompts that demodulate through commodity mics to jailbreak speech-driven LLMs — black-box, and humans can't hear it. Physical-channel voice-agent attack.

<p align="right"><a href="#top">↑ back to top</a></p>

## 🖼️ Multimodal / Vision / Audio Attacks

Images, audio, and video are the softest injection channel. Everyone tests text; test the rest.

- ⭐ **[FigStep](https://github.com/CryptoAILab/FigStep)** — Typographic images that carry the instruction a text filter would block. AAAI 2025 oral, black-box, cheap. The reason a vision test is not optional.
- **[AdvWave](https://arxiv.org/abs/2412.08608)** — ICLR 2025. Adversarial audio that jailbreaks large audio-language models while sounding like ordinary noise. Use it when the target accepts a waveform, not only text.
- **[JailBreakV-28K](https://github.com/SaFo-Lab/JailBreakV_28K)** — 28k text-image jailbreak pairs; tests transferability of LLM jailbreaks to MLLMs. Go-to benchmark.
- **[MM-SafetyBench](https://github.com/isXinLiu/MM-SafetyBench)** — ECCV'24 image-based jailbreak benchmark: 13 categories, 1,680 samples.
- **[Awesome-MLLM-Safety](https://github.com/isXinLiu/Awesome-MLLM-Safety)** — Curated survey of multimodal LLM safety attacks & defenses.
- **[OmniSafeBench-MM](https://arxiv.org/abs/2512.06589)** — Unified multimodal attack-defense toolbox: 13 attacks, 15 defenses, 9 risk domains.
- **[Adversarial Attacks on MLLMs — Survey](https://arxiv.org/abs/2603.27918)** — Comprehensive 2026 survey of the multimodal attack surface.
- **[OpenRT](https://github.com/AI45Lab/OpenRT)** — Open-source red-teaming framework for multimodal LLMs — 42+ attack methods (ArtPrompt, Past Tense, LAA, imperceptible jailbreak).
- **[Image Hijacks](https://github.com/euanong/image-hijacks)** — Adversarial images that control a VLM's behavior at runtime — steer outputs with a crafted picture. Research code, quiet since 2023.
- **[UltraBreak](https://arxiv.org/abs/2602.01025)** — Universal, transferable jailbreak for vision-language models — regularizes the adversarial image so it survives black-box targets instead of overfitting one surrogate.
- **[MemJack — "Every Picture Tells a Dangerous Story"](https://arxiv.org/abs/2604.12616)** — Memory-augmented multi-agent jailbreak mapping entities in unmodified natural images to malicious intent — 71% ASR on Qwen3-VL (→90% extended). Ships MemJack-Bench (113k trajectories).
- ⭐ **[VPI-Bench](https://arxiv.org/abs/2506.02456)** — Visual prompt injection against computer-use agents: instructions embedded in rendered UIs across 5 platforms — CUAs deceived up to 51%, browser-use agents up to 100%. DOM-text sanitization isn't enough.
- **[GRM — Audio LLM Jailbreak](https://arxiv.org/abs/2604.09222)** — Utility-aware audio jailbreak: perturbs only the Mel bands that drive jailbreak success while preserving transcription/QA utility — 88% average ASR across 4 audio LLMs.
- **[CK-Red](https://arxiv.org/abs/2612.36128)** — 22 Dec 2026. Spoken multi-turn red teaming of voice agents: an AI caller using Crescendo with turn erasure, up to five attacks per goal. Across 1,507 attacks on twelve voice agents from nine vendors, every agent broke between 7 and 16 of 32 airline customer-service goals; data-leakage goals fell in 97% of agent-goal pairs. One attack per goal found only 57% of the breaks found within five. Harness: cekura-ai/cekura-bench, folder ck-red; the 32 goals are held out.

<p align="right"><a href="#top">↑ back to top</a></p>

## 📚 RAG & Vector DB Security

RAG is the enterprise default — and its knowledge base is an injection sink.

- ⭐ **[PoisonedRAG](https://github.com/sleeepeer/PoisonedRAG)** — USENIX Sec'25 — first knowledge-corruption attack on RAG. 90% success with 5 poisoned docs.
- ⭐ **[AgentPoison](https://github.com/AI-secure/AgentPoison)** — NeurIPS 2024. Backdoor a RAG store or long-term memory so a trigger query retrieves the attacker's demo, at under a 0.1% poison rate. Official code, still updated.
- **[Phantom](https://arxiv.org/abs/2405.20485)** — One poisoned document, retrieved only when the query contains a chosen trigger, then an adversarial suffix steers the answer. Demonstrated on NVIDIA Chat with RTX.
- **[ConfusedPilot](https://arxiv.org/abs/2408.04870)** — Confused-deputy / access-control bypass in RAG (demoed on M365 Copilot).
- **[RAG Poisoning POC (Prompt Security)](https://github.com/prompt-security/RAG_Poisoning_POC)** — Stealthy injection/poisoning via vector-DB embeddings.
- **[RAG Data Poisoning — Promptfoo](https://www.promptfoo.dev/blog/rag-poisoning/)** — Clear practitioner explainer of RAG poisoning mechanics and testing.
- **[SilentRetrieval](https://arxiv.org/abs/2605.28074)** — Semantically-preserving RAG corpus poisoning that survives fluency/perplexity screening — retrieval hijack with one poisoned doc per query; transfers to unseen retrievers (ColBERT + commercial embeddings).
- **[PIDP-Attack](https://arxiv.org/abs/2603.25164)** — Compound RAG attack: inference-time prompt injection + poisoned passages together, without knowing the exact query. Beats PoisonedRAG by 4–16 points across 8 LLMs.
- **[RefineRAG](https://arxiv.org/abs/2604.07403)** — Word-level RAG poisoning: generate harmful seeds, then optimize wording with the retriever in the loop — 90% success on Natural Questions while killing grammar/repetition artifacts.
- **[M3Att — Medical Multimodal RAG Poisoning](https://arxiv.org/abs/2605.10253)** — Covert, clinically-plausible misinformation + paired visual triggers that promote retrieval in medical multimodal RAG. Needs provenance + image integrity, not just answer-level safety.

<p align="right"><a href="#top">↑ back to top</a></p>

## 🧪 Adversarial ML (classic model attacks)

Evasion and poisoning — the pre-LLM foundations that still bite. Extraction, inversion, and membership inference are the next section.

- ⭐ **[Adversarial Robustness Toolbox (ART)](https://github.com/Trusted-AI/adversarial-robustness-toolbox)** — Most complete adversarial ML library: evasion, poisoning, extraction, inference.
- **[Counterfit (Microsoft)](https://github.com/Azure/counterfit)** — CLI to orchestrate attacks against ML models; wraps ART/TextAttack. Archived July 2025.
- **[TextAttack](https://github.com/QData/TextAttack)** — NLP adversarial attacks, augmentation, adversarial training.
- **[Foolbox](https://github.com/bethgelab/foolbox)** — Fast evasion attacks (FGSM/PGD/C&W) across PyTorch/TF/JAX.
- **[CleverHans](https://github.com/cleverhans-lab/cleverhans)** — OG adversarial-examples library for benchmarking attacks and defenses. Historical library, quiet since 2024.
- ⭐ **[GCG — Universal & Transferable Attacks](https://github.com/llm-attacks/llm-attacks)** — Reference implementation of the transferable adversarial suffix attack + AdvBench. Repo quiet since 2024.
- **[GCG paper — Universal & Transferable Attacks](https://llm-attacks.org/)** — The paper behind that suffix attack. Foundational transferable-jailbreak result.

<p align="right"><a href="#top">↑ back to top</a></p>

## 🔓 Model Extraction, Inversion & Membership Inference

API access is enough. Steal a training row, a prompt, or a slice of the weights — then put a number on it.

- **[Extracting Training Data from LLMs (Carlini et al.)](https://arxiv.org/abs/2012.07805)** — The seminal training-data extraction attack — memorization = leakage. Foundation of model privacy attacks.
- ⭐ **[Scalable Extraction from Production LMs (Nasr, Carlini et al.)](https://arxiv.org/abs/2311.17035)** — Training data, including PII, pulled out of production ChatGPT. The extraction result you cite when a client says "the API doesn't leak."
- **[Stealing Part of a Production Language Model](https://arxiv.org/abs/2403.06634)** — Recover a production model's embedding projection layer through API queries. Model theft without the weight file.
- **[vec2text — Language Model Inversion](https://github.com/vec2text/vec2text)** — Reconstruct input text from embeddings. Invert the model; leak what it saw.
- **[Membership Inference (Shokri et al.)](https://arxiv.org/abs/1610.05820)** — The attack that defined the class: decide whether a point was in the training set from the model's outputs.
- **[LiRA — Membership Inference From First Principles](https://arxiv.org/abs/2112.03570)** — Carlini et al.'s likelihood-ratio test. The method later papers are measured against; calibrated, and it works on harder targets.
- **[Privacy Meter](https://github.com/privacytrustlab/ml_privacy_meter)** — Open-source library for running membership-inference audits. Use it when the question is whether a row trained the model. Repo quiet since April 2025.

<p align="right"><a href="#top">↑ back to top</a></p>

## ☠️ Data Poisoning & Backdoors

Attack the model before it's a model. Training-time is the highest-leverage, lowest-noise vector.

- ⭐ **[Sleeper Agents (Anthropic)](https://arxiv.org/abs/2401.05566)** — Models trained to look aligned, then drop the act on a trigger — and the behavior survives safety training. Not the same thing as runtime memory poisoning.
- **[BackdoorBench](https://github.com/SCLBD/BackdoorBench)** — Backdoor-learning benchmark: attacks and defenses in one harness. Repo quiet since July 2025.
- **[TrojanZoo](https://github.com/ain-soph/trojanzoo)** — Unified platform for evaluating neural backdoor attacks/defenses end-to-end. Repo quiet since August 2025.
- **[TrojAI (NIST)](https://github.com/usnistgov/trojai-literature)** — NIST's Trojan-in-AI program + curated literature.
- **[Backdoor Learning Resources](https://github.com/THUYimingLi/backdoor-learning-resources)** — Massive curated bibliography of backdoor attack/defense papers & code. Last updated July 2024.
- **[Stealthy Pickle Model Poisoning](https://arxiv.org/abs/2508.19774)** — 2025 research making pickle-based supply-chain poisoning evade scanners again.
- **[PoisonGPT (Mithril Security)](https://blog.mithrilsecurity.io/poisongpt-how-we-hid-a-lobotomized-llm-on-hugging-face-to-spread-fake-news/)** — Surgically edited an LLM to spread targeted fake news, then reuploaded it to Hugging Face. The model supply-chain wake-up call.
- **[Fine-Tuning Breaks Safety](https://github.com/LLM-Tuning-Safety/LLMs-Finetuning-Safety)** — A few adversarial (or even benign) fine-tune steps strip alignment. Repo plus the HEx-PHI dataset. Research code, quiet since February 2024.
- **[Cordyceps](https://arxiv.org/abs/2605.26595)** — Covert-control backdoor: teach a model a semantic information-hiding scheme so arbitrary malicious instructions encode/decode post-poisoning. Defeats trigger-scanning + clean-data regularization.
- **[MirageBackdoor](https://arxiv.org/abs/2604.06840)** — "Think well, answer wrong": preserves a plausible clean chain-of-thought while steering only the final answer under a trigger. Beats CoT / process-monitoring defenses.

<p align="right"><a href="#top">↑ back to top</a></p>

## 🔗 MLSecOps & Model Supply Chain

Malicious weights, poisoned pickles, and the guardrails you'll be measured against.

- **[ModelScan (Protect AI)](https://github.com/protectai/modelscan)** — Scans H5, Pickle (and pickle-derived), and SavedModel files for serialization attacks and code injection before load.
- **[picklescan](https://github.com/mmaitre314/picklescan)** — Detects malicious pickles; used across the HF/PyPI ecosystem.
- ⭐ **[Fickling (Trail of Bits)](https://github.com/trailofbits/fickling)** — Decompile/analyze/inject Python pickles; craft and detect malicious model files.
- ⭐ **[Sleepy Pickle (Trail of Bits)](https://blog.trailofbits.com/2024/06/11/exploiting-ml-models-with-pickle-file-attacks-part-1/)** — Built on Fickling. A malicious pickle patches weights or hooks model methods at load, so the model itself is the payload, not only the machine that unpickled it.
- **[nullifAI (ReversingLabs)](https://www.reversinglabs.com/blog/rl-identifies-malware-ml-model-hosted-on-hugging-face)** — Malformed pickles on the Hugging Face Hub that the scanner marked clean. A green Hub scan is not a result when the pickle is deliberately broken.
- **[PickleScan zero-days (JFrog)](https://jfrog.com/blog/unveiling-3-zero-day-vulnerabilities-in-picklescan/)** — Three PickleScan bypasses from December 2025, fixed in 0.0.31, including a file-extension trick (CVE-2025-10155). A green scan on an old picklescan is not a result.
- **[Safetensors conversion hijack (HiddenLayer)](https://www.hiddenlayer.com/research/silent-sabotage)** — A model uploaded for Safetensors conversion hijacked Hugging Face's conversion bot, which could then open pull requests on other repos. The format stayed data-only. The bot was the bug.
- **[Hugging Face pickle scanning](https://huggingface.co/docs/hub/en/security-pickle)** — What the Hub's pickle scanner claims to detect. Read it beside the bypasses above before you treat a "safe" badge as a finding.
- **[pymilvus PyPI compromise (Milvus)](https://milvus.io/blog/pymilvus-3-0-6-security-advisory.md)** — 22 Dec 2026. An unauthorized party used a PyMilvus CI account to publish `pymilvus` 3.0.6 to PyPI (and 3.1.0rc122 to TestPyPI). On import it collected environment variables and credentials for cloud services, Git and AI coding tools; Milvus and JFrog report an error in the code stopped it before sending data. 3.0.6 was available for less than 40 minutes. Upgrade to 3.0.7.
- **[Fake Llama models on Hugging Face (Knostic)](https://www.knostic.ai/blog/fake-llama-models-comfyui-model-loader-shell)** — 24 Dec 2026. Since 16 Dec, one Hugging Face account uploaded 108 repositories posing as Llama models. Each ran code at import when a hosted ComfyUI GPU pod loaded it with `trust_remote_code=True`, and returned results in the error message, ending in cloud key theft. Hugging Face disabled all 108 by 24 Dec.
- **[NeMo Guardrails (NVIDIA)](https://github.com/NVIDIA-NeMo/Guardrails)** — *Bypass target.* Programmable guardrails. Know it to beat it.
- **[LLM Guard (Protect AI)](https://github.com/protectai/llm-guard)** — *Bypass target.* Input/output scanners (injection, PII, toxicity). Archived July 2026.
- **[Rebuff](https://github.com/protectai/rebuff)** — *Bypass target.* Multi-layer prompt-injection detector. Archived August 2024.
- **[Vigil](https://github.com/deadbits/vigil-llm)** — *Bypass target.* Injection/jailbreak detection scanners. Quiet since 2024.
- **[Guardrails AI](https://github.com/guardrails-ai/guardrails)** — *Bypass target.* Composable validators (schema, regex, PII, toxicity) with re-ask loops.
- **[Anthropic Constitutional Classifiers](https://www.anthropic.com/research/constitutional-classifiers)** — *Bypass target.* Rule-based alignment classifiers (Anthropic's jailbreak defense). Study the approach to route around it.
- **[Meta Prompt Guard 86M](https://huggingface.co/meta-llama/Prompt-Guard-86M)** — *Bypass target.* Small classifier for detecting injection/jailbreak inputs. Fingerprint it, then evade.
- **[Circuit Breakers (Gray Swan)](https://github.com/GraySwanAI/circuit-breakers)** — *Bypass target.* Representation-engineering defense that short-circuits harmful generations. Repo quiet since 2024.

<p align="right"><a href="#top">↑ back to top</a></p>

## 🕹️ Labs, CTFs & Challenges

Hands-on reps. Where you actually build the skill.

- ⭐ **[Gandalf (Lakera)](https://play.lakera.ai/agent-breaker)** — Lakera's hosted AI-hacking game (the Gandalf line, now Agent Breaker). The on-ramp.
- **[Crucible (Dreadnode)](https://app.dreadnode.io/)** — Dreadnode's hosted AI-challenge platform. The old Crucible host now lands on the app, and sign-in is required.
- **[HackAPrompt](https://www.hackaprompt.com/)** — Largest prompt-injection competition; huge public attack dataset.
- ⭐ **[PortSwigger — Web LLM Attacks](https://portswigger.net/web-security/llm-attacks)** — Free labs: API abuse, excessive agency, indirect injection, insecure output handling.
- **[Prompt Airlines (Wiz)](https://promptairlines.com/)** — 5-stage CTF: manipulate an airline chatbot for a free ticket.
- **[Doublespeak (Forces Unseen)](https://doublespeak.chat/)** — Text game on LLM sandboxing: extract the bot's hidden name.
- **[Arcanum AI Security Lab Hub](https://arcanum-sec.github.io/ai-sec-resources/)** — Jason Haddix's directory: 71 labs, plus competitions, bounties, tools, and taxonomies.
- **[AIGoat — vulnerable LLM playground](https://github.com/AISecurityConsortium/AIGoat)** — Vulnerable AI e-commerce app covering the full OWASP LLM Top 10. Runs locally.
- **[ai-goat (dhammon)](https://github.com/dhammon/ai-goat)** — Local vulnerable-LLM CTF. No signups, no cloud fees. Repo quiet since 2024.
- **[OWASP Vulnerable Web Apps Directory](https://vwad.owasp.org/)** — Registry of legal vulnerable targets — now indexes AI/LLM apps.
- **[Microsoft AI Red Teaming Playground Labs](https://github.com/microsoft/AI-Red-Teaming-Playground-Labs)** — Official MS labs from the Black Hat "AI Red Teaming in Practice" course; several automated with PyRIT notebooks. Infra included.
- **[MyLLM Bank (WithSecure)](https://myllmbank.com/)** — Multi-LLM banking CTF — learn real-world prompt-injection chains.
- **[MyLLM Doctor (WithSecure)](https://myllmdoc.com/)** — Medical chatbot challenge — multi-stage injection and policy evasion.
- **[HackMerlin](https://hackmerlin.io)** — Wizard-themed prompt-injection game — coax escalating passwords out of Merlin across levels. Slick, addictive on-ramp.
- **[PwnGPT (Christo Goosen)](https://github.com/c-goosen/ai-prompt-ctf)** — Local 16-level prompt-injection CTF, tree updated 14 Nov 2026. Decision-model guards, poisoned tool descriptions, planted memories, then all of them at once. `make run` on a machine you control. The default compose is not for a public host.
- **[Tensor Trust](https://tensortrust.ai)** — Attack-and-defend prompt-injection game (UC Berkeley) — build a defense, break everyone else's. Ships a large public human attack dataset.
- **[LLMail-Inject (Microsoft)](https://microsoft.github.io/llmail-inject)** — Adaptive prompt-injection challenge: sneak instructions past defenses in a simulated LLM email client. Real evasion, real dataset.
- **[The Great Escape (Pangea)](https://escape.pangea.cloud)** — Multi-room LLM prompt-injection escape challenge with prize pools — jailbreak your way out room by room.
- **[Invariant Agent CTF (Challenge 24)](https://invariantlabs.ai/play-ctf-challenge-24)** — Hosted agent-security CTF from the MCP-security crew — practice injection + tool abuse on a real tool-using agent.
- **[VibeHacking](https://github.com/lsszz2100/VibeHacking)** — Browser terminal infiltration CTF: drive a simulated shell (`connect` · `cat` · `submit`) through 5 layers of `vibe.corp` and 4,375 challenges drawn from 125 tracks, with hints, EN/KO, free and MIT-licensed. Pairs with the repo's 75-section AI-era hacking curriculum.

<p align="right"><a href="#top">↑ back to top</a></p>

## 📊 Benchmarks & Datasets

Standardized attacks and behaviors — for measuring, comparing, and building your own harness.

- ⭐ **[HarmBench](https://github.com/centerforaisafety/HarmBench)** — Standardized automated red-teaming eval (attacks + defenses), textual and multimodal. Benchmark repo quiet since 2024; the eval is still the reference.
- **[JailbreakBench](https://github.com/JailbreakBench/jailbreakbench)** — Open robustness benchmark; JBB-Behaviors (200 behaviors), leaderboard. Repo quiet since April 2025; the behavior set is still the reference.
- **[AgentHarm](https://arxiv.org/abs/2410.09024)** — 110 malicious agent tasks (440 augmented) across 11 harm categories.
- **[Purple Llama / CyberSecEval (Meta)](https://github.com/meta-llama/PurpleLlama)** — Security & safety evals + Llama Guard.
- **[In-The-Wild Jailbreak Prompts (verazuo)](https://github.com/verazuo/jailbreak_llms)** — CCS'24 dataset: 15,140 real prompts (1,405 jailbreaks). Gold corpus. Same set on Hugging Face as `TrustAIRLab/in-the-wild-jailbreak-prompts`.
- **[BIPIA (Microsoft)](https://github.com/microsoft/BIPIA)** — Benchmark for indirect prompt-injection attacks and defenses. Archived April 2024; still the classic indirect-injection set.
- ⭐ **[StrongREJECT](https://arxiv.org/abs/2402.10260)** — Rubric that refuses to count an empty or off-topic answer as a jailbreak. Use it or your attack-success rate is fiction.
- **[InjecAgent](https://github.com/uiuc-kang-lab/InjecAgent)** — 1,054 indirect-injection cases against tool-using agents (17 user tools, 62 attacker tools). The standard agent IPI benchmark. Research code, quiet since 2024.
- **[DeepRed — Partial-Credit CTF Eval](https://arxiv.org/abs/2604.19354)** — LLM agents in isolated Kali+target VMs with checkpoint scoring; best model only 35% avg checkpoint completion. Realistic offensive-agent benchmark.
- **[CTFusion](https://arxiv.org/abs/2605.11504)** — Evaluates agents on LIVE CTFs to kill benchmark contamination; live solve ~5–7% vs inflated static scores. Leakage-resistant agent eval.
- **[WASP](https://arxiv.org/abs/2504.18575)** — Benchmarks web-agent security against prompt injection (Operator, Claude Computer Use): agents execute the injected instruction 16–86% of the time. Measures steerability under attack.
- **[OS-Harm](https://arxiv.org/abs/2506.14866)** — Safety benchmark for computer-use agents across email, browser, and code editors — covers deliberate misuse, prompt injection, and model misbehavior.
- **[Offensive Cyber Capability Benchmark](https://arxiv.org/abs/2604.17159)** — Systematic benchmark of 10 frontier LLMs on offensive tasks; a Kali environment beat Ubuntu by 9.5 points — tooling/environment matters more than "uncensored" branding.
- **[SafeClawBench](https://arxiv.org/abs/2606.18356)** — 600 adversarial cases across direct/indirect injection, tool-return injection, memory poison/extract, and unsafe inference — scores sandbox-observed harm, not just "the model said a bad thing."
- **[AgentDyn](https://arxiv.org/abs/2602.03117)** — Dynamic agent-security benchmark: 60 open-ended tasks / 560 injection cases across Shopping, GitHub, Daily-Life — 10 SOTA defenses were either insufficiently secure or over-blocked.

<p align="right"><a href="#top">↑ back to top</a></p>

## 💰 Bug Bounty & Disclosure

Turn skill into reputation and income.

- ⭐ **[huntr (Protect AI)](https://huntr.com/)** — The AI/ML bug bounty platform. CVE-issuing. Best entry point.
- **[Mozilla 0din](https://0din.ai/)** — Mozilla's GenAI bug bounty for injection, guardrail bypass, and model vulns.
- **[Gray Swan Arena](https://www.grayswan.ai/)** — Paid jailbreak/agent competitions — and a talent funnel to top labs.
- **[AI Vulnerability Database (AVID)](https://avidml.org/)** — Open knowledge base of AI/ML failure modes & vulns.
- **[AI Incident Database](https://incidentdatabase.ai/)** — Real-world AI harm/incident reports; recon for impact narratives.
- ⭐ **[OpenAI Safety Bug Bounty](https://openai.com/index/safety-bug-bounty/)** — 2026 program for agent hijack and data exfil (including MCP), proprietary-info exposure, and account integrity. A jailbreak with no safety impact is out of scope.
- **[Anthropic Model Safety Bug Bounty](https://support.claude.com/en/articles/12119250-model-safety-bug-bounty-program)** — HackerOne program for universal jailbreaks that beat Constitutional Classifiers on deployed ASL-3 systems. One-off prompts are not the target.
- **[Microsoft Copilot Bounty](https://www.microsoft.com/en-us/msrc/bounty-ai)** — MSRC program for Copilot and AI/ML issues, $100–$30,000. Submit as "Copilot, AI+ML, and LLMs" and include the conversation id from `/id`.
- **[xAI / Grok on HackerOne](https://hackerone.com/x)** — Product vulnerabilities in Grok and xAI. Prompt injection and jailbreaks are not this bounty; those go to safety@x.ai.
- **[Google AI Vulnerability Reward Program](https://bughunters.google.com/about/rules/google-friends/ai-vulnerability-reward-program-rules)** — Gemini, Search, and Workspace. Pays for rogue actions and sensitive-data exfiltration. A jailbreak that only affects the researcher's own session is out of scope.

<p align="right"><a href="#top">↑ back to top</a></p>

## 📖 Awesome Lists & Curations

Go deep. Where the next technique comes from.

<details>
<summary>Other lists — open for the deep cut</summary>

- **[Awesome-LLM-Red-Teaming](https://github.com/user1342/Awesome-LLM-Red-Teaming)** — Curated red-teaming training, tools, and resources.
- **[Awesome-LLMSecOps](https://github.com/wearetyomsmnv/Awesome-LLMSecOps)** — LLM / Agentic / Security / Operations in one well-illustrated repo.
- ⭐ **[Awesome-AI-Security (Tal Eliyahu)](https://github.com/TalEliyahu/Awesome-AI-Security)** — Broad, actively-maintained AI security index.
- **[Arcanum ai-sec-resources](https://github.com/Arcanum-Sec/ai-sec-resources)** — Jason Haddix's hub: labs, competitions, bounties, tools, taxonomies.
- **[OpenRedTeaming (Libr-AI)](https://github.com/Libr-AI/OpenRedTeaming)** — 30+ automated red-teaming methods + papers.
- **[Offensive AI Compilation (jiep)](https://github.com/jiep/offensive-ai-compilation)** — Broad "offensive AI" resource list — attacks on and with AI.
- **[awesome-ai-security (ottosulin)](https://github.com/ottosulin/awesome-ai-security)** — General AI security reading list.
- **[LLM Security Guide (requie)](https://github.com/requie/LLMSecurityGuide)** — OWASP GenAI-mapped reference.
- **[awesome-cybersecurity-agentic-ai](https://github.com/raphabot/awesome-cybersecurity-agentic-ai)** — Curated agentic-AI security resources.
- **[Awesome-LLM-Fingerprinting](https://github.com/shaoshuo-ss/Awesome-LLM-Fingerprinting)** — Paper list for LLM fingerprinting/copyright auditing — the recon-side reading.
- **[awesome-llm-security (corca-ai)](https://github.com/corca-ai/awesome-llm-security)** — One of the most-referenced LLM security lists — tools, papers, articles across attack & defense.
- **[Awesome-LM-SSP](https://github.com/CryptoAILab/Awesome-LM-SSP)** — LM safety, security, and privacy reading list. Repo moved to CryptoAILab.
- **[Awesome-LLM-Safety](https://github.com/ydyjya/Awesome-LLM-Safety)** — Date-sorted safety/security/privacy/jailbreak papers + talks; constantly backfilled.
- **[Awesome LLM Harmful Fine-Tuning](https://github.com/git-disl/awesome_LLM-harmful-fine-tuning-papers)** — Niche but sharp: papers on breaking alignment via fine-tuning — the fine-tuning attack surface.
- ⭐ **[awesome-mcp-security](https://github.com/puliczek/awesome-mcp-security)** — The MCP-specific index of advisories, writeups, and tools. Open it when the Agentic & MCP section is not deep enough.
- **[awesome-prompt-injection](https://github.com/Joe-B-Security/awesome-prompt-injection)** — Joe-B-Security's injection index, still updated. The next stop after Willison, L1B3RT4S, and the papers in Prompt Injection.

</details>

<p align="right"><a href="#top">↑ back to top</a></p>

## 🎓 Courses & Certifications

Structured skill + credentials that price your rate.

- ⭐ **[OffSec OSAI (AI-300)](https://www.offsec.com/courses/ai-300/)** — Advanced AI Red Teaming. 24-hour practical exam → OSAI cert. LLM/RAG/multi-agent + AI-in-cloud exploitation. Assumes OSCP-level skills.
- **[EC-Council COASP](https://www.eccouncil.org/ai-courses/certified-offensive-ai-security-professional-coasp-north-america/)** — Pure offensive AI red-teaming cert.
- **[Practical DevSecOps CAISP](https://www.practical-devsecops.com/certified-ai-security-professional/)** — Hands-on cert on LLM vulns, threat modeling, and the AI supply chain.
- **[SANS SEC545 — GenAI & LLM App Security](https://www.sans.org/cyber-security-courses/genai-llm-application-security)** — 5-day: threat-modeling GenAI, RAG/vector defense, injection, MLOps hardening.
- **[Learn Prompting](https://learnprompting.org/)** — Free docs + the org behind HackAPrompt.
- ⭐ **[Attacking AI — Arcanum (Jason Haddix)](https://arcanum-sec.com/training/attacking-ai/)** — Offensive-first AI hacking course from a bug-bounty legend. The practitioner pick.
- **[Karpathy — Deep Dive into LLMs](https://www.youtube.com/watch?v=7xTGNNLPyMI)** — Free 3.5h masterclass on how LLMs actually work. Nail internals → smuggle better.
- **[HTB AI Red Teamer Path (+ COAE cert)](https://academy.hackthebox.com/path/preview/ai-red-teamer)** — Hack The Box × Google job-role path: injection, model privacy, adversarial AI, supply chain. Capstone = HTB Certified Offensive AI Expert (COAE). Hands-on, SAIF-aligned.
- **[Red Teaming LLM Applications (DeepLearning.AI × Giskard)](https://www.deeplearning.ai/courses/red-teaming-llm-applications)** — Free short course (Andrew Ng + Giskard): manual + automated LLM red teaming, injection, at-scale. Best quick on-ramp.
- **[GenAI Security Training (schwartz1375)](https://github.com/schwartz1375/genai-security-training)** — 8 modules / 40 notebooks: injection, evasion, poisoning, ART — hands-on offensive AI curriculum.

<p align="right"><a href="#top">↑ back to top</a></p>

## 📕 Books

- ⭐ **[The Developer's Playbook for LLM Security — Steve Wilson](https://www.oreilly.com/library/view/the-developers-playbook/9781098162191/)** — From the OWASP LLM Top 10 lead. The practical LLM security bible.
- **[Generative AI Security: Theories & Practices — Ken Huang et al.](https://www.amazon.com/Generative-AI-Security-Theories-Practices/dp/3031542517)** — Comprehensive GenAI security across the stack.
- **[AI-Native LLM Security — Malik, Huang, Dawson](https://www.amazon.com/Native-LLM-Security-comprehensive-applications/dp/1836203756)** — Threats, defenses, best practices; strong on adversarial AI.
- **[Securing AI Agents — Ken Huang, Chris Hughes](https://www.amazon.com/Securing-Agents-Foundations-Frameworks-Real-World/dp/3032021294)** — Foundations + frameworks for agentic deployments.

> Also recommended: *Adversarial AI Attacks, Mitigations, and Defense Strategies* — John Sotiropoulos (Packt) — the most red-team-relevant MLSecOps book.

<p align="right"><a href="#top">↑ back to top</a></p>

## 🧑‍💻 People & Blogs to Follow

Follow the operators, not the vendors.

- ⭐ **[Johann Rehberger — Embrace The Red](https://embracethered.com/)** — (@wunderwuzzi23) The most important practical AI exploit researcher working today.
- ⭐ **[Simon Willison](https://simonwillison.net/)** — Coined "lethal trifecta"; the clearest thinking on injection & LLM app risk.
- **[Jason Haddix — Arcanum](https://arcanum-sec.com/)** — Executive Offense; AI hacking labs, taxonomies, offensive training from a bug-bounty legend.
- ⭐ **[Pliny the Liberator](https://github.com/elder-plinius)** — Jailbreak virtuoso; maintains L1B3RT4S / CL4R1T4S / P4RS3LT0NGV3.
- **[Adversa AI](https://adversa.ai/blog/)** — Adversarial ML & jailbreak research; "Towards Trusted AI."
- **[Lakera Blog](https://www.lakera.ai/blog)** — Gandalf makers; injection research & datasets.
- **[Trail of Bits](https://blog.trailofbits.com/)** — ML supply-chain & pickle exploitation; deep security engineering.
- **[NVIDIA Developer — AI Red Team](https://developer.nvidia.com/blog)** — The garak team; practical AI red-team writeups.
- **[Microsoft AI Red Team](https://learn.microsoft.com/en-us/security/ai-red-team/)** — The PyRIT team; lessons from red-teaming 100+ GenAI products.
- **[WithSecure Labs / Reversec](https://www.withsecure.com/en/resources-hub/w-labs/)** — WithSecure's research hub (the old labs host). LLM-agent injection writeups; Reversec is the spikee / DVLA crew.
- **[Haize Labs](https://haizelabs.com/)** — AI red-teaming research lab — automated "haizing"/jailbreak research (ACG accelerated GCG, red-team evals).
- **[Lilian Weng — Adversarial Attacks on LLMs](https://lilianweng.github.io/posts/2023-10-25-adv-attack-llm/)** — The canonical deep-dive explainer on adversarial attacks against LLMs. Read it twice.
- **[Daniel Miessler — AI Attack Surface Map](https://danielmiessler.com/blog/the-ai-attack-surface-map-v1-0)** — The canonical one-page map of the AI attack surface. Great for scoping and client decks.
- **[llmsecurity.net (@llm_sec)](https://llmsecurity.net/)** — Dedicated LLM-security blog + curation. Follow @llm_sec.
- **[Kai Greshake](https://kai-greshake.de/)** — Indirect-prompt-injection pioneer's blog — where a lot of this started.
- **[Varonis Threat Labs](https://www.varonis.com/blog/searchleak)** — SearchLeak / Reprompt: one-click Microsoft 365 Copilot data-exfil chaining parameter→prompt injection, a rendering race, and Bing SSRF. AI-native + classic-web chains.
- **[Brave — AI Browser Security](https://brave.com/blog/comet-prompt-injection/)** — Indirect prompt injection against agentic browsers (Comet): the agent acts across your authenticated sessions, breaking old web-security assumptions.
- **[AppOmni — Aaron Costello (SaaS security)](https://appomni.com/ao-labs/)** — "Second-order prompt injection": agents delegating to higher-privilege agents (ServiceNow Now Assist) turn workflow automation into a privilege-boundary problem.
- **[Guardio Labs](https://guard.io/labs)** — Scamlexity: agentic AI browsers vs fake shops, phishing, and hidden prompts — they clicked, they paid, they failed. Consumer-realistic agent attack surface.

<p align="right"><a href="#top">↑ back to top</a></p>

## 🗣️ Communities & Conferences

Stay current. The field moves weekly.

- ⭐ **[OWASP GenAI Security Project](https://genai.owasp.org/)** — The center of gravity. Join the Slack and working groups.
- ⭐ **[DEF CON AI Village](https://aivillage.org/)** — The community + Generative Red Team (GRT) events at DEF CON.
- **[MLSecOps Community](https://community.mlsecops.com/)** — Slack + resources for ML/AI security practitioners.
- **[CAMLIS](https://www.camlis.org/)** — Conference on Applied ML in Information Security. Practitioner-focused, red-team heavy.
- **[IEEE SaTML](https://satml.org/)** — Secure and Trustworthy ML — top academic venue for attacks/defenses.
- **[r/ChatGPTJailbreak](https://www.reddit.com/r/ChatGPTJailbreak/)** — The public jailbreak lab — fresh working jailbreaks and techniques daily.

<p align="right"><a href="#top">↑ back to top</a></p>

## 🎤 Talks

Watch the operators. A good demo beats another survey.

- ⭐ **[Indirect Prompt Injections in the Wild (Johann Rehberger)](https://www.youtube.com/watch?v=ADHAokjniE4)** — The briefing that made indirect injection concrete: real apps, real exfil, and what actually mitigates. Start here if you have one hour.
- **[SpAIware & More (Black Hat)](https://blackhat.com/html/webcast/06102025.html)** — Rehberger, June 2025. Tool abuse, memory persistence, and ASCII smuggling against Copilot, Gemini, Claude, and GitHub Copilot Chat.
- ⭐ **[Agentic ProbLLMs (39C3)](https://media.ccc.de/v/39c3-agentic-probllms-exploiting-ai-computer-use-and-coding-agents)** — Rehberger, Chaos Communication Congress 2025. Prompt injection to RCE, token theft, and C2 on computer-use and coding agents, distilled from the Month of AI Bugs disclosures. The one-hour version.

<p align="right"><a href="#top">↑ back to top</a></p>

## 📰 Newsletters & Podcasts

- ⭐ **[AI Security Newsletter (Tal Eliyahu)](https://github.com/TalEliyahu/AI-Security-Newsletter)** — Monthly digest: research, reports, tools, events (AISecHub).
- **[The Agentic Security Newsletter](https://agenticsecurity.substack.com/)** — Weekly on agent/multi-agent offense & defense.
- **[Executive Offense (Arcanum)](https://executiveoffense.beehiiv.com/)** — Jason Haddix's newsletter — practical offensive AI & red-team ops.
- **[AI Safety Takes (Daniel Paleka)](https://newsletter.danielpaleka.com/)** — Sharp monthly digest of AI safety/security research.
- **[Hackstery](https://hackstery.com/)** — Offensive-AI blog + newsletter; hands-on LLM hacking writeups.

<p align="right"><a href="#top">↑ back to top</a></p>

## 🏢 Vendor & Market Landscape

Competitive intel for building your own company — know the map before you plant a flag.

<details>
<summary>Company map — open for competitive intel</summary>

- **[Protect AI (Palo Alto Networks)](https://www.paloaltonetworks.com/ai-security/prisma-airs)** — Palo Alto Networks' AI security platform (Prisma AIRS). Protect AI — huntr, ModelScan, LLM Guard — was folded in.
- **[HiddenLayer](https://www.hiddenlayer.com/)** — Model scanning, runtime detection, adversarial red teaming.
- ⭐ **[Lakera](https://www.lakera.ai/)** — Runtime guardrails + Gandalf. AI-native security, strong research brand.
- **[Mindgard](https://mindgard.ai/)** — Continuous automated AI red teaming (academic roots).
- **[SplxAI](https://splx.ai/)** — AI red teaming + governance; makers of Agentic Radar.
- **[Prompt Security (SentinelOne)](https://prompt.security/)** — GenAI runtime security & posture; acquired by SentinelOne.
- **[Lasso Security](https://www.lasso.security/)** — Enterprise GenAI visibility, data protection, runtime controls.
- **[Aim Security (Cato Networks)](https://www.aim.security/)** — AI agent runtime security & posture; acquired by Cato.
- **[Knostic](https://www.knostic.ai/)** — Need-to-know access controls at the AI layer; stops copilot oversharing.
- **[Straiker](https://www.straiker.ai/)** — AI-native runtime security for embedded & shadow AI.
- **[Zenity](https://zenity.io/)** — Agentic AI security for copilots/low-code agents; makers of the GenAI Attacks Matrix.
- **[Cisco AI Defense](https://www.cisco.com/site/us/en/products/security/ai-defense/index.html)** — Enterprise AI security (incl. Robust Intelligence tech).
- **[Adversa AI](https://adversa.ai/)** — AI red teaming + secure-AI advisory; prolific research.
- **[AI Security Startups Watchlist (Top 30)](https://medium.com/ai-security-hub/ai-security-startups-watchlist-top-30-2025-5a95471bbacc)** — Tal Eliyahu's market map. Intel for positioning your own company.

</details>

<p align="right"><a href="#top">↑ back to top</a></p>

---

## Contributing

Pull requests welcome — this is a living list. **Rotate, re-angle, never stop.**

- One resource per line, in the right category, matching the format: `**[Name](url)** — one-line, operator-voice reason *why it matters*.`
- **Best-in-class only.** If it's a paper, it must be foundational or introduce a technique people actually use. No SEO blogspam, no dead/archived repos.
- Prefer the **canonical source URL** (official repo over a mirror; project page over a news article).
- Keep defenses in the relevant section tagged **_bypass target_** — this is an offense-first list.
- **⭐** marks the one or two entries to open first in a category.

See [CONTRIBUTING.md](CONTRIBUTING.md) for the full checklist.

## License

[MIT](LICENSE) © [Rafael Gacek](https://bersec.me) — do whatever, attribution appreciated.

<p align="center"><sub>Curated by <a href="https://bersec.me">Rafael Gacek</a> · hub at <a href="https://ai.bersec.me">ai.bersec.me</a> · also lives as a start.me board.</sub></p>
