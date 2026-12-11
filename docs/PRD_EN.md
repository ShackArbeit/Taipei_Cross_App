# Taipei Crossroads — Product Requirements Document (PRD)

- Version: v0.2 (draft)　Date: 2026-12-11
- Repo: `Taipei_Cross_App`; Product: Taipei Crossroads
- This version incorporates the technical decisions confirmed on 2026-12-11. Section 10 lists open items.

## 1. Confirmed decisions

| Item | Decision |
| --- | --- |
| Nationalities & UI languages | English, French, German, Japanese, Dutch |
| Realtime voice | Gemini Live API |
| Voice & tool architecture | Backend WebSocket relay: client ↔ backend ↔ Gemini Live; tool calls run on the backend |
| Map | Google Maps SDK (separate implementations for Web and native) |
| Image source priority | Self-curated library (Cloudflare R2 + CDN) → Wikimedia Commons → Unsplash/Pexels → Google Places Photos, Brave (last-resort fallback only, never written to R2) |
| Historical sources | Maintain Chinese and English sources only; record the license of each source individually |
| Deployment | GCP (Cloud Run, scale-to-zero) |
| Monthly budget | NT$300 (AI, map, and image search combined) |

## 2. Overview

Taipei Crossroads is a city-exploration app that uses AI to link the history and culture of
different countries. Standing in front of a site in Greater Taipei, a foreign visitor asks the AI
by voice; the AI connects that site to the visitor's home-country history, while showing subtitles
and related images. Example: a Dutch visitor at Fort San Domingo in Tamsui — the AI links it to
17th-century Dutch VOC trade history.

- Differentiator: nationality is the input that drives cross-cultural narration.
- Nature: a personal side project, a portfolio piece for applying to Backend or AI Application
  Engineer roles in Germany/Austria.
- Design principle: small but complete. The frontend is a thin client; effort goes into the backend
  and AI architecture.

## 3. Problem & opportunity

Existing Taiwan culture-walk apps are mostly map overlays, GPS check-ins, and card collecting —
client-only, with no backend and no AI. Foreign visitors lack a connection point to their own
culture and have no one to ask "why" in the moment. "AI cross-cultural linking" is an open niche
that inherently requires a backend.

## 4. Goals & success metrics (initial; numbers to be calibrated in the NFR doc)

| Category | Metric | Target |
| --- | --- | --- |
| Portfolio | Publicly deployed, usable demo | 1, with architecture docs and README |
| Portfolio | Backend automated test coverage | ≥ 70%, CI must pass |
| AI quality | Share of site answers citing a source | ≥ 90% |
| AI quality | Share of site questions that call retrieve_site_facts first | ≥ 95% |
| Performance | Voice first-response latency p50 | To be measured (relay adds a hop; target < 2 s) |
| Performance | Retrieval API latency p95 | < 300 ms |
| Cost | Monthly spend | ≤ NT$300, with hard caps |
| Cost | Cost per 5-minute guided session | Recorded from real measurements |

## 5. Target users

- Independent travelers to Taiwan: value a link to their own culture, don't want long text.
- Foreign residents in Taiwan: understand old-street context in their own language.
- Interviewers (indirect): can quickly grasp the architecture, tests, deployment, and trade-offs.

## 6. Scope

**In MVP**: Tamsui and Wanhua districts; site detail pages; nationality & language onboarding;
realtime voice dialogue with subtitles; RAG; automatic image search with a 3D carousel; in-site
prompt and press-and-hold popup; satellite map with GPS positioning; usage caps and degradation;
Docker, CI/CD, GCP deployment, observability.

**Out of MVP**:

| Item | Scheduling |
| --- | --- |
| GPS auto-unlock near a site | Phase 2 |
| Knowledge Graph demo | Phase 2 |
| Pronunciation scoring & transcript review | Phase 2 |
| Load-test & scalability report | Phase 2 |
| Avatar, gamification, social curation | Phase 3 |
| Monetization | Phase 4 |

## 7. Core scenario

1. On first launch, the user picks a nationality (English, French, German, Japanese, Dutch) and UI
   language, and grants location permission.
2. The satellite map shows sites; the user's position appears as a marker.
3. The user opens a site detail page; a prompt says "Press and hold the mic to ask the AI."
4. Pressing and holding the mic opens a popup that starts a voice session (relayed through the
   backend to Gemini Live).
5. The AI calls retrieve_site_facts and retrieve_cross_cultural on its own, answers by voice in the
   user's language, with subtitles in sync.
6. The AI calls search_site_images; a 3D carousel appears, each image carrying its source and
   license attribution.
7. When usage hits a cap, the system notifies the user and degrades to text Q&A or cached content.

## 8. Functional requirements

| ID | Feature | Acceptance (summary) | Priority |
| --- | --- | --- | --- |
| F1 | Nationality & language onboarding | Choices stored in user settings; later AI answers adapt accordingly | P0 |
| F2 | District browsing & site detail | Tamsui and Wanhua sites complete; detail page lists source summaries and citations | P0 |
| F3 | Realtime voice dialogue with subtitles | Backend relays WebSocket to Gemini Live; API key stays on the backend; subtitles sync with voice | P0 |
| F4 | RAG & agent tool calls | Tools run on the backend; site questions retrieve first; answers carry citations | P0 |
| F5 | Auto image search & 3D carousel | Fetch by priority order; each image records source, license, attribution; attribution shown on image | P0 |
| F6 | In-site prompt & press-and-hold popup | First entry shows a prompt; press-and-hold opens the voice dialogue window | P0 |
| F7 | Satellite map & GPS positioning | User position matches the map; separate Web and native implementations | P0 |
| F8 | Usage caps & degradation | Voice, image search, and map each have daily and monthly caps; degrade on overrun | P1 |
| F9 | Observability | Structured logs, tracing, usage dashboard; every tool call inspectable | P1 |

## 9. Non-functional requirements & risk summary

- **Security**: API key only on the backend; JWT and rate limiting; minimize user data.
- **Cost**: NT$300/month budget. Hard usage caps and daily quotas; Cloud Run scales to zero; no
  always-on Cloud SQL, no Memorystore for now (database provider to be compared on price).
- **Image licensing**: each image records source, license, and attribution; Unsplash and Pexels
  follow their own terms (hotlink or attribution); Google Places and Brave images are never written
  to R2.
- **Source licensing**: one license record per source; history chunks carry source and license
  fields. Wikipedia content is mostly CC BY-SA (attribution and share-alike required); government
  data follows its own terms.
- **Map**: Google Maps Web and native need separate implementations, so "one codebase" does not hold
  for the map.
- **Voice latency**: the relay adds a hop; Cloud Run must handle long-lived connections and timeouts;
  needs real measurement.
- **Language**: sources maintained in Chinese and English only; German, French, Japanese, and Dutch
  are produced by the model in the user's language; UI strings are a separate five-language i18n.

| Risk | Mitigation |
| --- | --- |
| Only 4–6 hours/week, scope overload | Fixed milestones and hour budget, ~10% buffer, cut P1 first when over |
| Voice cost runs away | Per-session time cap, daily and monthly caps, degrade to text on overrun |
| Model answers without retrieving | System instruction to retrieve first; use tool_choice if needed; build an eval set |
| Image infringement | Prefer self-curated and commercial-use sources; record license per image |
| External API change or outage | Abstract provider interfaces; default caching and degradation |

## 10. Open items

- [ ] Database provider (compare on price; avoid always-on Cloud SQL)
- [ ] Embedding model and multilingual chunking strategy
- [ ] Python toolchain (uv or poetry); async or not
- [ ] Whether the frontend uses a pnpm workspace
- [ ] Gemini Live model version, pricing, and WebSocket timeout limits (verify against official docs)
- [ ] Current status and pricing of Brave and Bing image search APIs (verify)
- [ ] License terms and attribution formats of each historical source (Wikipedia, government open data, Ministry of Culture)

## 11. Milestones (15 months, 4–6 hours/week, ~365-hour budget)

| Phase | Months | Budget (hours) | Main output |
| --- | --- | --- | --- |
| Phase 0 Design & environment | 1–2 | 35 | Technical docs, repo and CI skeleton |
| Phase 1a Backend & RAG | 3–5 | 80 | FastAPI, database, source pipeline, retrieval API |
| Phase 1b Voice & tools | 6–8 | 70 | Backend relay, agent tools, search_site_images |
| Phase 1c Expo frontend | 9–11 | 80 | Carousel, press-and-hold popup, satellite map & positioning |
| Phase 1d Integration & deploy | 12 | 35 | GCP deployment, observability, usage caps |
| Phase 2 | 13–14 | 40 | Load-test report, GPS auto-unlock, KG demo (optional) |
| Portfolio wrap-up | 15 | 25 | README, demo video, interview walk-through |

Cut order when over budget: Knowledge Graph demo first, then GPS auto-unlock, then F9. Voice, RAG,
and deployment are not cut.