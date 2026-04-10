<p align="center">
  <h1 align="center">RAG MongoDB Healthcare Test Intelligence Platform</h1>
  <p align="center">
    Enterprise-grade Retrieval-Augmented Generation system for healthcare QA test management
    <br />
    <strong>v1.0.0</strong> · Node.js · React 19 · MongoDB Atlas · Mistral AI · Groq
  </p>
</p>

---

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Technology Stack](#technology-stack)
- [Features](#features)
- [API Reference](#api-reference)
- [Frontend Integration](#frontend-integration)
- [LLM Prompts & Templates](#llm-prompts--templates)
- [Data Pipeline](#data-pipeline)
- [Query Preprocessing Pipeline](#query-preprocessing-pipeline)
- [Search Index Configuration](#search-index-configuration)
- [Data Models](#data-models)
- [Environment Variables](#environment-variables)
- [Getting Started](#getting-started)
- [Scripts Reference](#scripts-reference)
- [Performance Characteristics](#performance-characteristics)
- [Project Structure](#project-structure)
- [Release Notes](#release-notes)
- [Security Considerations](#security-considerations)

---

## Overview

A full-stack **Retrieval-Augmented Generation (RAG)** platform purpose-built for healthcare QA teams. The system ingests test cases and user stories from Excel/Jira, generates vector embeddings via **Mistral AI**, stores them in **MongoDB Atlas**, and exposes four search strategies — vector, BM25, hybrid, and LLM-powered reranking — through a React dashboard. Post-search, results can be deduplicated, summarized, and used to generate new test cases via **Groq AI**.

### Core Capabilities

| Capability | Description |
|---|---|
| **Multi-format Ingestion** | Excel upload with automatic column mapping, Jira API integration |
| **Embedding Generation** | Mistral AI batch processing (1024-dim, cosine similarity) with cost tracking |
| **4-Mode Search** | Vector, BM25 (field-weighted), Hybrid (configurable fusion), Reranking (Groq LLM) |
| **Query Intelligence** | 4-stage preprocessing: normalization → abbreviation expansion → synonym generation |
| **Result Processing** | Jaccard deduplication (threshold 0.85), concise/detailed AI summarization |
| **Test Case Generation** | LLM-driven generation of healthcare test cases from user stories + existing coverage |
| **Live Configuration** | In-app environment variable editor, real-time job progress tracking |

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        React 19 Frontend                        │
│  ┌──────────┐ ┌──────────┐ ┌───────────┐ ┌──────────────────┐  │
│  │ Data     │ │ Search   │ │Processing │ │ Settings         │  │
│  │ Upload   │ │ (4 modes)│ │ & Prompts │ │ (Env Editor)     │  │
│  └────┬─────┘ └────┬─────┘ └─────┬─────┘ └────────┬─────────┘  │
└───────┼────────────┼─────────────┼─────────────────┼────────────┘
        │            │             │                 │
        ▼            ▼             ▼                 ▼
┌─────────────────────────────────────────────────────────────────┐
│                     Express.js REST API (Port 3001)             │
│  ┌──────────┐ ┌──────────┐ ┌───────────┐ ┌──────────────────┐  │
│  │ Upload & │ │ Search   │ │ Preprocess│ │ Config & Health   │  │
│  │ Embeddings│ │ Endpoints│ │ Summarize │ │ Management        │  │
│  └────┬─────┘ └────┬─────┘ └─────┬─────┘ └──────────────────┘  │
└───────┼────────────┼─────────────┼──────────────────────────────┘
        │            │             │
        ▼            ▼             ▼
┌──────────────┐ ┌──────────────┐ ┌──────────────┐
│ MongoDB Atlas│ │  Mistral AI  │ │   Groq AI    │
│ (Vector+BM25)│ │ (Embeddings) │ │ (Rerank+Sum) │
└──────────────┘ └──────────────┘ └──────────────┘
```

---

## Technology Stack

| Layer | Technology | Version | Purpose |
|---|---|---|---|
| Frontend | React | 19.x | SPA with Material-UI 7, DataGrid |
| Backend | Express.js | 4.x | REST API server |
| Database | MongoDB Atlas | — | Document store with Atlas Search (vector + BM25) |
| Embeddings | Mistral AI | `mistral-embed` | 1024-dimension vector embeddings |
| LLM (Fast) | Groq | `llama-3.2-3b-preview` | Reranking (temp=0, deterministic) |
| LLM (Deep) | Groq | `llama-3.3-70b-versatile` | Summarization & test case generation |
| File Parsing | xlsx / Multer | — | Excel parsing and upload handling |
| Concurrency | p-limit | — | Rate-limited batch API calls |

---

## Features

### 1. Data Ingestion (`ConvertToJson`, `EmbeddingsStore`)

- Upload Excel files containing test cases or user stories
- Automatic column mapping to standardized JSON schema
- Batch embedding generation via Mistral AI (50 docs/batch, 3 concurrent)
- Real-time progress tracking with ETA and cost estimation
- Job polling every 2 seconds with resume-on-refresh support

**Impacted code:**

| File | Lines | Function |
|---|---|---|
| [server/index.js](server/index.js#L343-L556) | 343–556 | Excel upload & conversion dispatch |
| [server/index.js](server/index.js#L616-L677) | 616–677 | Batch embedding job creation |
| [server/index.js](server/index.js#L678-L850) | 678–850 | `processBatchEmbeddings()` background processor |
| [client/src/components/data/ConvertToJson.js](client/src/components/data/ConvertToJson.js) | 60–150 | File upload handler with progress stepper |
| [client/src/components/data/EmbeddingsStore.js](client/src/components/data/EmbeddingsStore.js) | 50–150 | Job polling and status display |
| [src/scripts/embeddings/create-embeddings-batch-mistral.js](src/scripts/embeddings/create-embeddings-batch-mistral.js) | 1–150 | Batch script (50/batch, 3 concurrent, 1s delay) |
| [src/scripts/utilities/mistralEmbedding.js](src/scripts/utilities/mistralEmbedding.js) | 51–170 | `generateEmbedding()` / `generateBatchEmbeddings()` with retry |

### 2. Vector Search (`QuerySearch`)

- Semantic search using Mistral AI cosine-similarity embeddings
- Metadata filtering by module, priority, risk level, automation type
- Dynamic filter options loaded from MongoDB distinct values

**Impacted code:**

| File | Lines | Function |
|---|---|---|
| [server/index.js](server/index.js#L1794-L1871) | 1794–1871 | `POST /api/search` — vector search pipeline |
| [client/src/components/search/QuerySearch.js](client/src/components/search/QuerySearch.js) | 63–88 | Filter option loading from `/api/metadata/distinct` |
| [client/src/components/search/QuerySearch.js](client/src/components/search/QuerySearch.js) | 91–160 | Search execution with filters |

### 3. BM25 Keyword Search (`BM25Search`)

- Full-text search via MongoDB Atlas Search
- Field weighting: `id` 10×, `title` 8×, `module` 5×, `description` 2×, `expectedResults` 1.5×, `steps` 1×, `preRequisites` 0.8×
- Fuzzy matching support

**Impacted code:**

| File | Lines | Function |
|---|---|---|
| [server/index.js](server/index.js#L1873-L1938) | 1873–1938 | `POST /api/search/bm25` — keyword search |
| [client/src/components/search/BM25Search.js](client/src/components/search/BM25Search.js) | 85–130 | BM25 search handler |
| [src/config/testcases-bm25-index.json](src/config/testcases-bm25-index.json) | — | Atlas Search index definition |

### 4. Hybrid Search (`HybridSearch`)

- Combines BM25 + Vector results with configurable weight sliders
- Score fusion (weighted normalization)
- Default 50/50 split, adjustable per query

**Impacted code:**

| File | Lines | Function |
|---|---|---|
| [server/index.js](server/index.js#L1940-L2144) | 1940–2144 | `POST /api/search/hybrid` — fusion pipeline |
| [client/src/components/search/HybridSearch.js](client/src/components/search/HybridSearch.js) | 100–150 | Weight slider controls & search execution |

### 5. Reranking Search (`RerankingSearch`)

- Retrieves top-50 candidates via hybrid search
- Groq LLM scores each result 0–100 for query relevance
- Returns top-K reranked results with before/after comparison tabs

**Impacted code:**

| File | Lines | Function |
|---|---|---|
| [server/index.js](server/index.js#L2146-L2166) | 2146–2166 | `POST /api/search/rerank` — reranking entry point |
| [server/index.js](server/index.js#L1620-L1735) | 1620–1735 | `handleGroqOnlyReranking()` — orchestration |
| [src/scripts/utilities/groqClient.js](src/scripts/utilities/groqClient.js) | 50–150 | `rerankDocuments(query, docs, topK)` with LLM prompt |
| [client/src/components/search/RerankingSearch.js](client/src/components/search/RerankingSearch.js) | 89–120 | Reranking workflow trigger |
| [client/src/components/search/RerankingSearch.js](client/src/components/search/RerankingSearch.js) | 233–298 | Before/after comparison tabs |

### 6. Query Preprocessing (`QueryPreprocessing`)

- **Stage 1** — Test case ID extraction (patterns: `TC_001`, `TC_287`)
- **Stage 2** — Normalization (lowercase, trim, strip special chars)
- **Stage 3** — Abbreviation expansion (50+ healthcare terms: UHID → unique health id, OTP → one time password)
- **Stage 4** — Synonym generation (up to 5 query variations)

**Impacted code:**

| File | Lines | Function |
|---|---|---|
| [server/index.js](server/index.js#L1253-L1295) | 1253–1295 | `POST /api/search/preprocess` — pipeline orchestrator |
| [server/index.js](server/index.js#L1297-L1313) | 1297–1313 | `POST /api/search/analyze` — dry-run analysis |
| [src/scripts/query-preprocessing/queryPreprocessor.js](src/scripts/query-preprocessing/queryPreprocessor.js) | 1–100 | `preprocessQuery()` — full pipeline |
| [src/scripts/query-preprocessing/normalizer.js](src/scripts/query-preprocessing/normalizer.js) | 1–60 | Text normalization & ID extraction |
| [src/scripts/query-preprocessing/abbreviationMapper.js](src/scripts/query-preprocessing/abbreviationMapper.js) | 1–50 | `expandAbbreviations()` |
| [src/scripts/query-preprocessing/synonymExpander.js](src/scripts/query-preprocessing/synonymExpander.js) | 1–80 | `expandSynonyms()` — 5 variations |
| [src/scripts/query-preprocessing/dictionaries.js](src/scripts/query-preprocessing/dictionaries.js) | 1–100 | Healthcare abbreviation & synonym maps |
| [client/src/components/processing/QueryPreprocessing.js](client/src/components/processing/QueryPreprocessing.js) | 40–128 | Preprocessing UI & search integration |

### 7. Summarization & Deduplication (`SummarizationDedup`)

- **Deduplication**: Jaccard similarity comparison (default threshold 0.85)
- **Summarization**: Two modes via Groq LLM
  - *Concise* — 2–3 sentence overview
  - *Detailed* — 8-section comprehensive analysis (functional coverage, risk, gaps, compliance)

**Impacted code:**

| File | Lines | Function |
|---|---|---|
| [server/index.js](server/index.js#L1318-L1370) | 1318–1370 | `POST /api/search/deduplicate` — Jaccard dedup |
| [server/index.js](server/index.js#L1372-L1533) | 1372–1533 | `POST /api/search/summarize` — Groq summarization |
| [src/scripts/utilities/groqClient.js](src/scripts/utilities/groqClient.js) | 150–250 | `summarizeResults()` |
| [client/src/components/processing/SummarizationDedup.js](client/src/components/processing/SummarizationDedup.js) | 60–120 | Dedup & summarization UI |

### 8. Test Case Generation via Prompt (`PromptSchemaManager`)

- Constructs a structured prompt for Groq LLM to generate 6 healthcare test cases
- Inputs: user story + existing test coverage from search results
- Output: JSON with analysis, test cases, rationale, and recommendations

**Impacted code:**

| File | Lines | Function |
|---|---|---|
| [client/src/components/processing/PromptSchemaManager.js](client/src/components/processing/PromptSchemaManager.js) | 50–100 | Prompt template construction |
| [client/src/components/processing/PromptSchemaManager.js](client/src/components/processing/PromptSchemaManager.js) | 77–149 | Full prompt schema (persona, context, format) |
| [server/index.js](server/index.js) | — | `POST /api/test-prompt` — Groq prompt execution |

### 9. Settings & Configuration (`Settings`)

- Live environment variable viewer/editor
- Supports all MongoDB, Mistral, Groq, and Jira configuration keys

**Impacted code:**

| File | Lines | Function |
|---|---|---|
| [client/src/components/settings/Settings.js](client/src/components/settings/Settings.js) | 46–68 | Load env vars from `GET /api/env` |
| [client/src/components/settings/Settings.js](client/src/components/settings/Settings.js) | 155–178 | Save env vars via `POST /api/env` |
| [server/index.js](server/index.js#L140-L300) | 140–300 | `/api/env` GET/POST handlers |

---

## API Reference

### Health & Configuration

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/health` | Server health check |
| `GET` | `/api/env` | Fetch current environment variables |
| `POST` | `/api/env` | Update environment variables at runtime |
| `GET` | `/api/files` | List available JSON data files |
| `GET` | `/api/metadata/distinct` | Distinct filter values (modules, priorities, risks, types) |

### File Management

| Method | Endpoint | Description | Body |
|---|---|---|---|
| `POST` | `/api/upload-excel` | Upload Excel, convert to JSON | `multipart/form-data`: `file`, `dataType` (`testcases`\|`userstories`), `sheetName` |

### Embeddings

| Method | Endpoint | Description | Body |
|---|---|---|---|
| `POST` | `/api/create-embeddings` | Create embeddings sequentially | `{ fileName, collectionName, vectorIndexName }` |
| `POST` | `/api/create-embeddings-batch` | Launch batch embedding job | `{ fileName, collectionName, vectorIndexName }` |
| `GET` | `/api/jobs/active` | List active embedding jobs | — |
| `GET` | `/api/jobs/:jobId` | Get job status and progress | — |

### Search

| Method | Endpoint | Description | Body |
|---|---|---|---|
| `POST` | `/api/search` | Vector search (Mistral cosine) | `{ query, limit, filters, dbName, collectionName, vectorIndexName }` |
| `POST` | `/api/search/bm25` | BM25 keyword search | `{ query, limit, fuzzy, dbName, collectionName, bm25IndexName }` |
| `POST` | `/api/search/hybrid` | Hybrid BM25 + Vector | `{ query, limit, bm25Weight, vectorWeight, ...db config }` |
| `POST` | `/api/search/rerank` | Groq-reranked search | `{ query, limit, ...db config }` |

### Processing

| Method | Endpoint | Description | Body |
|---|---|---|---|
| `POST` | `/api/search/preprocess` | Preprocess query (4 stages) | `{ query, options }` |
| `POST` | `/api/search/analyze` | Analyze query (dry run) | `{ query }` |
| `POST` | `/api/search/deduplicate` | Remove duplicate results | `{ results, threshold }` |
| `POST` | `/api/search/summarize` | Summarize results via Groq | `{ query, results, mode }` (`concise`\|`detailed`) |

### Utilities

| Method | Endpoint | Description | Body |
|---|---|---|---|
| `POST` | `/api/test-prompt` | Execute arbitrary Groq prompt | `{ prompt, temperature, maxTokens }` |
| `GET` | `/api/testcases/latest-id` | Get next available test case ID | — |

---

## Frontend Integration

### Component → API Mapping

| Component | Primary API Calls | Port |
|---|---|---|
| `ConvertToJson` | `POST /api/upload-excel` | 3001 |
| `EmbeddingsStore` | `POST /api/create-embeddings-batch`, `GET /api/jobs/:jobId` (poll 2s) | 3001 |
| `QuerySearch` | `GET /api/metadata/distinct`, `POST /api/search` | 3001 |
| `BM25Search` | `POST /api/search/bm25` | 3001 |
| `HybridSearch` | `POST /api/search/hybrid` | 3001 |
| `RerankingSearch` | `POST /api/search/rerank` | 3001 |
| `QueryPreprocessing` | `POST /api/search/preprocess` → `POST /api/search` | 3001 |
| `SummarizationDedup` | `POST /api/search/deduplicate`, `POST /api/search/summarize` | 3001 |
| `PromptSchemaManager` | `POST /api/test-prompt` | 3001 |
| `Settings` | `GET /api/env`, `POST /api/env` | 3001 |

### Navigation Structure (`App.js`)

The sidebar provides ten feature sections organized under four groups:

1. **Data Management** — Convert to JSON, Store Embeddings
2. **Search** — Vector Search, BM25 Search, Hybrid Search, Reranking Search
3. **Processing** — Query Preprocessing, Prompt & Schema Manager, Summarization & Dedup
4. **Configuration** — Settings

---

## LLM Prompts & Templates

### Prompt 1 — Groq Reranking

**File:** [src/scripts/utilities/groqClient.js](src/scripts/utilities/groqClient.js) (Lines 50–110)

```
System: You are a relevance scoring assistant.

User:
  Score each document's relevance to the query on a scale of 0-100.
  Query: "{query}"
  Documents: [numbered list with title, module, description]

  Return ONLY valid JSON:
  {"rankings": [{"index": 0, "score": 95}, {"index": 1, "score": 87}]}
  Sort by score descending. Top {topK} only.
```

| Parameter | Value |
|---|---|
| Model | `llama-3.2-3b-preview` |
| Temperature | 0 (deterministic) |
| Max Tokens | 1000 |

### Prompt 2 — Concise Summarization

**File:** [server/index.js](server/index.js) (Lines 1399–1422)

```
System: You are a QA expert specializing in healthcare systems.
User: Provide a concise summary of the test cases in 2-3 sentences,
      highlighting the main functionality being tested and key scenarios covered.
```

### Prompt 3 — Detailed Summarization

**File:** [server/index.js](server/index.js) (Lines 1381–1398)

```
System: You are a senior QA expert specializing in healthcare systems
        with 10+ years of experience.
User: Provide COMPREHENSIVE analysis including:
  1. FUNCTIONAL COVERAGE ANALYSIS — Group test cases by modules/functionality
  2. PRIORITY & RISK ASSESSMENT — Analyze priority distribution and risk coverage
  3. EDGE CASES & NEGATIVE SCENARIOS — Identify coverage
  4. AUTOMATION READINESS — Assess automation vs manual distribution
  5. CRITICAL GAPS — Identify missing test scenarios
  6. HEALTHCARE COMPLIANCE — Note regulatory/compliance testing gaps
  7. INTEGRATION POINTS — Identify inter-module dependencies
```

| Parameter | Value |
|---|---|
| Model | `llama-3.3-70b-versatile` |
| Temperature | 0.3 |

### Prompt 4 — Test Case Generation

**File:** [client/src/components/processing/PromptSchemaManager.js](client/src/components/processing/PromptSchemaManager.js) (Lines 77–149)

```
Persona: Senior QA Engineer with healthcare expertise (HIPAA, HMS, PHI/PII)
Context: MongoDB database with 6,000+ healthcare test cases
Task: Generate 6 high-quality test cases for a given user story
Output: JSON with analysis, newTestCases[], rationale[], recommendations

Each test case includes:
  testCaseId, module, title, description, preconditions,
  testSteps, expectedResults, priority (P1/P2/P3),
  testType, riskLevel, linkedUserStories, sourceCitations,
  complianceNotes, estimatedExecutionTime
```

---

## Data Pipeline

```
Excel File (.xlsx)
  │
  ├─ Test Cases ──► excel-to-json.js ──► converted-{timestamp}.json
  │                                          │
  └─ User Stories ─► excel-to-userstories.js ─► stories-{timestamp}.json
                     (or fetch-jira-stories.js)    │
                                                   ▼
                                    create-embeddings-batch-mistral.js
                                    ┌──────────────────────────┐
                                    │ Batch: 50 docs/batch     │
                                    │ Concurrency: 3 parallel  │
                                    │ Delay: 1000ms between    │
                                    │ MongoDB insert: 100/batch│
                                    │ Model: mistral-embed     │
                                    │ Dimensions: 1024         │
                                    └──────────┬───────────────┘
                                               ▼
                                      MongoDB Atlas Collection
                                    (documents + embedding field)
                                               │
                                   ┌───────────┼───────────┐
                                   ▼           ▼           ▼
                              Vector Index  BM25 Index  Filters
                              (cosine sim)  (weighted)  (metadata)
```

---

## Query Preprocessing Pipeline

```
Raw Query: "UHID patient login issue OTP not working"
  │
  ├─ Stage 1: ID Extraction ──► Finds TC_XXX patterns
  │
  ├─ Stage 2: Normalization ──► lowercase, trim, strip special chars
  │   Result: "uhid patient login issue otp not working"
  │
  ├─ Stage 3: Abbreviation Expansion
  │   UHID → "unique health id", OTP → "one time password"
  │   Result: "unique health id patient login issue one time password not working"
  │
  └─ Stage 4: Synonym Generation (up to 5 variations)
      ├─ "unique health id person sign in problem one time password failed"
      ├─ "unique health id customer authenticate error one time password verify"
      └─ "unique health id user access issue verification code not received"
```

### Healthcare Abbreviation Dictionary (50+ terms)

| Abbreviation | Expansion |
|---|---|
| UHID | unique health id |
| MRN | medical record number |
| OPD | outpatient department |
| IPD | inpatient department |
| ICU | intensive care unit |
| OTP | one time password |
| EMR | electronic medical record |
| HMS | hospital management system |
| BP | blood pressure |
| ECG | electrocardiogram |

Full dictionary: [src/scripts/query-preprocessing/dictionaries.js](src/scripts/query-preprocessing/dictionaries.js)

---

## Search Index Configuration

### Test Cases — Vector Index

**File:** [src/config/testcases-vector-index.json](src/config/testcases-vector-index.json)

| Field | Type | Details |
|---|---|---|
| `embedding` | vector | 1024 dimensions, cosine similarity |
| `id` | filter | Exact match on test case ID |
| `module` | filter | Module-level filtering |
| `title` | filter | Title-level filtering |

### Test Cases — BM25 Index

**File:** [src/config/testcases-bm25-index.json](src/config/testcases-bm25-index.json)

| Field | Analyzer | Weight |
|---|---|---|
| `id` | `lucene.keyword` | 10× |
| `title` | `lucene.standard` | 8× |
| `module` | `lucene.standard` | 5× |
| `description` | `lucene.standard` | 2× |
| `expectedResults` | `lucene.standard` | 1.5× |
| `steps` | `lucene.standard` | 1× |
| `preRequisites` | `lucene.standard` | 0.8× |

### User Stories — Vector Index

**File:** [src/config/user-stories-vector-index.json](src/config/user-stories-vector-index.json)

| Field | Type |
|---|---|
| `embedding` | vector (1024-dim, cosine) |
| `jiraMetadata.projectKey` | filter |
| `status.name` | filter |
| `priority.name` | filter |
| `assignee.displayName` | filter |

---

## Data Models

### Test Case Document

```jsonc
{
  "id": "TC_001",
  "module": "Patient Registration",
  "title": "Create new patient with OTP verification",
  "description": "...",
  "preRequisites": "Patient not in system",
  "steps": ["Step 1: Enter UHID", "Step 2: Verify OTP"],
  "expectedResults": "Patient record created successfully",
  "automationManual": "Automation",
  "priority": "High",
  "risk": "Medium",
  "type": "Functional",
  "embedding": [/* 1024 floats */],
  "embeddingMetadata": {
    "model": "mistral-embed",
    "tokens": 256,
    "cost": 0.000025,
    "apiSource": "mistral-batch"
  }
}
```

### User Story Document

```jsonc
{
  "key": "HC-287",
  "summary": "Dynamic Queue List of AHC",
  "description": "...",
  "status": { "name": "In Progress", "category": "In Progress" },
  "priority": { "name": "P1", "id": "1" },
  "assignee": { "displayName": "Dr. Smith", "emailAddress": "..." },
  "components": ["Doctor Dashboard", "Patient Queue"],
  "labels": ["urgent", "real-time"],
  "fixVersions": ["1.21.2"],
  "storyPoints": 8,
  "acceptanceCriteria": "Given doctor dashboard is open...",
  "embedding": [/* 1024 floats */],
  "jiraMetadata": { "projectKey": "HC", "issueKey": "HC-287", "issueType": "Story" }
}
```

---

## Environment Variables

Create a `.env` file in the project root:

```env
# MongoDB Atlas
MONGODB_URI=mongodb+srv://<user>:<password>@<cluster>.mongodb.net/?appName=<app>
DB_NAME=db_stories_tests
COLLECTION_NAME=test_cases
USER_STORIES_COLLECTION_NAME=user_stories

# Atlas Search Indexes
VECTOR_INDEX_NAME=vector_index
BM25_INDEX_NAME=BM25_search
USER_STORIES_VECTOR_INDEX_NAME=user_stories_vector_index

# Mistral AI (Embeddings)
MISTRAL_API_KEY=<your-mistral-api-key>
MISTRAL_EMBEDDING_MODEL=mistral-embed

# Groq AI (Reranking & Summarization)
GROQ_API_KEY=<your-groq-api-key>
GROQ_RERANK_MODEL=openai/gpt-oss-120b
GROQ_SUMMARIZATION_MODEL=openai/gpt-oss-120b

# Optional: Jira Integration
JIRA_BASE_URL=https://your-org.atlassian.net
JIRA_EMAIL=email@company.com
JIRA_API_TOKEN=<your-jira-token>
JIRA_PROJECT_KEY=HC

# Server
PORT=3001
```

---

## Getting Started

### Prerequisites

- **Node.js** ≥ 18.x
- **MongoDB Atlas** cluster with Atlas Search enabled
- **Mistral AI** API key
- **Groq** API key

### Installation

```bash
# Clone & install
git clone <repository-url>
cd rag-mongo-demo-v8
npm install          # Installs root + client dependencies (postinstall hook)

# Configure environment
cp .env.example .env
# Edit .env with your credentials

# Create MongoDB Atlas Search indexes using configs in src/config/
```

### Running

```bash
# Development (concurrent server + client)
npm run dev

# Or separately:
npm run server       # Express API on port 3001
npm run client       # React dev server on port 3000
```

### Atlas Search Index Setup

Create these indexes in MongoDB Atlas using the JSON definitions in `src/config/`:

1. **Vector Index** on `test_cases` → use [testcases-vector-index.json](src/config/testcases-vector-index.json)
2. **BM25 Index** on `test_cases` → use [testcases-bm25-index.json](src/config/testcases-bm25-index.json)
3. **Vector Index** on `user_stories` → use [user-stories-vector-index.json](src/config/user-stories-vector-index.json)
4. **BM25 Index** on `user_stories` → use [user-stories-bm25-index.json](src/config/user-stories-bm25-index.json)

---

## Scripts Reference

### Data Conversion

| Script | Command | Purpose |
|---|---|---|
| [excel-to-json.js](src/scripts/data-conversion/excel-to-json.js) | `node src/scripts/data-conversion/excel-to-json.js` | Convert Excel test cases to JSON |
| [excel-to-userstories.js](src/scripts/data-conversion/excel-to-userstories.js) | `node src/scripts/data-conversion/excel-to-userstories.js` | Convert Excel user stories to Jira-like JSON |
| [fetch-jira-stories.js](src/scripts/data-conversion/fetch-jira-stories.js) | `node src/scripts/data-conversion/fetch-jira-stories.js` | Fetch stories directly from Jira API |

### Embedding Generation

| Script | Command | Purpose |
|---|---|---|
| [create-embeddings-batch-mistral.js](src/scripts/embeddings/create-embeddings-batch-mistral.js) | `node src/scripts/embeddings/create-embeddings-batch-mistral.js` | Batch embed test cases (50/batch) |
| [create-userstories-embeddings-batch-mistral.js](src/scripts/embeddings/create-userstories-embeddings-batch-mistral.js) | `node src/scripts/embeddings/create-userstories-embeddings-batch-mistral.js` | Batch embed user stories |

### Search (CLI)

| Script | Command | Purpose |
|---|---|---|
| [search-vector-db.js](src/scripts/search/search-vector-db.js) | `node src/scripts/search/search-vector-db.js` | CLI vector search |
| [bm25-search.js](src/scripts/search/bm25-search.js) | `node src/scripts/search/bm25-search.js` | CLI BM25 search |
| [score-fusion-search.js](src/scripts/search/score-fusion-search.js) | `node src/scripts/search/score-fusion-search.js` | CLI hybrid search |
| [rerank-search.js](src/scripts/search/rerank-search.js) | `node src/scripts/search/rerank-search.js` | CLI reranking search |
| [search-combined-stores.js](src/scripts/search/search-combined-stores.js) | `node src/scripts/search/search-combined-stores.js` | Search across multiple collections |
| [search-jira-stories.js](src/scripts/search/search-jira-stories.js) | `node src/scripts/search/search-jira-stories.js` | Search user stories collection |
| [compare-field-weights.js](src/scripts/search/compare-field-weights.js) | `node src/scripts/search/compare-field-weights.js` | Compare BM25 field weight configurations |

### Utilities

| Script | Command | Purpose |
|---|---|---|
| [delete-all-documents.js](src/scripts/utilities/delete-all-documents.js) | `node src/scripts/utilities/delete-all-documents.js` | Delete all documents from a collection |
| [test-preprocessing.js](src/scripts/query-preprocessing/test-preprocessing.js) | `node src/scripts/query-preprocessing/test-preprocessing.js` | Test query preprocessing pipeline |

---

## Performance Characteristics

| Operation | Latency | Notes |
|---|---|---|
| Vector Search | ~100–200ms | Includes Mistral embedding generation |
| BM25 Search | ~50–100ms | No embedding needed |
| Hybrid Search | ~150–300ms | Parallel BM25 + vector, then fusion |
| Reranking | ~500–1000ms | Groq API latency for LLM scoring |
| Embedding (single) | ~200ms | Per document |
| Embedding (batch 50) | ~2–4s | Per batch, 3 concurrent |
| Deduplication | <50ms | In-memory Jaccard comparison |
| Summarization | ~2–5s | Groq LLM generation |

| Batch Tuning | Value |
|---|---|
| Documents per batch | 50 |
| Concurrent batches | 3 |
| Delay between batches | 1000ms |
| MongoDB insert batch | 100 documents |
| Job poll interval (UI) | 2000ms |
| Job timeout | 5 hours |
| Embedding cost | ~$0.10 / 1M tokens |

---

## Project Structure

```
rag-mongo-demo-v8/
├── .env                                    # Environment configuration
├── package.json                            # Root package (dev script, postinstall)
├── server/
│   └── index.js                            # Express API (all endpoints)
├── client/
│   ├── package.json                        # React dependencies
│   ├── public/                             # Static assets
│   ├── build/                              # Production build
│   └── src/
│       ├── App.js                          # Main app (sidebar, theme, routing)
│       ├── App.css / index.css             # Styles
│       └── components/
│           ├── data/
│           │   ├── ConvertToJson.js         # Excel upload & conversion
│           │   └── EmbeddingsStore.js       # Batch embedding with job tracking
│           ├── search/
│           │   ├── QuerySearch.js           # Vector search with filters
│           │   ├── BM25Search.js            # Keyword search
│           │   ├── HybridSearch.js          # Fusion search with weight sliders
│           │   └── RerankingSearch.js        # LLM reranking with comparison
│           ├── processing/
│           │   ├── QueryPreprocessing.js    # 4-stage query pipeline
│           │   ├── PromptSchemaManager.js   # Test case generation prompts
│           │   └── SummarizationDedup.js    # Dedup + AI summarization
│           └── settings/
│               └── Settings.js             # Environment variable editor
├── src/
│   ├── config/                             # MongoDB Atlas Search index definitions
│   ├── data/                               # Converted JSON data files
│   └── scripts/
│       ├── data-conversion/                # Excel/Jira importers
│       ├── embeddings/                     # Batch embedding scripts
│       ├── query-preprocessing/            # Normalization, abbreviations, synonyms
│       ├── search/                         # CLI search tools
│       └── utilities/                      # Mistral, Groq clients, DB utilities
├── releases/                               # Release documentation & user stories
└── uploads/                                # Uploaded Excel files (temp storage)
```

---

## Release Notes

### v1.21.2

| Story | Title | Priority | Status |
|---|---|---|---|
| HC-287 | Dynamic Queue List of AHC (Enhanced Real-Time Filtering) | P1 | In Progress |
| HC-310 | Doctor Prescription Verification Workflow | P1 | To Do |
| HC-311 | Automated Insurance Pre-Authorization for Radiology Tests | P1 | In Progress |

User story details: [releases/1.21.2/stories/](releases/1.21.2/stories/)

---

## Security Considerations

- **API Keys**: Stored in `.env`, never committed to version control. The `.env` file must be added to `.gitignore`.
- **MongoDB Connection**: Uses TLS/SSL with connection pooling (`maxPoolSize: 20`).
- **Input Validation**: Search queries and file uploads are validated server-side before processing.
- **DNS Hardening**: Custom DNS servers (`8.8.8.8`, `8.8.4.4`) configured for reliable resolution.
- **File Uploads**: Restricted via Multer configuration; stored in isolated `uploads/` directory.
- **No Auth Layer**: The current deployment assumes a trusted network. Add authentication middleware (e.g., JWT, OAuth 2.0) before exposing to untrusted networks.

---

<p align="center">
  Built for Healthcare QA Intelligence
</p>
