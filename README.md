# Sentinel

**[Download Deck (PDF)](Dushyanth_Sentinel_AI_Car_Assistant_Deck.pdf)**

**A privacy-first in-car AI assistant.**

In-car AI assistants have a fundamental tension: to be useful, they need access to your location, contacts, calendar, and driving patterns. To be trustworthy, none of that should leave your vehicle. Most products resolve this tension by choosing usefulness and hoping users don't read the privacy policy. Sentinel resolves it by designing privacy as the primary constraint — not a feature added at the end.

---

## System Goals

Goals are explicit and ranked. Design decisions trace back to this hierarchy.

**Primary goal:** Maximize driver privacy as the key market differentiator by processing sensitive data on-device and enforcing transparent user controls.

**Secondary goals:**
1. **High-quality, grounded responses** — prevent hallucinations via RAG-based retrieval from real-time data sources. Target: 95%+ factual accuracy.
2. **Safe, low-distraction interactions** — limit responses to 30 seconds, voice-only, offline fallback. Target: 10% or less cognitive load increase vs. a baseline phone call.

These goals directly drive architecture:
- Privacy → on-device processing + encryption at rest and in transit
- Quality → RAG + Claude LLM + output filtering
- Safety → 150-token response limit + voice-only + attention monitoring

---

## Architecture Decision: Anthropic Cloud API vs. Self-Hosted LLM

The most significant architectural decision in this product is using Anthropic's Claude API rather than a self-hosted LLM — despite the fact that the primary goal is privacy. This is a deliberate trade-off, not an oversight.

**Why Claude API over self-hosted:**
- Faster go-to-market — no private LLM infrastructure to build and maintain
- Cost-efficient — pay-per-call vs. fixed compute
- Value alignment — Anthropic does not store conversations
- Higher reasoning quality — reduces the filtering load required downstream

**The privacy trade-off and how it's mitigated:**

Using a cloud API means requests leave the vehicle. The mitigation is that the data transmitted is not the data the user cares about:

- All PII is removed before transmission
- Location is never sent raw — only anonymized intent
- Contacts are hashed (not reversible) before any cloud call
- Calendar events are reduced to time + type ("appointment") only
- API requests are ephemeral — processed once, then discarded

The result: the cloud LLM never sees identifying information. It receives a PII-stripped query grounded in real-time data. The answer comes back and is rendered locally.

---

## Architecture: 4 Layers

```
LAYER 1 — In-Vehicle (On-Device, Private)
  Voice Input (local STT)
  Privacy Manager (hash PII, AES-256 encrypt)
  Context Aggregator
  Route Decision (local vs. cloud?)

LAYER 2 — Processing & Privacy (On-Device, Encrypted)
  Encryption at rest: AES-256
  Encryption in transit: TLS 1.3 + AES-256
  PII removal before any cloud transmission

LAYER 3 — Cloud (Anthropic API, Privacy-Protected)
  RAG Retriever (Google Maps, OpenWeather, Google Places)
  Claude LLM (max 150 tokens per response)
  Output Filtering (block harmful/hallucinated content)
  No conversation storage

LAYER 4 — User Controls
  Privacy Dashboard
  Transparent data handling disclosure
```

**What stays on-device vs. what leaves the vehicle:**

| Data | Storage | What Cloud Sees | Sent to Cloud |
|---|---|---|---|
| Location (GPS) | AES-256 on-device | Anonymized intent only | No |
| Routes / Trip History | AES-256, anonymized after 7 days | Aggregated pattern ("8-9am commute") | No |
| Contacts | AES-256 on-device | Hashed, not reversible | No |
| Calendar Events | AES-256 on-device | Time + type ("appointment") only | No |
| API Requests | Ephemeral | TLS 1.3 + AES-256 | Processed once, discarded |

---

## How Each Goal Shapes the Design

**Privacy:**
On-device processing keeps sensitive data local. PII removal prevents the cloud LLM from seeing identifiable information. AES-256 encryption at rest, TLS 1.3 in transit. User controls via Privacy Dashboard.

**Response Quality:**
RAG retriever grounds every response in real-time, verified data from Google Maps, OpenWeather, and Google Places before the LLM generates an answer. Output filtering catches hallucinations post-generation. The 150-token limit forces concise, specific responses rather than verbose answers that drift from the source data.

**Safety:**
150-token maximum keeps audio responses under 30 seconds. Voice-only interaction removes the screen as a distraction vector entirely. Offline fallback ensures the system degrades gracefully rather than failing silently. Attention monitoring reduces response verbosity during high-cognitive-load driving conditions.

---

## Success Metrics

| Goal | Metric | Target |
|---|---|---|
| Privacy | Privacy concerns in user communications | 2% or less |
| Quality | Factual accuracy (verified vs. real-time data) | 95% or higher |
| Safety | Safety incidents per 100,000 miles | 0.5 or fewer |
| Safety | User satisfaction | 4.2/5 or higher |

---

## Key Trade-offs

**Cloud API vs. full on-device processing.** Full on-device LLM processing would eliminate the privacy trade-off entirely — no data ever leaves the vehicle. The cost is a significantly larger on-device model, higher compute requirements (affecting battery and cost), longer development timeline, and lower initial response quality. The cloud API approach is the right call for MVP: it gets a high-quality product to market faster while mitigating the privacy risk through architecture, not just policy.

**150-token response cap.** This limit optimizes for safety (shorter = less distraction) and forces precision. It means the system cannot answer open-ended questions well and will truncate complex responses. The explicit design choice is that a driver is not the right user for a conversational, multi-turn AI session. Short, accurate, actionable is the product.

**7-day route anonymization.** Deleting granular trip history after 7 days limits what the system can learn about a user's long-term patterns. A system that retained full route history could provide significantly better personalized recommendations. The trade-off: personalization headroom is sacrificed for privacy credibility with the target market.

**RAG over fine-tuning.** Grounding responses in real-time retrieval means the system is only as good as the data sources it queries. Fine-tuning on automotive and navigation data would produce better domain responses. RAG is the right MVP choice because it allows real-time data (current traffic, live weather) that fine-tuning cannot provide.

---

## Open Questions

- **Attention monitoring implementation:** What sensor or signal detects high-cognitive-load driving — speed, steering input, eye tracking? The design specifies the behavior but not the detection mechanism, which has significant hardware implications.
- **Offline LLM fallback quality:** When network is unavailable, what can the on-device model actually answer? If the offline fallback is too limited, users in poor coverage areas get a materially worse product.
- **Privacy Dashboard design:** Transparency is a stated goal, but the specific controls users have (what they can view, delete, or restrict) are not defined. This is a critical trust surface and needs its own user story.
- **Regulatory variation:** AES-256 and TLS 1.3 meet current standards in most markets, but automotive data privacy regulation varies significantly by region (GDPR, CCPA, upcoming state-level laws). Legal review needed before international launch.

---

## About This Project

System design document for an in-car AI assistant built on a privacy-first architecture. The core design challenge: using a cloud LLM (Anthropic Claude API) without exposing the sensitive contextual data that makes in-car AI useful. Resolved through a 4-layer hybrid architecture with PII removal, on-device encryption, and explicit data classification for every data type the system touches.
