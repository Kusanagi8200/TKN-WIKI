#### **`THE KUZ NETWORK - CURRENT PROJECTS AND ARCHITECTURE`**

[![GITHUB](https://img.shields.io/badge/GITHUB-555555?style=flat-square&logo=github&logoColor=white)](https://github.com/Kusanagi8200/TKN-WIKI)&#8202;![DOCUMENTATION](https://img.shields.io/badge/DOCUMENTATION-555555?style=flat-square)&#8202;![ARCHITECTURE](https://img.shields.io/badge/ARCHITECTURE-555555?style=flat-square)&#8202;![LOCAL AI](https://img.shields.io/badge/LOCAL%20AI-555555?style=flat-square)

**BUILD LOCAL. KEEP CONTROL. OWN THE STACK.**

**Reference date --> 2026-12-02**

This wiki covers the **current THE KUZ NETWORK project portfolio**, its operating infrastructure, connections and documented capabilities. It is not a catalogue of every GitHub repository ever created. Only the current projects are represented in the architecture.

**Scope rule -->** A current development project is not necessarily a deployed production service. Architecture and published evidence are documented separately from runtime availability; no live host inspection was performed for this update.


---

#### **`TABLE OF CONTENTS`**

Select a section to expand or collapse its contents. All sections are closed by default.

<details>
<summary><strong><code>1. OVERVIEW</code></strong></summary>

---

#### **`1. OVERVIEW`**

THE KUZ NETWORK combines a private Linux AI lab, a public website, development repositories and controlled integrations with external platforms.

| Layer | Current components | Purpose |
|---|---|---|
| Local AI lab | **fhc2**, **fhc** | Local inference, experimentation, multi-node orchestration |
| Main AI application | **KUZAI-CHAT**, **GIT-RAG** | Private assistant, search, files, repository context and voice |
| Research | **Mini-Kuzai**, **KUZ-LLM-DUO-PROJECT** | Transformer training and distributed model conversations |
| Public presentation | **KUZAI.ORG-VS2** | Website and isolated browser-only AI demo |
| Publishing | **KUZ-DIN**, **Mini-Kuzai_YOUTUBE** | GitHub-to-LinkedIn automation and video publishing |
| Operations and security | **KUZ-TERMUX-RESULTS**, **KUZ-CYBER**, **KUZ-METRIKS**, **KuzFollow** | Mobile diagnostics, authorized assessment, analytics and GitHub utilities |
| Experimental blockchain | **KUZCOIN** | ERC-20 test token on Base Sepolia, not deployed |
| Documentation | **TKN-WIKI** | This current architecture reference |


</details>

<details>
<summary><strong><code>2. INFRASTRUCTURE</code></strong></summary>

---

#### **`2. INFRASTRUCTURE`**

| System | Function | Documented details | Access |
|---|---|---|---|
| **fhc2** | Primary Linux workstation and AI runtime | Ubuntu 24.04.4, Intel i9-13900H, 32 GB RAM, NVIDIA RTX 5060 8 GB | Private / LAN |
| **fhc** | Second Local LLM Duo inference node | Linux Mint 21.3, NVIDIA RTX 3050 4 GB | Private / LAN |
| **Infomaniak VPS Lite** | KUZAI.ORG website and KUZ-DIN | Debian 13, Apache2, PHP, Python / FastAPI, systemd | Public, limited to intended web services |
| **Android / Termux** | Mobile administration and Git reporting | Bash, SSH, Git, GitHub CLI | Operator-controlled |
| **GitHub - Kusanagi8200** | Source code, discussions and receipts | Git, GitHub API and signed webhooks | Public/private per repository |
| **LWS** | Domain registration and authoritative DNS | Provider administration | External infrastructure provider |

The hosting model contains **one documented public VPS on Infomaniak**. The previously confirmed IPv4 for KUZAI.ORG was **83.228.192.116** (2026-10-30). Confirm DNS and host routing before administrative operations.

**Isolation** - The local AI workloads on fhc2/fhc are not exposed through the public KUZAI.ORG frontend demonstration.


</details>

<details>
<summary><strong><code>3. CURRENT ARCHITECTURE SYNOPTIC</code></strong></summary>

---

#### **`3. CURRENT ARCHITECTURE SYNOPTIC`**

~~~mermaid
flowchart TB
  VISITOR["Public visitor"] --> SITE["KUZAI.ORG<br/>Website and browser-only demo"]
  OPERATOR["Operator"] --> TERMUX["Android / Termux"]
  OPERATOR --> APP["KUZAI-CHAT<br/>Private local web UI"]

  subgraph PUBLIC["PUBLIC HOSTING - INFOMANIAK VPS"]
    SITE
    DIN["KUZ-DIN<br/>FastAPI and systemd"]
  end

  subgraph LAB["PRIVATE LOCAL AI LAB"]
    FHC2["fhc2<br/>Ubuntu and RTX 5060"]
    FHC["fhc<br/>Linux Mint and RTX 3050"]
    APP
    LLMA["llama.cpp<br/>Qwen3-8B"]
    LLMB["llama.cpp<br/>Granite 3.1-3B"]
    SEARCH["SearXNG"]
    TTS["Piper TTS"]
    RAG["GIT-RAG"]
    DUO["LLM Duo<br/>Python orchestrator"]
    MINI["Mini-Kuzai<br/>From-scratch Transformer"]
    VIDEO["Video renderer<br/>FFmpeg and Piper"]
    FHC2 --> APP
    FHC2 --> DUO
    FHC2 --> MINI
    FHC2 --> VIDEO
    FHC2 --> LLMA
    FHC --> LLMB
    APP --> LLMA
    APP --> SEARCH
    APP --> TTS
    APP --> RAG
    DUO --> LLMA
    DUO --> LLMB
  end

  TERMUX -->|SSH| DIN
  TERMUX -->|SSH| FHC2
  TERMUX -->|Git reports| GITHUB["GitHub<br/>Code, Discussions and receipts"]
  RAG -->|Authorized Git operations| GITHUB
  MINI -->|Milestones and receipts| GITHUB
  GITHUB -->|Signed webhook| DIN
  VIDEO -->|SCP / SSH media transfer| DIN
  VIDEO -->|YouTube Data API| YOUTUBE["YouTube"]
  DIN -->|LinkedIn API| LINKEDIN["LinkedIn"]

  SITE -.->|Analytics integration to verify| METRICS["KUZ-METRIKS"]
  CYBER["KUZ-CYBER<br/>Authorized security assessment"] -.-> SITE
  FOLLOW["KuzFollow"] -->|GitHub API| GITHUB
  COIN["KUZCOIN<br/>Contract not deployed"] -.->|Planned JSON-RPC| BASE["Base Sepolia"]
~~~

**Legend** - Solid connectors are documented architecture paths. Dashed connectors indicate a current project with an unverified runtime integration or an operation not yet deployed. The diagram does not confirm real-time reachability.


</details>

<details>
<summary><strong><code>4. KUZAI-CHAT - LOCAL AI APPLICATION</code></strong></summary>

---

#### **`4. KUZAI-CHAT - LOCAL AI APPLICATION`**

**Repository -->** https://github.com/Kusanagi8200/KUZAI-CHAT

**Documented release -->** 1.0.0-beta.1 (pre-release).

**Software -->** Apache2, PHP, JavaScript, CSS, llama.cpp, SearXNG, Piper TTS and systemd.

Main capabilities:

- Private local chat with Qwen3-8B-Instruct Q5_K_M and generation controls.
- Controlled context injection from local SearXNG search.
- File uploads and text/code/log analysis.
- Voice synthesis via Piper with a documented fallback.
- Custom LLM profiles and system prompts.
- GIT-RAG repository indexing, retrieval and controlled Git operations.
- Local status, health and service checks.

| Component | Documented interface |
|---|---|
| Chat | /api/chat.php |
| Voice | /api/tts.php |
| Web search | /api/web-search.php |
| Status | /api/status.php |
| GIT-RAG | /repos, /files, /query |
| Model inference | Local llama.cpp HTTP API |

Validate bound ports and active services on fhc2 before operational use.


</details>

<details>
<summary><strong><code>5. KUZAI.ORG-VS2 - PUBLIC WEBSITE AND DEMONSTRATION</code></strong></summary>

---

#### **`5. KUZAI.ORG-VS2 - PUBLIC WEBSITE AND DEMONSTRATION`**

**Repository -->** https://github.com/Kusanagi8200/KUZAI.ORG-VS2

**Website -->** https://kuzai.org/

**Public demo -->** https://kuzai.org/demo/

**Mini-Kuzai project page -->** https://kuzai.org/index.php?page=mini-kuzai

The website presents the project, its milestones and a **frontend-only** demonstration of KUZAI-CHAT. The demonstration is isolated from internal model inference, file storage, private Git repositories and local application endpoints.

KUZAI.ORG-VS2 and KUZAI-CHAT follow separate release cycles.


</details>

<details>
<summary><strong><code>6. KUZ-LLM-DUO-PROJECT - TWO-MODEL EXPERIMENT</code></strong></summary>

---

#### **`6. KUZ-LLM-DUO-PROJECT - TWO-MODEL EXPERIMENT`**

**Repository -->** https://github.com/Kusanagi8200/KUZ-LLM-DUO-PROJECT

| Node | Role | Documented model |
|---|---|---|
| fhc2 | Orchestration, web control and main inference | Qwen3-8B-Instruct Q5_K_M |
| fhc | Secondary inference | Granite-3.1-3B-Instruct Q4_K_M |

The Python orchestrator coordinates an A/B model conversation over the LAN, preserving turn order, prompts and transcripts. This is a private research system distinct from the main KUZAI-CHAT user-facing workflow.


</details>

<details>
<summary><strong><code>7. MINI-KUZAI - ORIGINAL TRANSFORMER RESEARCH</code></strong></summary>

---

#### **`7. MINI-KUZAI - ORIGINAL TRANSFORMER RESEARCH`**

**Repository -->** https://github.com/Kusanagi8200/Mini-Kuzai

Mini-Kuzai develops a decoder-only Transformer from scratch with Python, PyTorch and CUDA, without pretrained weights.

| Metric / control | Latest documented value |
|---|---|
| Phase | 03 |
| Parameters | 1,184,512 |
| Tokenizer | Byte-BPE, vocabulary 1,024 |
| Controlled conversations | 107 TRAIN / 36 VALIDATION / 36 BLIND |
| Training lineage | V62 resumed under V81 |
| Optimizer steps | 136 |
| Exposure tokens | 1,181,302 |
| Best validation loss | 4.030447 |
| Last completed scientific step | V83 CLOSED |
| Training authorization | NOT AUTHORIZED |
| BLIND access | CLOSED |
| Next step | V84 NOT STARTED |

Mini-Kuzai is a **research model**, not the production model used by KUZAI-CHAT. Do not start new training without authorization.


</details>

<details>
<summary><strong><code>8. PUBLISHING PIPELINE - KUZ-DIN AND YOUTUBE</code></strong></summary>

---

#### **`8. PUBLISHING PIPELINE - KUZ-DIN AND YOUTUBE`**

**KUZ-DIN -->** \`Kusanagi8200/KUZ-DIN\` (private)

**YouTube automation -->** https://github.com/Kusanagi8200/Mini-Kuzai_YOUTUBE

**YouTube channel -->** https://www.youtube.com/channel/UC9MDfq5s-6j_twe4xJH_XXA

Validated cross-channel process:

1. Mini-Kuzai completes a validated DEV-FLOW milestone and records evidence on GitHub.
2. GitHub Discussions sends signed events to KUZ-DIN over HTTPS.
3. KUZ-DIN uses an SQLite delivery journal, authorization gates and duplicate protection.
4. The video pipeline generates a 1080 x 1920, 60-second Short using FFmpeg, Piper and project branding.
5. The video worker uploads to YouTube with OAuth.
6. Video media is transferred from fhc2 to the VPS over SCP/SSH when required for LinkedIn native-video publication.
7. KUZ-DIN publishes eligible items on the personal LinkedIn profile using OAuth and LinkedIn APIs.

**Publication policy -->** From V83 onward, the eligible FINAL publication uses the native-video flow rather than a duplicate text-only FINAL post. The START text path remains separate. Company-page reposting is manual.


</details>

<details>
<summary><strong><code>9. CURRENT OPERATIONS AND UTILITY PROJECTS</code></strong></summary>

---

#### **`9. CURRENT OPERATIONS AND UTILITY PROJECTS`**

| Project | Repository | Purpose | Documented state |
|---|---|---|---|
| KUZ-TERMUX-RESULTS | Private | Termux command diagnostics, timestamped reports and reviewed Git publication | Script and workflow documented |
| KUZ-CYBER | Private | Authorized black-box assessment of KUZAI assets | Testing safeguards and recovery prerequisites apply |
| KUZ-METRIKS | Private | PHP beacon, MySQL analytics collector and dashboard | Current project; runtime deployment not reconfirmed |
| KuzFollow | [Public](https://github.com/Kusanagi8200/KuzFollow) | GitHub follower/following analysis and explicitly authorized changes | Bash and PHP tooling documented |
| TKN-WIKI | [Public](https://github.com/Kusanagi8200/TKN-WIKI) | Current infrastructure and project reference | Maintained here |

A current repository or documented integration does not prove that its service is live. KUZ-METRIKS is included as a project, not asserted to be in production.

**Security and recovery** - fhc2 has a documented external Timeshift snapshot. VPS restoration coverage and current offsite backups must be verified before disruptive changes. Never publish secrets, private credentials or unreviewed command outputs.


</details>

<details>
<summary><strong><code>10. KUZCOIN - ERC-20 TESTNET PROJECT</code></strong></summary>

---

#### **`10. KUZCOIN - ERC-20 TESTNET PROJECT`**

**Repository -->** https://github.com/Kusanagi8200/KUZCOIN

| Property | Specification |
|---|---|
| Token | KUZAI Coin |
| Symbol | KUZ |
| Network | Base Sepolia testnet |
| Chain ID | 84532 |
| Standard | ERC-20 |
| Initial supply | 10,000,000 KUZ |
| Decimals | 18 |
| Distribution | Free test tokens |
| State | Initial source published, contract not deployed, no distribution |

KUZCOIN explores wallet addresses, EVM transactions, transfers and gas payment with test ETH. It does not host a new blockchain on the VPS.


</details>

<details>
<summary><strong><code>11. CONNECTOR INVENTORY</code></strong></summary>

---

#### **`11. CONNECTOR INVENTORY`**

| From | To | Connector | Role |
|---|---|---|---|
| Browser | KUZAI-CHAT | Local HTTP | AI conversation |
| KUZAI-CHAT | llama.cpp | Local inference HTTP API | LLM requests |
| KUZAI-CHAT | SearXNG | Local HTTP | Web search |
| KUZAI-CHAT | GIT-RAG | Local HTTP | Repository context |
| KUZAI-CHAT | Piper | Local service | Voice generation |
| GIT-RAG | GitHub | Authorized Git/SSH | Repository retrieval and controlled updates |
| Local LLM Duo | fhc2 and fhc | LAN HTTP | Model-to-model exchanges |
| Mini-Kuzai | GitHub Discussions | GitHub API and Git | DEV-FLOW evidence |
| GitHub | KUZ-DIN | HMAC-SHA256 signed webhook | Publication events |
| fhc2 | KUZ-DIN | SCP/SSH | Video transfer |
| KUZ-DIN | LinkedIn | OAuth and LinkedIn APIs | Publication |
| Media worker | YouTube | OAuth and YouTube Data API | Shorts publication |
| Termux | Infomaniak VPS | SSH | Mobile administration |
| Termux | GitHub | Git and GitHub CLI | Reviewed reports |
| KuzFollow | GitHub | GitHub API | Social graph management |
| KUZ-METRIKS | Public site | Analytics beacon integration | Runtime to verify |
| KUZCOIN | Base Sepolia | EVM JSON-RPC | Planned testnet transactions |


</details>

<details>
<summary><strong><code>12. CURRENT PROJECT REPOSITORIES</code></strong></summary>

---

#### **`12. CURRENT PROJECT REPOSITORIES`**

This is a **scope-controlled project index**, not a complete list of all repositories visible in the account.

| Area | Project |
|---|---|
| AI application | [KUZAI-CHAT](https://github.com/Kusanagi8200/KUZAI-CHAT) |
| Public web | [KUZAI.ORG-VS2](https://github.com/Kusanagi8200/KUZAI.ORG-VS2) |
| Distributed models | [KUZ-LLM-DUO-PROJECT](https://github.com/Kusanagi8200/KUZ-LLM-DUO-PROJECT) |
| Original model research | [Mini-Kuzai](https://github.com/Kusanagi8200/Mini-Kuzai) |
| Media production | [Mini-Kuzai_YOUTUBE](https://github.com/Kusanagi8200/Mini-Kuzai_YOUTUBE) |
| Publishing connector | KUZ-DIN (private) |
| Security research | KUZ-CYBER (private) |
| Mobile diagnostics | KUZ-TERMUX-RESULTS (private) |
| Metrics project | KUZ-METRIKS (private) |
| GitHub utilities | [KuzFollow](https://github.com/Kusanagi8200/KuzFollow) |
| Blockchain experiment | [KUZCOIN](https://github.com/Kusanagi8200/KUZCOIN) |
| Architecture reference | [TKN-WIKI](https://github.com/Kusanagi8200/TKN-WIKI) |


</details>

<details>
<summary><strong><code>13. VERIFICATION PRIORITIES</code></strong></summary>

---

#### **`13. VERIFICATION PRIORITIES`**

1. Confirm the current Infomaniak Apache virtual hosts, KUZ-DIN service and DNS mappings.
2. Verify fhc2 / fhc inference, GIT-RAG, search, voice and multi-model orchestration services.
3. Validate publication receipts, webhook and systemd worker state without replaying prior publications.
4. Check the KUZ-METRIKS runtime before marking its analytics integration as production.
5. Verify the backup and restore plan before any high-risk security action.

**Source priority -->** Current project READMEs and signed/recorded delivery evidence. This document describes the current project portfolio; it deliberately does not include unrelated archived installations.

</details>

---

**THE KUZ NETWORK - KUSANAGI8200 - @2026**
