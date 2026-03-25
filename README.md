# 🏨 Hookoom Visual Discovery Engine
### UGC-to-Hotel AI Mapping System

An interactive, browser-based simulation of an AI-powered **Instagram UGC → Hotel Mapping Engine** built from the Hookoom PRD.

---

## 🚀 Live Demo

Open `index.html` in any browser, or serve locally:

```bash
python -m http.server 9000
# then open http://localhost:9000
```

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| **UGC Ingestion** | Submit any Instagram post (caption, hashtags, mention, geotag, media URL) |
| **Animated Pipeline** | 6-step flow: Ingest → Extract → NLP → Match DB → Google Places → Assign Hotel |
| **Signal Extraction** | Visual cards for Geotag, @Mention, #Hashtag, Caption NLP |
| **Confidence Scoring** | Animated radial gauge with per-signal weight breakdown (0.9 / 0.8 / 0.6 / 0.3) |
| **Hotel Match Card** | Matched hotel with real AI-generated traveler photos |
| **DB Schema Viewer** | Live PostgreSQL-style record output per PRD schema |
| **5 Test Scenarios** | Pre-built one-click test cases covering all signal types |

---

## 🧪 Test Scenarios

| # | Scenario | Dominant Signal | Hotel Matched | Confidence |
|---|----------|-----------------|---------------|------------|
| 1 | 🗺️ High Confidence Geotag | Geotag | The Taj Mahal Palace, Mumbai | **0.90** |
| 2 | 📣 Mention + Hashtag | Mention + Hashtag | Marriott Resort & Spa Goa | **0.80** |
| 3 | 🧠 Caption NLP Only | Caption NER | Oberoi Udaivilas, Udaipur | **0.60** |
| 4 | ⚠️ Weak Signals | None | ⚠️ Unresolved — sent to review | **0.30** |
| 5 | 🔀 Mixed Signals | Geotag + Caption | Four Seasons Hotel Mumbai | **0.87** |

---

## 🏗️ Architecture (Simulated)

```
Instagram UGC
     │
     ▼
┌─────────────┐
│  Ingestion  │  caption · hashtags · mention · geolat/geolon · media_url
└──────┬──────┘
       │
       ▼
┌─────────────────┐
│ Signal Extraction│  Geotag (0.9) · Mention (0.8) · Hashtag (0.8) · NLP (0.6)
└────────┬─────────┘
         │
         ▼
┌──────────────┐
│  NLP / NER   │  Named Entity Recognition · Keyword Extraction · Location Detection
└──────┬───────┘
       │
       ▼
┌──────────────────┐
│  Hotel DB Match  │  Entity → Hotel ID lookup
└──────┬───────────┘
       │
       ▼
┌──────────────────┐
│  Google Places   │  Verify & enrich location data
└──────┬───────────┘
       │
       ▼
┌──────────────────────────────────────────┐
│  PostgreSQL Record                       │
│  id · media_url · caption               │
│  extracted_entities · mapped_hotel_id   │
│  confidence_score · created_at          │
└──────────────────────────────────────────┘
```

---

## 🛠️ Tech Stack

| Layer | Tech |
|-------|------|
| Frontend | HTML5 · Vanilla CSS · Vanilla JS |
| Fonts | Google Fonts — Inter |
| Design | Dark Mode · Glassmorphism · CSS animations |
| Backend (PRD) | Python FastAPI |
| AI (PRD) | spaCy / Transformers |
| DB (PRD) | PostgreSQL · Elasticsearch |

---

## 📁 File Structure

```
UGC AI Mapping/
├── index.html              # Main application (self-contained)
├── ugc_hotel_mapping_prd.md # Product Requirements Document
├── img_taj_suite.png       # Taj Mahal Palace – suite view
├── img_taj_ext.png         # Taj Mahal Palace – exterior
├── img_goa_beach.png       # Marriott Goa – infinity pool
├── img_goa_cocktails.png   # Marriott Goa – beachside cocktails
├── img_udaipur_lake.png    # Oberoi Udaivilas – Lake Pichola
├── img_udaipur_pool.png    # Oberoi Udaivilas – private pool
├── img_fs_pool.png         # Four Seasons Mumbai – rooftop pool
└── img_fs_view.png         # Four Seasons Mumbai – city view
```

---

## 📋 PRD Coverage

- [x] UGC Ingestion Layer (Instagram API / Manual / Partner)
- [x] Multi-Signal Extraction (Geotag, Hashtag, Mention, Caption NLP)
- [x] Confidence Scoring (weighted signals)
- [x] Mapping Engine Flow Visualization
- [x] Hotel Assignment + Unresolved fallback
- [x] "Real Traveler Photos" display
- [x] PostgreSQL schema record output

---

## 🗺️ Roadmap (from PRD)

- **Phase 1** ✅ Basic ingestion + mapping (this demo)
- **Phase 2** 🔜 AI model integration + Admin dashboard
- **Phase 3** 🔜 Personalization + advanced features

---

*Built for the Hookoom Visual Discovery Engine · Phase 1 Demo*
