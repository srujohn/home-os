<div align="center">

# 🏠 Home-OS

### Privacy-First Multi-Agent AI System for Home Automation

*Distributed VLM inference on edge devices. Multi-agent orchestration over A2A protocol. 90% local processing.*

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)](https://www.python.org/)
[![Status](https://img.shields.io/badge/Status-Active%20Development-green.svg)]()
[![Edge](https://img.shields.io/badge/Edge-Jetson%20Orin%20Nano-76b900.svg)]()
[![Hub](https://img.shields.io/badge/Hub-Raspberry%20Pi%205-c51a4a.svg)]()

[**Architecture**](#-architecture) •
[**Roadmap**](#-roadmap) •
[**Blog**](#-blog-posts) •
[**Demos**](#-demos)

</div>

---

## 🎯 What is Home-OS?

Home-OS is a privacy-first, multi-agent AI system that turns my home into an intelligent environment for my family. Unlike commercial smart homes that send data to the cloud, **Home-OS runs 90% on edge devices in my house** — keeping my family's data where it belongs.

It's built around five specialized AI agents that collaborate to handle vision, climate, safety, scheduling, and orchestration. The agents communicate using the **A2A (Agent-to-Agent) protocol** and connect to external services via **MCP (Model Context Protocol)**.

### Why I'm building this

I'm an ML engineer building my first home for my family — wife, infant daughter, and elderly parents. Commercial smart home solutions either give up privacy (Google Home, Alexa) or are not intelligent enough (basic Home Assistant). I'm building what I'd want for my own family: **intelligent, private, transparent, and family-aware**.

This is also my serious attempt at deploying production multi-agent AI on the edge — a system that runs 24/7 serving 5 real users with real consequences when it fails.

---

## ✨ Key Features

- **🔒 Privacy-First**: 90% of inference runs locally on Jetson Orin Nano + Raspberry Pi 5
- **🤖 5 Specialized Agents**: Vision, Climate, Safety, Schedule, and Orchestrator agents collaborating
- **🎥 Edge VLM Inference**: Real-time scene understanding using Moondream/SmolVLM on Jetson
- **👁️ Family-Aware**: Custom face recognition for 5 family members
- **🏠 Native Home Automation**: Deep integration with Home Assistant
- **🌐 Modern Protocols**: A2A for inter-agent communication, MCP for tool integration
- **📊 Observable**: Full tracing of decisions with LangSmith + Grafana dashboards
- **🚀 Production-Grade**: Systemd services, health checks, auto-recovery

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                  FAMILY (5 users)                            │
│         Voice • Behavior • Presence • Schedule               │
└───────────────────────────┬─────────────────────────────────┘
                            │
              ┌─────────────▼─────────────┐
              │   🎭 ORCHESTRATOR AGENT    │
              │  (Local Llama 3.2 / Claude)│
              │  • Routes events           │
              │  • Resolves conflicts      │
              │  • Handles NL commands     │
              └──┬─────┬──────┬──────┬─────┘
                 │     │      │      │
       ┌─────────┴┐ ┌──┴───┐ ┌┴─────┐ ┌┴───────┐
       │ 👁️ VISION│ │🌡️CLIM│ │🛡️SAFE│ │📅 SCHED │
       │  AGENT  │ │ ATE  │ │ TY   │ │  AGENT  │
       │ (Jetson)│ │(Pi 5)│ │(Pi 5)│ │ (Pi 5)  │
       └────┬────┘ └──┬───┘ └──┬───┘ └────┬────┘
            │         │        │           │
            ▼         ▼        ▼           ▼
       Cameras   Sensors   Multi-modal   MCP Tools
       (YOLO +   (Zigbee)   Fusion       (Calendar,
        VLM)                              Weather,
                                          Maps)
```

### Edge-First Design

| Layer | Hardware | Purpose |
|---|---|---|
| **Vision** | Jetson Orin Nano | YOLOv8 + Moondream VLM, face recognition |
| **Coordinator** | Raspberry Pi 5 | Home Assistant, MQTT, orchestrator, agents |
| **Cloud (optional)** | Modal / Claude API | Heavy reasoning only when needed |

**90%+ of inference happens on edge.** Cloud is opt-in, not default.

---

## 🛠️ Technology Stack

### Core Infrastructure
- **Edge Compute**: Jetson Orin Nano + Raspberry Pi 5
- **Smart Home**: [Home Assistant](https://home-assistant.io) + ZHA + Aqara sensors
- **Messaging**: MQTT (Mosquitto), gRPC for A2A
- **Container**: Docker Compose

### AI/ML
- **Object Detection**: YOLOv8 (Ultralytics) + TensorRT
- **Vision-Language**: Moondream 2B (eventually SmolVLM, Florence-2)
- **Face Recognition**: InsightFace / DeepFace
- **CCTV**: Frigate NVR
- **Local LLM**: Llama 3.2 (3B) via Ollama
- **Cloud LLM**: Claude API (opt-in)

### Agent Framework
- **Orchestration**: LangGraph
- **Protocols**: MCP (Anthropic) for tools, A2A for agent comms
- **Memory**: ChromaDB for RAG over family history
- **Tracing**: LangSmith

### Production
- **Observability**: Grafana + Prometheus
- **Service Management**: systemd
- **CI/CD**: GitHub Actions

---

## 📂 Repository Structure

```
home-os/
├── README.md                    ← You are here
├── docs/
│   ├── architecture/            Architecture diagrams + ADRs
│   ├── setup/                   Setup guides (HA, Jetson, etc.)
│   ├── benchmarks/              Performance numbers
│   ├── decisions/               Architecture Decision Records
│   └── research/                Literature notes
├── pi5/                         Raspberry Pi 5 (coordinator)
│   ├── home-assistant/          HA config and automations
│   ├── orchestrator/            Multi-agent orchestrator
│   ├── agents/                  Climate, Safety, Schedule agents
│   ├── mcp-servers/             MCP server implementations
│   └── docker-compose.yml       Stack definition
├── jetson/                      Jetson Orin Nano (vision)
│   ├── vision_agent/            Main vision pipeline
│   ├── models/                  Custom-trained models
│   ├── benchmarks/              Performance scripts
│   └── inference/               FastAPI inference server
├── shared/                      Shared protocols and schemas
│   ├── a2a/                     A2A protocol definitions
│   ├── schemas/                 Event/message schemas (pydantic)
│   └── utils/                   Common utilities
├── deploy/                      Deployment scripts
│   ├── pi5-setup.sh
│   ├── jetson-setup.sh
│   └── systemd/                 Service files
├── tests/                       Integration tests
└── notebooks/                   Experiments and prototyping
```

---

## 🗺️ Roadmap

### ✅ Phase 0: Construction Phase (Current — May 2026)
- [x] Architectural planning (electrical, conduits, sensor placements)
- [x] 14 switch boards designed
- [x] 22 empty conduits installed for future sensors
- [x] Smart hub corner provisioned in Hall NE

### 🚧 Phase 1: Foundation (Months 1-2)
- [ ] Home Assistant on Raspberry Pi 5
- [ ] Aqara sensors paired via Zigbee
- [ ] First automations (motion → lights)
- [ ] Frigate NVR with 4 CCTV cameras
- [ ] MQTT broker operational
- [ ] **Blog Post #1**: Home Assistant setup walkthrough

### 🔄 Phase 2: Vision Agent (Months 3-4)
- [ ] Jetson Orin Nano + JetPack 6.0
- [ ] YOLOv8 with TensorRT optimization
- [ ] Family face recognition (5 members)
- [ ] Moondream VLM deployment
- [ ] Vision Agent v1.0 with structured event output
- [ ] **Blog Post #2**: Edge VLM deployment

### 🔮 Phase 3: Multi-Agent System (Months 5-7)
- [ ] Local LLM (Llama 3.2 3B on Pi 5)
- [ ] LangGraph orchestrator
- [ ] Climate Agent with time-series forecasting
- [ ] Safety Agent with multi-modal fusion
- [ ] Schedule Agent with MCP integrations
- [ ] A2A protocol implementation over gRPC
- [ ] **Blog Posts #3-4**: Multi-agent architecture, MCP servers

### 🚀 Phase 4: Production (Months 8-10)
- [ ] Observability stack (Grafana + LangSmith)
- [ ] Privacy hardening + encryption
- [ ] Mobile dashboard for family
- [ ] Performance optimization
- [ ] Cost analysis (edge vs cloud)
- [ ] **Blog Post #5**: Production lessons learned

### 📊 Phase 5: Research (Months 11-12)
- [ ] Workshop paper: "Edge VLM Inference for Multi-Agent Home AI"
- [ ] arXiv submission
- [ ] Conference talks (PyData, ML meetups)
- [ ] Open-source community building

---

## 📈 Progress Tracker

**Current week**: Week 1 of 52
**Phase**: Phase 1 — Foundation
**Last update**: May 16, 2026

```
[█░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░] 2%
```

### Live Metrics (will update as I build)
- Agents deployed: 0 / 5
- Cameras integrated: 0 / 4
- Sensors paired: 0 / 13
- MCP servers running: 0 / 4
- Blog posts published: 0 / 5
- Open-source stars: 0
- arXiv papers: 0 / 1

---

## 📝 Blog Posts

I'm documenting the journey publicly. Posts go on [dev.to/srujan](#) and cross-posted here.

1. *(Coming soon)* Home Assistant Setup on Raspberry Pi 5 — Privacy-First Smart Home
2. *(Coming soon)* Deploying YOLOv8 and VLMs on Jetson Orin Nano
3. *(Coming soon)* Multi-Agent Architecture for Home Automation
4. *(Coming soon)* Building MCP Servers for Real-World Tool Integration
5. *(Coming soon)* Lessons Learned: A Year of Production Smart Home AI

---

## 🎥 Demos

*(Will be added as features ship)*

- 🎬 Vision Agent in action — Coming Week 4
- 🎬 Multi-agent coordination demo — Coming Month 6
- 🎬 Full system walkthrough — Coming Month 10

---

## 🏠 The House

This system is being built for a specific home: a 2BHK ground-floor home in Machapur, Telangana.

| Spec | Detail |
|---|---|
| Plot | 38.8 × 31.8 ft (East-facing) |
| Built area | 25.6 × 20.8 ft (~532 sq ft) |
| Rooms | Hall, Big Bedroom (with bath), Small Bedroom, Kitchen |
| Family | 5 members (parents, wife, infant) |
| Electrical points | ~150 (43 lighting, 44 sockets, 47 smart provisions) |
| Empty conduits for future | 22 |

The construction phase planning (electrical, conduits, sensor placements) is itself documented in [`docs/construction/`](docs/construction/).

---

## 🤝 Why Open Source?

I'm building this in the open for three reasons:

1. **Accountability**: Public commitments stick. Public progress motivates.
2. **Contribution**: Others building similar systems shouldn't have to start from scratch.
3. **Honesty**: A README is a vision. Real code is real progress. Hard to fake either.

If you're building something similar, I'd love to compare notes. Open an issue, drop a discussion thread, or message me.

---

## 🔬 Research Interests

This project explores several questions I find interesting:

- **Can VLMs be small enough to run on edge devices for real-time home use?**
- **How should multiple specialized agents coordinate without a single point of failure?**
- **What's the optimal split between edge and cloud for privacy-sensitive AI?**
- **Can fine-tuned VLMs achieve domain expertise comparable to general-purpose ones at 1/10th the size?**

If you're working on similar problems, I'd love to hear from you.

---

## 👤 About Me

I'm Srujan, a senior ML/Data engineer with 5+ years of production ML experience. I work on:

- **Day job**: ML systems at S&P Global (currently on parental leave)
- **Startup**: Co-founder of LiveStockify — AI for poultry behavioral monitoring (computer vision on edge devices)
- **This project**: Personal exploration of multi-agent edge AI for home

**Find me**:
- 💼 LinkedIn: [Srujan](https://www.linkedin.com/in/srujan-sonu/)

---

## 📜 License

MIT License — see [LICENSE](LICENSE) for details.

You're free to use any part of this for your own home, study, or commercial work. If you build something cool, I'd love to hear about it.

---

## 🙏 Acknowledgments

Standing on the shoulders of giants:

- [Home Assistant](https://home-assistant.io) — the OS that made this possible
- [Frigate](https://frigate.video) — open-source NVR with ML
- [Ultralytics](https://ultralytics.com) — YOLOv8 and the ecosystem
- [Anthropic](https://anthropic.com) — Claude and MCP
- [Aqara](https://aqara.com) — reliable Zigbee sensors
- The Home Assistant community on Reddit and Discord

---

<div align="center">

**Built with care for my family. Shared in the spirit of open source.**

⭐ Star this repo if you find it interesting — it helps others discover the project.

</div>
