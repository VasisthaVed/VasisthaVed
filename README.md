<div align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=220&section=header&text=Vasistha%20Ved&fontSize=60&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=AI%20%C3%97%20Security%20Engineer&descAlignY=58&descSize=20" alt="Vasistha Ved" />
</div>

<div align="center">
  <a href="https://github.com/VasisthaVed">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&duration=3000&pause=800&color=8B5CF6&center=true&vCenter=true&width=680&lines=Building+security-minded+AI+tooling;LLM+security+%C2%B7+Cloud+auditing+%C2%B7+Agent+observability;Python+for+reach+%C2%B7+Rust+for+reliability" alt="Typing SVG" />
  </a>
</div>

<p align="center">
  <a href="https://github.com/VasisthaVed"><img src="https://img.shields.io/badge/GitHub-VasisthaVed-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
  <img src="https://img.shields.io/badge/Focus-AI%20%C3%97%20Security-8B5CF6?style=for-the-badge" alt="Focus: AI x Security" />
  <img src="https://img.shields.io/badge/Open%20to-collaboration-10B981?style=for-the-badge" alt="Open to collaboration" />
</p>

---

## About

Security-minded engineer building tools where **AI meets security** - gateways that catch adversarial input, auditors that explain cloud misconfigurations, and tooling that makes what an agent did observable.

- **Shipped:** [mcpflight](https://github.com/VasisthaVed/mcpflight) `v0.2.0` - observability for MCP. Captures, measures, replays and verifies agent tool traffic. Rust, on [crates.io](https://crates.io/crates/mcpflight) and [GitHub Releases](https://github.com/VasisthaVed/mcpflight/releases).
- **Interests:** LLM security (prompt injection, adversarial normalization, homoglyph detection), cloud & application security, MCP / agent observability
- **Toolbox:** Python for fast iteration, Rust when it has to be one reliable binary
- **Open to:** collaborating on security tooling for agents and developer workflows
- **Ask me about:** MCP observability, context tax, LLM guardrails, AWS security auditing, scanner triage

## Now shipping: mcpflight

Every agent stack pays a hidden tax: tool schemas in the context window, slow tool calls, silent empty results, and no record of what the agent actually sent. `mcpflight` wraps any MCP server and answers those questions locally - redacted by default, replayable offline.

<p>
  <a href="https://crates.io/crates/mcpflight"><img src="https://img.shields.io/crates/v/mcpflight?style=flat-square&color=8B5CF6" alt="crates.io version" /></a>
  <a href="https://crates.io/crates/mcpflight"><img src="https://img.shields.io/crates/d/mcpflight?style=flat-square" alt="crates.io downloads" /></a>
  <a href="https://github.com/VasisthaVed/mcpflight/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/VasisthaVed/mcpflight/ci.yml?branch=main&style=flat-square&label=CI" alt="CI" /></a>
  <a href="https://github.com/VasisthaVed/mcpflight/blob/main/LICENSE-APACHE"><img src="https://img.shields.io/badge/license-Apache--2.0-blue?style=flat-square" alt="License" /></a>
</p>

```bash
cargo install mcpflight

mcpflight wrap -- npx -y @modelcontextprotocol/server-filesystem .
mcpflight stats     # per-tool latency, error rate, context tax
mcpflight verify    # drift-check the live server against the recording
mcpflight replay    # re-run the recorded session offline
```

Tested against real MCP servers and hosted Nemotron models: three servers in one working session, 39 frames, **0 dropped**, per-tool latency from 0.4 ms (file ops) to 20 s (model calls), with tool errors and malformed frames classified correctly.

## Selected work

| Project | What it does | State |
|---|---|---|
| [**mcpflight**](https://github.com/VasisthaVed/mcpflight) | MCP traffic capture, context-tax measurement, replay and drift verification. Single Rust binary, SQLite sessions, keyed manifest hashes. | `v0.2.0` released |
| [**siftsec**](https://github.com/VasisthaVed/siftsec) | Dedupes findings from the scanners you already run and computes reachability to sensitive data with a witness path. | `v0.1` - ingest, dedup, reachability graph shipped (CLI + prioritization in `v0.2`) |
| [**CloudGuard-AI**](https://github.com/VasisthaVed/CloudGuard-AI) | AWS CSPM CLI: multi-region scans, CIS IAM checks, plain-English findings, interactive follow-ups, auto-fix scripts, network sanitisation before any API call. | `v2.0` - 35 tests |
| [**PromptGuard**](https://github.com/VasisthaVed/PromptGuard) | LLM input defense: adversarial normalization (Base64/URL/hex/rot13), homoglyph and script-mixing detection, session-level probe tracking, forensic reports. | library + CLI |
| [**proofpost-pipeline**](https://github.com/VasisthaVed/proofpost-pipeline) | Deterministic fact compiler that turns verified engineering activity into reviewable posts. AI extracts, a human approves, nothing publishes unapproved. | `v1.2` |
| [**network-security-monitoring**](https://github.com/VasisthaVed/network-security-monitoring) | NSM and threat detection: FastAPI + React dashboard, ML anomaly detection, Suricata integration, alerting. | early |

### Also in the workshop

| Project | What it does |
|---|---|
| [deepfake-detector](https://github.com/VasisthaVed/deepfake-detector) | Lightweight deepfake detection for ordinary PCs - HuggingFace ViT model, confidence scoring, local dashboard. |
| [NIDS](https://github.com/VasisthaVed/NIDS) | ML network intrusion detection - real-time capture, 42 flow features, XGBoost detection, dashboard. |
| [password-manager](https://github.com/VasisthaVed/password-manager) | Offline password manager - encrypted SQLite vault, generator, strength meter, Tkinter UI. |
| [Aira](https://github.com/VasisthaVed/Aira) | Local-first personalization layer for LLMs - intent analysis, model routing, profile-aware prompts. |

## Tech Stack

<div align="center">
  <img src="https://skillicons.dev/icons?i=py,rust,aws,sqlite,git,github,githubactions&theme=dark" alt="Python, Rust, AWS, SQLite, Git, GitHub, GitHub Actions" />
</div>

## GitHub Activity

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=VasisthaVed&show_icons=true&theme=tokyonight&hide_border=true&hide=stars,issues&hide_rank=true" alt="GitHub stats" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=VasisthaVed&layout=compact&theme=tokyonight&hide_border=true&langs_count=6" alt="Top languages" />
  <br/>
  <img src="https://github-readme-streak-stats.demolab.com?user=VasisthaVed&theme=tokyonight&hide_border=true" alt="GitHub streak" />
</div>

---

<p align="center">
  <sub>If any of these projects is useful to you, open an issue or leave a star - it helps.</sub>
</p>

<div align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=120&section=footer" alt="footer" />
</div>
