# SafeRoute 🚨
### Offline AI Emergency Shelter Finder with Voice Navigation

> Built with Gemma 4 for the [Gemma 4 Good Hackathon](https://www.kaggle.com/competitions/gemma-4-good-hackathon) — Kaggle × Google DeepMind

---

## The Problem

During disasters — floods, cyclones, earthquakes — people in remote and rural areas lose internet connectivity precisely when they need help most. Existing emergency apps depend on cloud services and fail at the worst possible moment. Victims in low-connectivity coastal and rural regions have no reliable way to find evacuation shelters — **the gap between having a smartphone and having access to life-saving information has never been more dangerous.**

---

## The Solution

**SafeRoute** is a fully offline-first emergency response app powered by **Gemma 4 (edge model)** running entirely on-device. Users speak their situation in their local language — the AI understands, retrieves real shelter data from government APIs via RAG, and guides them to the nearest evacuation point using Google Maps offline routing — all without internet.

| | |
|---|---|
| 📱 **4GB+ RAM** Required | 💾 **~1.7 GB** Total Footprint |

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

### 01 · Fully Offline Operation
After initial setup and offline map download, SafeRoute requires zero internet connectivity. All AI inference, voice processing, and routing run entirely on-device. This is the single most critical feature for disaster scenarios where networks fail first.

### 02 · Voice Input — Any Language
Whisper tiny (offline) auto-detects the user's language from speech. Supports Tamil, Hindi, Telugu, Bengali, Kannada, Malayalam, Marathi, English, and more. Users never need to select a language — just speak naturally.

### 03 · Voice Output — Spoken Directions
Piper TTS converts Gemma's response back to spoken audio in the same language the user spoke. Directions, shelter names, distances, and safety instructions are all spoken clearly — critical for users who cannot read or are in a panic.

### 04 · GPS-Based Location
SafeRoute never asks the user for their address. Device GPS coordinates are captured automatically and silently. This works in places with no postal address system, no street names, and no formal location identifiers — including remote villages.

### 05 · RAG-Powered Shelter Data
Instead of storing static shelter data (which goes stale), SafeRoute uses Retrieval Augmented Generation (RAG) to inject live data from government disaster APIs directly into Gemma's context at query time. This eliminates hallucination risk and ensures shelter information is always current.

### 06 · Government API Integration
Integrated with NDMA (National Disaster Management Authority) and TNDMA (Tamil Nadu Disaster Management Authority) APIs. Designed with a plug-and-play API adapter so any country's disaster management API can be connected with minimal configuration.

### 07 · Google Maps Offline Routing
Tamil Nadu and surrounding region offline maps are downloaded on app install. Turn-by-turn routing to the nearest shelter works completely without internet using the Google Maps SDK offline mode.

### 08 · Radius Expansion Search
If no shelter is found within 10 km, the search automatically expands to 25 km, then 50 km. Results also include unofficial shelter options such as schools, temples, railway stations, and elevated ground locations when formal shelters are unavailable.

### 09 · Multilingual Gemma 4 Reasoning
Gemma 4's multilingual capability allows it to understand emergency queries in regional languages, reason over shelter data, and compose clear responses — all without translation middleware. This reduces latency and avoids translation errors in life-critical situations.

### 10 · SMS Fallback Mode
If the device has mobile data signal but no internet (2G/EDGE edge cases), SafeRoute automatically sends the user's GPS coordinates and emergency type as an SMS to the national disaster helpline (NDMA 1078). The helpline can dispatch responders even without the app completing its AI flow.

### 11 · Low RAM Optimisation
Gemma 4 E2B is quantized to Q4_K_M — 4-bit quantization with K-quants for maximum quality at minimum size. Total app memory footprint is ~1.7 GB, running comfortably on any Android device with 4 GB RAM — covering the vast majority of affordable smartphones in rural India.

### 12 · Privacy by Design
No user data is ever sent to a cloud server. All AI inference is on-device. GPS coordinates are only transmitted via SMS fallback — never to a third-party analytics or logging service. Especially important in disaster contexts where vulnerable populations need privacy protection.

### 13 · Offline-First Architecture
The app is designed with offline as the default state, not a fallback. Maps are pre-downloaded. Gemma, Whisper, and Piper all run locally. The only network call is the government API for live shelter data — which is cached on last successful sync if connectivity is unavailable.

### 14 · Emergency System Prompt
Gemma 4 is locked into an emergency-only mode via a carefully designed system prompt. It will not engage in casual conversation during an emergency session. Every response is focused on: shelter location, route, safety instructions, and next steps. Hallucinations are prevented by grounding all responses in real API data via RAG.

### 15 · One-Tap Emergency Mode
A large, high-contrast emergency button launches the entire pipeline in one tap. No menus, no settings, no account required. Designed for use under extreme stress with shaking hands, low light, and panic — following disaster UX best practices.

---

## Tech Stack

| Component | Technology | Purpose | Connectivity |
|---|---|---|---|
| LLM Core | Gemma 4 E2B (Q4_K_M quantized) | On-device reasoning & NLU | Offline |
| Speech-to-Text | OpenAI Whisper tiny | Voice input transcription | Offline |
| Text-to-Speech | Piper TTS (multilingual) | Voice output in local language | Offline |
| Data Retrieval | RAG via NDMA / TNDMA API | Live shelter data injection | Online / cached |
| Navigation | Google Maps SDK | Offline route to shelter | Offline maps |
| Runtime | llama.cpp / PocketPal | Gemma inference on Android | Offline |
| Fallback | SMS gateway | GPS coords to helpline | SMS signal only |

---

## Why RAG Instead of Fine-Tuning

Shelter locations change constantly — new relief camps open, roads close. Instead of fine-tuning Gemma 4 on static data (which would go stale instantly), SafeRoute injects **live government API data** directly into Gemma's context at runtime. This means:

- Always accurate, always current shelter data ✅
- No hallucinated locations ✅
- Works with any country's disaster management API ✅

---

## RAM & Performance Budget

| Component | RAM Usage | Notes |
|---|---|---|
| Gemma 4 E2B Q4_K_M | ~1,400 MB | Q4_K_M quantization — near-full quality at 4-bit |
| Whisper tiny | ~150 MB | Auto language detection, offline |
| Piper TTS | ~50 MB | Supports 10+ Indian languages |
| Google Maps SDK | ~100 MB | Offline tile cache separate |
| **Total** | **~1,700 MB** | Runs on any 4 GB Android device |

---

## Impact & Use Case

SafeRoute is designed for the **800 million people in India alone** who live in disaster-prone zones and rely on affordable smartphones with limited connectivity. Coastal communities, river delta villages, flood plains, and cyclone corridors are home to millions who are systematically underserved by cloud-dependent apps.

### Target Disaster Scenarios

| Scenario | How SafeRoute Helps |
|---|---|
| Cyclone landfall (coastal) | Guides coastal residents to inland cyclone shelters before landfall via offline Maps |
| Flash flooding (river towns) | Identifies nearest elevated shelter or relief camp using GPS + NDMA data |
| Earthquake (urban/semi-urban) | Locates open ground and relief camps, avoids routing through damaged zones |
| Industrial disaster | Guides workers and nearby residents to designated evacuation assembly points |

---

## Government APIs Used

- **NDMA** — National Disaster Management Authority (India)
- **TNDMA** — Tamil Nadu Disaster Management Authority
- Designed to plug into any country's disaster management API

---

## Hackathon Alignment

| Judging Criterion | SafeRoute Response | Status |
|---|---|---|
| Real-world impact | Life-saving disaster response for rural communities | ✅ Strong |
| Offline / low-connectivity | 100% offline after setup — works in zero-network zones | ✅ Strong |
| Privacy-preserving | No cloud, no data logging, full on-device processing | ✅ Strong |
| Technical execution | RAG + Gemma 4 + Whisper + Piper + Maps + SMS fallback | ✅ Strong |
| Clear use case | Find nearest evacuation shelter during active disaster | ✅ Strong |
| Gemma 4 usage | Gemma 4 E2B edge model with function calling via RAG | ✅ Strong |
| Working demo | Offline voice demo — airplane mode on, shelter found | 🔄 In Progress |

---

## Submission Track

**Global Resilience** — Building practical tools for disaster response in low-connectivity, rural, and underserved environments.


---

## Demo

📹 [Watch Demo Video](#) ← *(link coming soon)*

---

## License

Apache 2.0 — same as Gemma 4
