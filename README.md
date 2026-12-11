# Taipei Crossroads

**[English](#english) · [繁體中文](#繁體中文) · [Deutsch](#deutsch)**

> An AI-powered city-exploration app that links a Taipei site to the visitor's **home-country**
> history — by voice, with subtitles and images.
> 一個用 AI 把台北景點連結到訪客**母國歷史**的城市探索 App，以語音回答、附字幕與圖片。
> Eine KI-gestützte Stadterkundungs-App, die einen Ort in Taipeh mit der Geschichte des
> **Heimatlandes** des Besuchers verknüpft — per Sprache, mit Untertiteln und Bildern.

> ⚠️ Status: early scaffolding. The repository is being built file by file. / 專案建置初期，逐檔建立中。 / Frühes Gerüst, wird Datei für Datei aufgebaut.

---

## English

### What it is
Standing in front of a site in Greater Taipei, a foreign visitor asks by voice; the AI connects the
site to their home country's history, shows subtitles, and surfaces related images. Example: a Dutch
visitor at Fort San Domingo (Tamsui) → 17th-century Dutch VOC trade history.

This is a personal portfolio project for Backend / AI Application Engineer roles. The design goal is
**small but complete**: a thin client, with the real work in the backend and AI architecture.

### MVP scope
- Districts: **Tamsui** and **Wanhua** (deep, not broad).
- Realtime voice dialogue with subtitles (Gemini Live, relayed through the backend).
- RAG over curated history; the agent decides when to retrieve.
- Automatic image search in a 3D carousel, with source/license attribution.
- In-site prompt + press-and-hold mic popup.
- Satellite map with GPS positioning.

See [`docs/prd.en.md`](docs/prd.en.md) for the full PRD.

### Key decisions
| Area | Choice |
| --- | --- |
| Languages | English, French, German, Japanese, Dutch |
| Realtime voice | Gemini Live API (backend WebSocket relay; API key stays server-side) |
| Map | Google Maps SDK (separate Web / native implementations) |
| Images | Self-curated R2 library → Wikimedia Commons → Unsplash/Pexels → Places/Brave (fallback) |
| Deployment | GCP Cloud Run (scale-to-zero) |
| Budget | NT$300 / month, with hard usage caps |

### Tech stack
- **Frontend**: Expo (React Native + React Native Web) — thin client.
- **Backend**: Python, FastAPI.
- **Data**: PostgreSQL + pgvector, Redis (cache), object storage (images/audio).
- **AI**: Gemini Live (voice) + RAG + agent tools (`retrieve_site_facts`, `retrieve_cross_cultural`, `translate`, `search_site_images`).
- **Infra**: Docker, GitHub Actions, GCP.

### Repository layout (target)
```
.
├─ docs/            PRD (zh/en/de), architecture docs, ADRs
├─ apps/mobile/     Expo app (thin client)
├─ services/api/    FastAPI backend
├─ pipelines/       Offline content → embedding → pgvector
├─ eval/            RAG / tool-calling evaluation sets
├─ infra/           docker-compose, Dockerfiles, deployment
└─ .github/workflows/  CI
```

### Getting started (planned)
```bash
# Backend (once services/api exists)
cd services/api
docker compose -f ../../infra/docker-compose.yml up   # postgres + redis
# → GET /health should return 200
```
Detailed steps will be added as each component lands.

### Documentation
- PRD: [`docs/prd.en.md`](docs/prd.en.md) · [`docs/prd.md`](docs/prd.md) (中文) · [`docs/prd.de.md`](docs/prd.de.md)
- Architecture decisions: `docs/adr/`

### License
TBD.

---

## 繁體中文

### 這是什麼
外國遊客站在大台北的景點前以語音提問，AI 把景點連結到遊客母國的歷史，顯示字幕並呈現相關圖片。
例：荷蘭遊客在淡水紅毛城 → 17 世紀荷蘭 VOC 貿易史。

這是個人作品集專案，用於應徵 Backend／AI Application Engineer。設計目標是**小而完整**：
前端是薄 client，主力放在後端與 AI 架構。

### MVP 範圍
- 區域：**淡水**與**萬華**（做深不做廣）。
- 即時語音對答與字幕（Gemini Live，經後端中繼）。
- RAG 檢索精選史料，由 Agent 自行判斷何時檢索。
- 自動搜圖 3D Carousel，附來源與授權標註。
- 進入景點提示 + 長按麥克風彈窗。
- 衛星地圖與 GPS 定位。

完整需求見 [`docs/prd.md`](docs/prd.md)。

### 關鍵決策
| 面向 | 選擇 |
| --- | --- |
| 語言 | 英、法、德、日、荷 |
| 即時語音 | Gemini Live API（後端 WebSocket 中繼；API Key 只在後端） |
| 地圖 | Google Maps SDK（Web 與原生分平台實作） |
| 圖片 | 自建 R2 圖庫 → Wikimedia Commons → Unsplash/Pexels → Places/Brave（備援） |
| 部署 | GCP Cloud Run（scale-to-zero） |
| 預算 | 每月 NT$300，含硬性用量上限 |

### 技術棧
- **前端**：Expo（React Native + React Native Web），薄 client。
- **後端**：Python、FastAPI。
- **資料**：PostgreSQL + pgvector、Redis（快取）、物件儲存（圖片／音訊）。
- **AI**：Gemini Live（語音）+ RAG + Agent 工具（`retrieve_site_facts`、`retrieve_cross_cultural`、`translate`、`search_site_images`）。
- **基礎建設**：Docker、GitHub Actions、GCP。

### 目錄結構（目標）
```
.
├─ docs/            PRD（中／英／德）、架構文件、ADR
├─ apps/mobile/     Expo App（薄 client）
├─ services/api/    FastAPI 後端
├─ pipelines/       離線內容 → embedding → pgvector
├─ eval/            RAG／工具呼叫評測集
├─ infra/           docker-compose、Dockerfile、部署
└─ .github/workflows/  CI
```

### 開始使用（規劃中）
```bash
# 後端（待 services/api 建立後）
cd services/api
docker compose -f ../../infra/docker-compose.yml up   # postgres + redis
# → GET /health 應回傳 200
```
各元件完成後會補上詳細步驟。

### 文件
- PRD：[`docs/prd.md`](docs/prd.md)（中文）· [`docs/prd.en.md`](docs/prd.en.md) · [`docs/prd.de.md`](docs/prd.de.md)
- 架構決策：`docs/adr/`

### 授權
待定。

---

## Deutsch

### Worum es geht
Vor einer Sehenswürdigkeit im Großraum Taipeh fragt ein ausländischer Besucher per Sprache; die KI
verknüpft den Ort mit der Geschichte seines Heimatlandes, zeigt Untertitel und passende Bilder.
Beispiel: ein niederländischer Besucher an Fort San Domingo (Tamsui) → niederländische
VOC-Handelsgeschichte des 17. Jahrhunderts.

Dies ist ein persönliches Portfolio-Projekt für Stellen als Backend- / AI-Application-Engineer. Das
Designziel ist **klein, aber vollständig**: ein dünner Client, die eigentliche Arbeit liegt im Backend
und in der KI-Architektur.

### MVP-Umfang
- Bezirke: **Tamsui** und **Wanhua** (tief, nicht breit).
- Echtzeit-Sprachdialog mit Untertiteln (Gemini Live, über das Backend weitergeleitet).
- RAG über kuratierte Geschichte; der Agent entscheidet, wann er abruft.
- Automatische Bildsuche im 3D-Carousel, mit Quellen-/Lizenzangabe.
- Hinweis im Ort + Gedrückt-halten-Mikrofon-Popup.
- Satellitenkarte mit GPS-Positionierung.

Das vollständige PRD: [`docs/prd.de.md`](docs/prd.de.md).

### Zentrale Entscheidungen
| Bereich | Wahl |
| --- | --- |
| Sprachen | Englisch, Französisch, Deutsch, Japanisch, Niederländisch |
| Echtzeit-Sprache | Gemini Live API (Backend-WebSocket-Relay; API-Schlüssel bleibt serverseitig) |
| Karte | Google Maps SDK (getrennte Web-/native Implementierung) |
| Bilder | Eigene R2-Bibliothek → Wikimedia Commons → Unsplash/Pexels → Places/Brave (Fallback) |
| Deployment | GCP Cloud Run (Scale-to-Zero) |
| Budget | NT$300 / Monat, mit harten Nutzungsgrenzen |

### Tech-Stack
- **Frontend**: Expo (React Native + React Native Web) — dünner Client.
- **Backend**: Python, FastAPI.
- **Daten**: PostgreSQL + pgvector, Redis (Cache), Objektspeicher (Bilder/Audio).
- **KI**: Gemini Live (Sprache) + RAG + Agent-Tools (`retrieve_site_facts`, `retrieve_cross_cultural`, `translate`, `search_site_images`).
- **Infrastruktur**: Docker, GitHub Actions, GCP.

### Repository-Struktur (Ziel)
```
.
├─ docs/            PRD (zh/en/de), Architekturdokumente, ADRs
├─ apps/mobile/     Expo-App (dünner Client)
├─ services/api/    FastAPI-Backend
├─ pipelines/       Offline-Inhalte → Embedding → pgvector
├─ eval/            RAG-/Tool-Calling-Evaluationssätze
├─ infra/           docker-compose, Dockerfiles, Deployment
└─ .github/workflows/  CI
```

### Erste Schritte (geplant)
```bash
# Backend (sobald services/api existiert)
cd services/api
docker compose -f ../../infra/docker-compose.yml up   # postgres + redis
# → GET /health sollte 200 zurückgeben
```
Detaillierte Schritte folgen, sobald die einzelnen Komponenten vorliegen.

### Dokumentation
- PRD: [`docs/prd.de.md`](docs/prd.de.md) · [`docs/prd.md`](docs/prd.md) (Chinesisch) · [`docs/prd.en.md`](docs/prd.en.md)
- Architekturentscheidungen: `docs/adr/`

### Lizenz
Noch offen.