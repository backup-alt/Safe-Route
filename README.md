# SafeRoute 🚨
### Offline AI Emergency Shelter Finder with Voice Navigation

> Built with Gemma 4 for the [Gemma 4 Good Hackathon](https://www.kaggle.com/competitions/gemma-4-good-hackathon) — Kaggle × Google DeepMind

---

## The Problem

During disasters — floods, cyclones, earthquakes — people in remote and rural areas lose internet connectivity precisely when they need help most. Existing emergency apps depend on cloud services and fail at the worst possible moment. Victims in low-connectivity coastal and rural regions have no reliable way to find evacuation shelters.

---

## The Solution

**SafeRoute** is a fully offline-first emergency response app powered by **Gemma 4 (edge model)** running entirely on-device. Users speak their situation in their local language — the AI understands, retrieves real shelter data from government APIs via RAG, and guides them to the nearest evacuation point using Google Maps offline routing — all without internet.

---

## How It Works

```
User speaks in local language
        ↓
Whisper (offline Speech-to-Text)
        ↓
Gemma 4 Edge Model (on-device)
        ↓
GPS coordinates grabbed automatically
        ↓
Government Disaster API (NDMA / TNDMA)
→ Real-time shelter data injected via RAG
        ↓
Google Maps SDK (offline routing)
→ Nearest shelter route displayed
        ↓
Piper TTS speaks directions in local language
```

---

## Key Features

- **Fully offline** — works with zero internet after initial setup
- **Voice in, voice out** — speak your emergency, hear the route back
- **Multilingual** — supports Tamil, Hindi, Telugu, and more via Whisper auto-detection
- **GPS-based** — no need to know your address or town name
- **RAG-powered accuracy** — live shelter data injected at runtime, no hallucinations
- **SMS fallback** — sends GPS coordinates to disaster helpline if data signal exists but no internet
- **Radius expansion** — searches 10km → 25km → 50km if no nearby shelter found

---

## Tech Stack

| Component | Technology |
|---|---|
| LLM Core | Gemma 4 E2B (edge, Q4_K_M quantized) |
| Speech-to-Text | OpenAI Whisper tiny (offline) |
| Text-to-Speech | Piper TTS (offline, multilingual) |
| Data Retrieval | RAG via NDMA / TNDMA Government API |
| Navigation | Google Maps SDK (offline maps) |
| Runtime | llama.cpp / PocketPal on Android |

---

## Why RAG Instead of Fine-Tuning

Shelter locations change constantly — new relief camps open, roads close. Instead of fine-tuning Gemma 4 on static data (which would go stale instantly), SafeRoute injects **live government API data** directly into Gemma's context at runtime. This means:

- Always accurate, always current shelter data ✅
- No hallucinated locations ✅
- Works with any country's disaster management API ✅

---

## RAM Budget

| Component | RAM Usage |
|---|---|
| Gemma 4 E2B Q4_K_M | ~1.4 GB |
| Whisper tiny | ~150 MB |
| Piper TTS | ~50 MB |
| Google Maps SDK | ~100 MB |
| **Total** | **~1.7 GB** |

Runs on any Android phone with 4GB+ RAM.

---

## Government APIs Used

- **NDMA** — National Disaster Management Authority (India)
- **TNDMA** — Tamil Nadu Disaster Management Authority
- Designed to plug into any country's disaster management API

---

## Submission Track

**Global Resilience** — Building practical tools for disaster response in low-connectivity, rural, and underserved environments.

---

---

## Demo

📹 [Watch Demo Video](#) ← *(link coming soon)*

---

## License

Apache 2.0 — same as Gemma 4
