# ADR-001: Edge-First Architecture

**Status**: Accepted  
**Date**: 2026-05-16  
**Authors**: Srujan

## Context

When designing a smart home AI system, there's a fundamental architectural choice: how much should run in the cloud vs. on edge devices in the home?

Mainstream solutions (Google Nest, Amazon Alexa, Apple HomeKit) lean heavily on cloud — your data is sent to their servers, processed, and responses come back. Open-source alternatives like Home Assistant lean local, but typically don't include heavy ML inference.

For my family home, I need to choose between:

**Option A: Cloud-First**
- All inference (vision, LLM) in cloud
- Edge devices are just sensors and actuators
- Lower edge hardware cost
- Higher monthly cloud cost

**Option B: Hybrid (typical)**
- Light tasks local, heavy tasks cloud
- LLM calls and vision in cloud
- Privacy concerns for video data

**Option C: Edge-First**
- 90%+ inference on local hardware (Pi 5 + Jetson)
- Cloud only for opt-in features that need it
- Higher upfront hardware investment
- Stronger privacy guarantees

## Decision

**I'm going with Option C: Edge-First Architecture.**

All inference that touches family data (CCTV video, sensor patterns, family routines, voice) runs on local hardware:
- Vision processing: Jetson Orin Nano
- LLM orchestration: Llama 3.2 3B on Pi 5
- Sensor data: Pi 5 with Home Assistant
- Storage: Local SSD

Cloud is opt-in for specific, non-sensitive tasks:
- Complex reasoning that benefits from larger models (using Claude API)
- Weather and traffic data (external APIs)
- Calendar integration (Google Calendar via MCP)

## Reasoning

### Why edge-first wins for THIS project:

**1. Privacy is non-negotiable for family use**  
My infant daughter, breastfeeding wife, and elderly parents will be in front of cameras 24/7. Sending that video to any cloud is a non-starter, no matter how good their privacy policies claim to be.

**2. Latency matters for real-time use**  
"Hey, the baby is crawling toward the stairs" — this can't wait for a round trip to AWS. Sub-second response needs edge.

**3. Reliability — works when internet doesn't**  
Power cuts and internet outages are common in Telangana. The home should still function. Cloud-first systems become useless during outages.

**4. Long-term cost**  
Cloud costs scale forever. Edge hardware is a one-time investment that depreciates over years.

**5. Resume-worthy**  
"Built edge-first multi-agent system" is far more interesting than "wired together cloud APIs" for ML engineering roles. The hard part is making it work on constrained hardware.

### Trade-offs accepted:

- More complex setup and debugging
- Hardware capability limits (smaller LLMs)
- Initial cost ~₹50K-80K for proper hardware
- Need to handle local model serving, optimization
- TensorRT, Ollama, quantization become required skills

## Consequences

This decision shapes everything downstream:

- **LLM choice**: Llama 3.2 3B (small enough for Pi 5), not GPT-4
- **VLM choice**: Moondream 2B (small enough for Jetson), not GPT-4V
- **CCTV processing**: Frigate on local hardware, not cloud NVR
- **Storage**: Local SSD, not S3
- **Network design**: Cat6 wired backbone, not WiFi-dependent
- **Hardware investment**: Jetson Orin Nano + Pi 5 + good SSD

This is the foundational architectural decision. Everything else builds on it.

## References

- [Home Assistant philosophy](https://home-assistant.io/blog/2016/01/19/perfect-home-automation/) on local-first
- [NVIDIA Edge AI documentation](https://developer.nvidia.com/edge-computing)
- [Moondream paper](https://moondream.ai/blog/moondream2-launch) on small VLMs
