# THE KUZ NETWORK - Infrastructure and Ecosystem

**BUILD LOCAL. KEEP CONTROL. OWN THE STACK.**

**Architecture reference - 2026-12-02**

This is the maintained overview of THE KUZ NETWORK - infrastructure, local artificial intelligence, web applications, connectors, publishing, administration, security and research.

**Evidence policy** - Repository inventory was checked on 2026-12-02. Infrastructure roles are based on project documentation and prior operator checks, not a live DNS or runtime audit. A documented service must not automatically be considered active.

## 1. Architecture principles

- Local-first inference, private models, local files and operator-controlled repositories.
- Separate local AI runtime from Internet-facing presentation and integration services.
- GitHub for code, version history, technical documentation, Discussions and verified receipts.
- Explicit authorization for changes, publications and security testing.
- Reproducible, auditable and replaceable components.

## 2. Current infrastructure

| Zone | System | Role | Documented technologies | Exposure |
|---|---|---|---|---|
| Local lab | **fhc2** | Primary AI workstation and orchestration, KUZAI-CHAT, Mini-Kuzai and video rendering | Ubuntu 24.04.4, Intel i9-13900H, 32 GB RAM, NVIDIA RTX 5060 8 GB, llama.cpp, Python, PHP, CUDA | Private / LAN |
| Local lab | **fhc** | Secondary LLM Duo inference node | Linux Mint 21.3, NVIDIA RTX 3050 4 GB, llama.cpp | Private / LAN |
| Public hosting | **Infomaniak VPS Lite** | KUZAI.ORG website and KUZ-DIN integration layer | Debian 13, Apache2, PHP, Python / FastAPI and systemd | Public services only |
| Operator mobile | **Android / Termux** | SSH administration and controlled command-output capture | Termux, Bash, SSH, Git and GitHub CLI | Operator-controlled |
| Source control | **GitHub - Kusanagi8200** | Repositories, Discussions, events and receipts | Git, GitHub API and webhooks | Public and private repositories |
| Registration and DNS | **LWS** | Domain registrar and authoritative DNS service | Domain and DNS management | External provider |

**Current hosting boundary** - THE KUZ NETWORK documents **one public VPS at Infomaniak**. LWS is retained for its DNS and domain-registration role, not for VPS hosting. The last documented Infomaniak IPv4 for KUZAI.ORG is **83.228.192.116** (2026-10-30). Confirm the current DNS and host routing before using this address operationally.

## 3. Global synoptic

The diagram is a **documented logical architecture**, not a live network scan. Dashed connectors indicate historical services or not-yet-deployed experiments.

~~~mermaid
flowchart TB
  USERS["Public visitors"] --> WEB["KUZAI.ORG website<br/>Presentation and frontend-only demo"]
  OP["Operator"] --> MOBILE["Android / Termux<br/>SSH, Git, diagnostics"]
  OP --> UI["KUZAI-CHAT<br/>Private web interface"]
  MOBILE -->|SSH| VPS["Infomaniak VPS Lite<br/>Debian 13, Apache2, PHP, FastAPI"]
  VPS --> WEB
  VPS --> DIN["KUZ-DIN<br/>LinkedIn publishing bridge"]

  subgraph LAB["PRIVATE LOCAL AI LAB"]
    FHC2["fhc2<br/>Ubuntu and RTX 5060"]
    FHC["fhc<br/>Linux Mint and RTX 3050"]
    MODEL_A["llama.cpp<br/>Qwen3-8B"]
    MODEL_B["llama.cpp<br/>Granite 3.1-3B"]
    SEARCH["SearXNG"]
    VOICE["Piper TTS"]
    RAG["GIT-RAG"]
    MINI["Mini-Kuzai<br/>Transformer research"]
    MEDIA["Mini-Kuzai video renderer"]
    DUO["Local LLM Duo<br/>Python orchestrator"]
    FHC2 --> MODEL_A
    FHC2 --> SEARCH
    FHC2 --> VOICE
    FHC2 --> RAG
    FHC2 --> MINI
    FHC2 --> MEDIA
    FHC2 --> DUO
    FHC --> MODEL_B
    DUO --> MODEL_A
    DUO --> MODEL_B
  end

  UI --> MODEL_A
  UI --> SEARCH
  UI --> VOICE
  UI --> RAG
  RAG --> GITHUB["GitHub<br/>Code, Discussions and receipts"]
  MINI --> GITHUB
  GITHUB -->|Signed webhook| DIN
  MEDIA -->|YouTube Data API / OAuth| YT["YouTube"]
  MEDIA -->|SCP / SSH| DIN
  DIN -->|LinkedIn API / OAuth| LI["LinkedIn"]
  MOBILE -->|Reviewed reports| GITHUB
  WEB -.->|Documented analytics| METRIKS["KUZ-METRIKS"]
  VPS -.-> LEGACY["Legacy services to revalidate<br/>Portainer, n8n, Uptime Kuma,<br/>BookStack, Kanboard, AzuraCast"]
  COIN["KUZCOIN<br/>Not deployed"] -.-> BASE["Base Sepolia testnet"]
~~~

**Legend** - Solid lines represent documented components or validated integration paths. Dashed lines represent historical or planned paths. A line is not proof that a process is running right now.

## 4. Public and web services

| Service | Address | Function | Status qualification |
|---|---|---|---|
| KUZAI.ORG | https://kuzai.org/ | Public project website | Deployment documented |
| KUZAI demo | https://kuzai.org/demo/ | Browser-only frontend demonstration | No private backend exposed |
| Mini-Kuzai web page | https://kuzai.org/index.php?page=mini-kuzai | Public project presentation | Content may lag behind research repository |
| KUZ-DIN | https://link.kuzai.org | LinkedIn data and publishing integration | Production publications documented |
| GitHub | https://github.com/Kusanagi8200 | Code and development evidence | Repository inventory verified |

The public demo must not expose internal model endpoints, local uploaded files, private Git repositories, Git-RAG contents or credentials.

### Historical service catalogue - Runtime to revalidate

| Service | Previously documented endpoint | Purpose |
|---|---|---|
| Portainer | https://docker.kuzlab.org | Container management |
| n8n | https://n8n.kuzai.org | Workflow automation |
| Uptime Kuma | https://uptime-kuma.kuzlab.org | Monitoring and alerting |
| BookStack | https://wiki.kuzlab.org | Documentation |
| AzuraCast / KUZFM | https://radio.kuzai.org/public/kuzfm | Radio streaming |
| Kanboard | https://kan.kuzai.org | Project management |
| Mobile website | https://mob.kuzai.org | Earlier mobile site |
| FIRST | https://first.kuzlab.org | Reference website |
| KUZ-METRIKS | https://metriks.kuzlab.org | Analytics collector and dashboard |

These were present in earlier documentation. **Their active deployment and current host configuration have not been independently revalidated**. They do not imply any additional VPS.

## 5. KUZAI AI - Primary local assistant

**Repository** - https://github.com/Kusanagi8200/KUZAI-CHAT

**Release documented in repository** - 1.0.0-beta.1, not a stable 1.0.0 release.

**Capabilities**

- Apache2, PHP, JavaScript and CSS browser interface.
- Local Qwen3-8B-Instruct Q5_K_M inference through llama.cpp on fhc2.
- SearXNG web search and source-context injection.
- Upload and analysis of files, code and logs.
- Piper TTS and eSpeak fallback for speech generation.
- Custom LLM profiles, prompt controls, generation interruption and service status.
- GIT-RAG browsing, indexing, contextual retrieval and controlled Git actions.
- Local storage and systemd-managed service integration.

| Integration | Documented local interface |
|---|---|
| Chat | /api/chat.php |
| Voice | /api/tts.php |
| Search | /api/web-search.php |
| Status | /api/status.php |
| GIT-RAG | /repos, /files and /query on the GIT-RAG service |
| Inference | Local llama.cpp HTTP API |
| Search engine | Local SearXNG HTTP service |

Verify actual ports, listening addresses and authorization before troubleshooting or reconfiguring a runtime. **KUZAI-CHAT remains separate from the public KUZAI.ORG frontend demonstration.**

## 6. Local LLM Duo - Two physical inference nodes

**Repository** - https://github.com/Kusanagi8200/KUZ-LLM-DUO-PROJECT

| Node | Function | Documented model |
|---|---|---|
| fhc2 | Controller and primary inference | Qwen3-8B-Instruct Q5_K_M |
| fhc | Secondary inference | Granite-3.1-3B-Instruct Q4_K_M |

A Python orchestrator exchanges prompts and answers between independent llama.cpp services across the LAN. It controls dialogue turns, model-specific prompts, session lifecycle and transcripts. This is a private research workflow, not an Internet-facing chat API.

## 7. Mini-Kuzai - Original language model research

**Repository** - https://github.com/Kusanagi8200/Mini-Kuzai

Mini-Kuzai is a decoder-only Transformer developed from scratch with Python, PyTorch and NVIDIA CUDA, without pretrained model weights. It is not the KUZAI-CHAT production model.

| Scientific property | Latest documented value |
|---|---|
| Phase | 03 |
| Parameters | 1,184,512 |
| Tokenizer | Byte-BPE, vocabulary 1,024 |
| Controlled conversations | 107 TRAIN / 36 VALIDATION / 36 BLIND |
| Training lineage | V62 resumed under V81 |
| Optimizer steps | 136 |
| Exposure tokens | 1,181,302 |
| Best validation loss | 4.030447 |
| Latest completed step | V83 CLOSED |
| Further optimizer steps | NOT AUTHORIZED |
| BLIND access | CLOSED |
| Next step | V84 NOT STARTED |

New training requires a separate explicit authorization. Scientific results and publications must be tracked against the frozen DEV-FLOW evidence.

## 8. Automation and social publication

### KUZ-DIN - Private LinkedIn bridge

**Repository** - Kusanagi8200/KUZ-DIN (private)

**Runtime** - Python, FastAPI, Apache2 and systemd on the Infomaniak VPS.

1. Mini-Kuzai verifies DEV-FLOW START / FINAL steps.
2. GitHub Discussions and receipt commits provide canonical evidence.
3. An HMAC-SHA256 signed GitHub webhook reaches KUZ-DIN.
4. A SQLite journal, activation controls and duplicate protection govern delivery.
5. Authorized material is published to the personal LinkedIn profile using OAuth and LinkedIn APIs.

For V83 and later, FINAL text-only delivery is suppressed in favor of the native-video publication path. The START text path remains separate. Company-page reposting is manual.

### Mini-Kuzai YouTube automation

**Repository** - https://github.com/Kusanagi8200/Mini-Kuzai_YOUTUBE

**Channel** - https://www.youtube.com/channel/UC9MDfq5s-6j_twe4xJH_XXA

- 60-second vertical videos at 1080 x 1920.
- FFmpeg rendering, Piper voice, background music and Anta branding.
- OAuth and YouTube Data API for controlled uploads.
- Publication journal, media checksums and duplicate protection.
- Verified SCP / SSH transfer from fhc2 to KUZ-DIN for LinkedIn native video.
- Cross-channel evidence in YouTube, GitHub Discussions and LinkedIn.
- V83 documented as closed and published through the three-channel flow.

## 9. Monitoring, security, backups and administration

| Project | Role | Qualification |
|---|---|---|
| **KUZ-METRIKS** | PHP beacon, MySQL aggregates, statistics dashboard | Installation documented, verify live status |
| **KUZ-CYBER** | Authorized external black-box security assessment | Recovery checks and testing rules remain prerequisites |
| **KUZ-TERMUX-RESULTS** | Capture, review and optional Git publication of Termux results | Private repository and script documented |
| **KuzFollow** | GitHub follower/following analysis and explicitly authorized changes | Public Bash and PHP tools |
| **KUZLAB_INFRA_BK** | Infrastructure backup materials | Restore coverage not independently verified |
| **TKN-WIKI** | Maintained ecosystem architecture and documentation | This document |

**Backup and security controls**

- A Timeshift snapshot of fhc2 on an external SSD is documented.
- An earlier local mirror held 26 repositories. The GitHub account inventory now contains 30. Mirror completeness must be checked.
- The previous VPS recovery inventory did not establish a fully verified, restorable backup. Validate restore readiness before invasive tests or changes.
- Never store credentials, private keys, OAuth tokens or sensitive terminal output in a public repository.

## 10. KUZCOIN - Blockchain test project

**Repository** - https://github.com/Kusanagi8200/KUZCOIN

| Property | Documented specification |
|---|---|
| Token | KUZAI Coin (KUZ) |
| Standard | ERC-20 |
| Initial supply | 10,000,000 KUZ |
| Decimals | 18 |
| Network | Base Sepolia testnet |
| Chain ID | 84532 |
| Purpose | Experimental wallets, transfers, distribution and integration |
| State | Initial source published. Contract NOT deployed. No distribution. |

Test ETH funds testnet transaction fees. The experiment does not require the project VPS to host an independent blockchain node.

## 11. Connector inventory

| Source | Destination | Protocol / connector | Role |
|---|---|---|---|
| Local browser | KUZAI-CHAT | HTTP | Chat user interface |
| KUZAI-CHAT | llama.cpp | Local HTTP API | Inference |
| KUZAI-CHAT | SearXNG | Local HTTP | Web context |
| KUZAI-CHAT | GIT-RAG | Local HTTP | Source retrieval |
| KUZAI-CHAT | Piper | Local service / process | Text to speech |
| GIT-RAG | Local repositories and GitHub | Filesystem, Git and authorized remote access | Repository indexing and change control |
| Local LLM Duo | fhc2 and fhc | LAN HTTP | Model-to-model communication |
| Mini-Kuzai | GitHub | Git, API and Discussions | Scientific evidence |
| GitHub | KUZ-DIN | HTTPS webhook + HMAC-SHA256 | Publishing events |
| fhc2 | KUZ-DIN VPS | SCP / SSH | Video handoff |
| KUZ-DIN | LinkedIn | OAuth 2.0 and API | Native publication |
| Video worker | YouTube | OAuth 2.0 and Data API | Shorts publication |
| Termux | Infomaniak VPS | SSH | Mobile administration |
| Termux | GitHub | Git / GitHub CLI | Approved reports |
| Website beacons | KUZ-METRIKS | HTTP | Documented analytics integration |
| KUZCOIN tools | Base Sepolia | EVM JSON-RPC | Planned testnet operations |

## 12. GitHub repository inventory - 2026-12-02

**Observed via connected GitHub account** - **30 accessible repositories**, comprising **12 public** and **18 private**. Repository presence is not deployment evidence.

### Public repositories

| Repository | Domain |
|---|---|
| [KUZAI-CHAT](https://github.com/Kusanagi8200/KUZAI-CHAT) | Local AI assistant |
| [KUZAI.ORG-VS2](https://github.com/Kusanagi8200/KUZAI.ORG-VS2) | Website and demo |
| [Mini-Kuzai](https://github.com/Kusanagi8200/Mini-Kuzai) | Original model research |
| [Mini-Kuzai_YOUTUBE](https://github.com/Kusanagi8200/Mini-Kuzai_YOUTUBE) | Video automation |
| [KUZ-LLM-DUO-PROJECT](https://github.com/Kusanagi8200/KUZ-LLM-DUO-PROJECT) | Distributed inference research |
| [KUZCOIN](https://github.com/Kusanagi8200/KUZCOIN) | Blockchain experiment |
| [KuzFollow](https://github.com/Kusanagi8200/KuzFollow) | GitHub network tooling |
| [KuzApp](https://github.com/Kusanagi8200/KuzApp) | Linux administration application |
| [KuzAI](https://github.com/Kusanagi8200/KuzAI) | Earlier AI tooling, not part of active lab |
| [KuzRAG](https://github.com/Kusanagi8200/KuzRAG) | Earlier retrieval research, not part of active lab |
| [TKN-WIKI](https://github.com/Kusanagi8200/TKN-WIKI) | Documentation |
| [Kusanagi8200](https://github.com/Kusanagi8200/Kusanagi8200) | Profile and project presentation |

### Private repositories - Inventory names only

| Domain | Repositories |
|---|---|
| Publishing and integration | KUZ-DIN, KUZ-AUTOMATION, KUZ-TERMUX-RESULTS |
| Security and operations | KUZ-CYBER, KUZ-METRIKS, KUZLAB_INFRA_BK |
| Linux administration | Ansible-Code, Linux-Com, Clean-Update-Linux, App-Update-Infos-Linux, App-Multi-Con-SSH, App-Multi-GitPull |
| Sites and applications | kuzai.org, mob.kuzai.org, FIRST.KUZLAB.ORG, KuzBlog, cv.freelab.fun, kuzai.apk |

No private source code or credentials are included here.

## 13. Pending operational validations

1. **Infomaniak VPS** - Confirm Apache virtual hosts, DNS, exposed ports, running services, Docker workloads and current storage/backups.
2. **fhc2 / fhc** - Verify model artifacts, GIT-RAG, SearXNG, Piper and Local LLM Duo process status.
3. **Publishing** - Verify webhook delivery, KUZ-DIN journal state, YouTube receipts and systemd timers without replaying historical events.
4. **Backups** - Validate recovery with an appropriate safe restore test. Compare the local mirror with the 30-repository inventory.
5. **Historical services** - Reconcile each endpoint as active, retired or unknown from real evidence.
6. **Security** - Keep authorized targets and third-party platform exclusions explicit.

**Documentation policy** - Up-to-date project README files and verified deployment receipts take priority over historical static exports. Existing PDF attachments are historical snapshots, not the current network topology.

---

**THE KUZ NETWORK - KUSANAGI8200 - @2026**
