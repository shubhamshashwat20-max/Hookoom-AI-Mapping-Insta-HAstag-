# UGC-to-Hotel AI Mapping Engine (Hookom Visual Discovery Engine)

## 1. Objective
Build a system that extracts Instagram UGC signals and maps them to specific hotels using AI and APIs to increase trust and bookings.

## 2. Problem Statement
- Users trust real traveler content more than hotel images  
- Existing platforms focus on destination-level mapping, not hotel-level accuracy  
- Instagram data is unstructured and incomplete  

## 3. Target Users
- Travelers browsing hotels  
- Hotel owners  
- Internal recommendation systems  

## 4. Key Features

### 4.1 UGC Ingestion Layer
- Sources: Instagram API, manual uploads, partner feeds  
- Extract: caption, hashtags, mentions, timestamp, media URL, location ID  

### 4.2 Multi-Signal Extraction
- Geotag  
- Hashtags  
- Mentions  
- Caption NLP  
- Image recognition (future)  

### 4.3 AI/NLP Layer
- Named Entity Recognition  
- Keyword extraction  
- Location detection  

### 4.4 Mapping Engine
Flow:
UGC → Signal Extraction → NLP → Match with hotel DB → Google Places API → Assign hotel  

### 4.5 Confidence Scoring
- Geotag: 0.9  
- Mention + hashtag: 0.8  
- Caption: 0.6  
- Weak signals: 0.3  

### 4.6 Storage
Database: PostgreSQL  

Schema:
- id  
- media_url  
- caption  
- extracted_entities  
- mapped_hotel_id  
- confidence_score  
- created_at  

### 4.7 Display Layer
- Show “Real Traveler Photos” on hotel page  
- Sort by relevance, recency, engagement  

### 4.8 Admin Dashboard (Future)
- Approve/reject mappings  
- Manual override  

## 5. Architecture
Instagram API → Ingestion → Extraction → NLP → Mapping → DB → Frontend  

## 6. Tech Stack
- Backend: Python (FastAPI)  
- AI: spaCy / Transformers  
- APIs: Instagram Graph API, Google Places  
- DB: PostgreSQL, Elasticsearch  
- Frontend: React / Next.js  

## 7. Success Metrics
- Mapping accuracy ≥ 80%  
- Booking conversion increase ≥ 15%  

## 8. Risks
- API limitations  
- Poor data quality  
- Legal compliance  

## 9. Compliance
- Request user permission for UGC reuse  
- Follow platform policies  

## 10. Roadmap
Phase 1: Basic ingestion + mapping  
Phase 2: AI + dashboard  
Phase 3: Personalization + advanced features  

## 11. Vision
Scroll → Discover → Tap → Book instantly  
