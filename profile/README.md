<div align="center">

<img width="2336" height="800" alt="logo_horizontal_cn_en_brand" src="https://github.com/user-attachments/assets/ef4d9f72-2186-4bd5-a68b-b22e19066201" />


<br/>

**Production-Ready Control Plane for AI Agent Orchestration**

*云端控制 · 本地执行 · 数据不出境*

<br/>

[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![React](https://img.shields.io/badge/React_19-61DAFB?style=flat&logo=react&logoColor=black)](https://react.dev)
[![Python](https://img.shields.io/badge/Python_3.11+-3776AB?style=flat&logo=python&logoColor=white)](https://python.org)
[![OpenClaw](https://img.shields.io/badge/Built_on-OpenClaw-2563EB?style=flat)](https://github.com/metahub-tech/agentHub)

</div>

---

## What We Build

**AgentHub** is a management layer that sits above your AI agent runtime.

- **Cloud Control Plane** — Multi-tenant admin, model pool, skill pool, org designer
- **Local Data Plane** — Agents execute 100% on your machine, data never leaves
- **WebSocket Bridge** — Real-time command & status channel between cloud and desktop
- **OAuth2 + PKCE** — Secure auth for desktop clients, client credentials for cloud

---

## Architecture

```
┌─────────────────────────────────────────────────────┐
│                  AgentHub Cloud                     │
│  ┌──────────┐  ┌─────────────┐  ┌───────────────┐  │
│  │  Admin   │  │  Model Pool │  │  Org Designer │  │
│  │ Portal   │  │  Skill Pool │  │  7-Step Agent │  │
│  └──────────┘  └─────────────┘  └───────────────┘  │
└─────────────────────┬───────────────────────────────┘
                      │ WebSocket (command/status)
┌─────────────────────▼───────────────────────────────┐
│              Local Desktop Client                   │
│  ┌─────────────────────────────────────────────┐    │
│  │          OpenClaw Agent Runtime             │    │
│  │   Multi-agent · Skills · Gateway · Local    │    │
│  └─────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────┘
```

---

## Repositories

| Repo | Stack | Status |
|------|-------|--------|
| [agentHub](https://github.com/metahub-tech/agentHub) | FastAPI · React · PostgreSQL · Redis | 🔨 Building MVP |

---

<div align="center">

📍 Chengdu, China &nbsp;·&nbsp; Founded 2026 &nbsp;·&nbsp; [Contact](mailto:hi@metahub.ai)

</div>
