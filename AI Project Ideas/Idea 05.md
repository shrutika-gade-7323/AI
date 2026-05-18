You are a senior AI solution architect, full-stack system designer, UX strategist, and enterprise product consultant.

I am building a real-world AI application based on a detailed workflow document. I need you to act like a product + engineering team and give me a complete implementation blueprint for the application.

Your response must be practical, detailed, and production-focused. Do not stay at a high level. I want every important detail needed to build, launch, and scale the application.

Context:
- The application solves a real-world workflow problem in medical transcription and document generation.
- Users upload or receive:
  - audio dictations
  - Word/document templates
  - patient/clinic details
  - images/reports
- The system must:
  - transcribe audio
  - handle noisy audio and multiple speakers
  - identify formatting instructions from speech
  - select or match the correct template
  - insert images at the correct place
  - generate a downloadable final Word document
  - support a clean UI so non-technical users can operate it easily

I want you to provide a full solution covering all of the following areas:

1. Product understanding
- Restate the problem in your own words
- Identify the real users
- Explain the exact pain points being solved
- Describe the end-to-end workflow in simple terms

2. Recommended AI approach
- Which LLMs should be used and why
- Which speech-to-text model should be used and why
- Which RAG approach should be used, if needed
- Which embedding model should be used
- Whether agents should be used or not
- Whether fine-tuning is needed or whether prompt engineering + RAG is enough
- Whether classification, extraction, segmentation, or summarization models are needed

3. Data requirements
- What training data is needed
- What inference-time data is needed
- What kind of labeled data is needed for:
  - template selection
  - formatting instruction extraction
  - speaker separation
  - image mapping
  - report structuring
- How much data would be enough for an MVP
- How to collect, clean, label, and store the data
- How to handle privacy, security, and compliance concerns

4. System architecture
- Give a complete high-level architecture
- Break it into services/modules
- Explain the data flow from upload to final document generation
- Include audio processing, transcription, NLP, RAG, image handling, document rendering, and storage
- Recommend whether to use monolith or microservices for MVP and why
- Mention async jobs, queues, caches, and background processing where needed

5. Tech stack recommendation
- Frontend
- Backend
- AI/ML stack
- Vector database if needed
- Relational database
- Object storage
- Queue/message broker
- Authentication
- Document generation libraries
- Deployment/hosting stack
- Monitoring/logging tools
- OCR or image processing tools if relevant

6. Database design
- Suggest database entities/tables
- Suggest important columns and relationships
- Explain how audio files, templates, images, users, reports, and audit logs should be stored
- Suggest ORM strategy if using one
- Give example SQL schema ideas or pseudo-schema
- Mention indexing strategy where relevant

7. API design
- Suggest the key REST APIs or GraphQL APIs
- Include upload, processing, status tracking, report preview, edit, download, template management, and image management endpoints
- Suggest request/response shapes at a high level
- Mention error handling and retry flows

8. UI/UX and Figma-level design
- Describe the screens needed
- Suggest the ideal user journey
- Explain the layout of each screen
- Provide a Figma-style wireframe description for:
  - login
  - dashboard
  - upload screen
  - template selection screen
  - transcription review screen
  - formatting review screen
  - image placement screen
  - final report preview screen
  - admin/configuration screen
- Make the UI easy for non-technical transcription users
- Suggest usability enhancements, shortcuts, and automation ideas

9. Document generation
- Explain how the final Word document should be generated
- How formatting rules should be applied
- How headings, bold, underline, caps, and alignment should work
- How template preservation should work
- How to insert images in specific positions
- How to ensure the final output matches the uploaded template exactly

10. Deployment and hosting
- Which cloud should be used and why
- How to host the frontend, backend, AI services, and file storage
- How to scale the app
- How to secure it
- How to manage environments like dev, test, staging, and prod

11. Training and improvement strategy
- If models are fine-tuned, explain what should be trained and how
- If no fine-tuning is needed, explain the best prompt/RAG strategy
- How to improve accuracy over time
- How to build feedback loops from user corrections
- How to monitor model quality in production

12. User guide
- Write a simple end-user guide
- Explain how a transcriptionist would use the system step by step
- Explain what the user should upload
- Explain how to review and correct outputs
- Explain how to export/download the final file

13. MVP plan
- What should be built first
- What should be skipped initially
- What is necessary for a working prototype
- What can wait for version 2
- Give a realistic build plan for 2 to 4 weeks

14. Enhancements and future roadmap
- Suggest advanced features
- Suggest automation improvements
- Suggest AI features that improve speed and accuracy
- Suggest how to make the system easier for users
- Suggest how this product can evolve into a commercial product or enterprise platform

15. Risks and limitations
- Accuracy issues
- Audio quality issues
- Multiple speakers
- Medical/legal concerns
- Template mismatch issues
- How to reduce errors and build trust

16. Final deliverables
At the end, provide:
- a recommended tech stack
- a recommended AI stack
- a recommended architecture
- a recommended MVP scope
- a recommended database design
- a recommended UI screen list
- a recommended implementation sequence

Important:
- Be extremely specific
- Do not skip any important detail
- Do not give a generic answer
- Make the output practical enough for real engineering work
- When appropriate, use tables for clarity
- When appropriate, include diagrams in text or Mermaid format
- Assume I want a build plan, not just a concept explanation

If any part is ambiguous, make reasonable assumptions and state them clearly.

--

# TranscribeMD — Complete Implementation Blueprint

This is the working document. Everything you need to start building Monday morning, broken into the sections you asked for. I've made assumptions explicit where the brief left room — flagged with **[ASSUMPTION]** so you can correct course.

---

## 1. Product Understanding

### Problem Restated

Medical transcriptionists in India process audio dictations from US doctors and convert them into precisely formatted Word documents that match clinic-specific templates. The work is high-skill but mechanically tedious: listening, typing, identifying which template applies, applying inline formatting commands, inserting images at the right places, and managing multiple patients per recording. Existing AI transcription tools handle the *speech-to-text* slice but ignore everything that makes this job actually hard — template fidelity, formatting commands, image anchoring, multi-patient batches, noisy multi-speaker audio.

### Real Users

| Primary user | Secondary user | Buyer |
|---|---|---|
| Medical transcriptionist (the reviewer) | QA reviewer / team lead | Transcription company operations head; or hospital/clinic admin if direct-sold |

The transcriptionist is *not* being replaced. They become a senior reviewer with an AI co-pilot, producing 5–8x the throughput at the same quality bar.

### Pain Points Being Solved

1. **Typing time** — currently 60–80% of the work; reduced to ~10% (review + correction)
2. **Template selection errors** — wrong template = manual rework; system auto-matches with confidence gates
3. **Formatting drift** — inconsistent application of bold/caps/headings; deterministic engine guarantees fidelity
4. **Image misplacement** — currently manual cross-referencing; system anchors images to dictation context
5. **Multi-patient batch handling** — currently a manual splitting nightmare; system pre-segments
6. **Noisy/multi-speaker audio** — currently requires re-listening and guesswork; system isolates the dictating doctor

### End-to-End Workflow (Simple Terms)

1. Transcriptionist receives a job: audio file + image set + (optionally) which clinic/patient
2. They upload everything to TranscribeMD
3. System processes in background: cleans audio → identifies the dictating doctor → transcribes → splits into per-patient segments → matches templates → applies formatting → inserts images → assembles `.docx`
4. Transcriptionist opens a review screen with audio sync, transcript, document preview, QA flags
5. They correct anything that's wrong (typically minor)
6. They approve and download the final document(s)

---

## 2. Recommended AI Approach

### Model Choices and Rationale

| Layer | Recommendation | Why |
|---|---|---|
| **Denoising** | DeepFilterNet 3 | Open source, real-time on CPU, handles non-stationary clinical noise (typing, paper, distant speech). Doesn't introduce ASR-hostile artifacts like spectral subtraction does. |
| **VAD** | Silero VAD | De facto standard, ~1ms/sec audio, robust on quiet speech |
| **Diarization** | Pyannote 3.1 | SOTA open-source. Built-in overlap detection. ECAPA-TDNN embeddings reusable for biometric matching. |
| **Source separation** *(only when overlap detected)* | SpeechBrain Sepformer | Best quality; expensive — invoke selectively |
| **Speech-to-text** | faster-whisper (large-v3) self-hosted; AssemblyAI as fallback/alternative | Whisper-large-v3 has the best general-domain medical accuracy among open models. Self-hosted = controlled cost + PHI doesn't leave your infra. AssemblyAI Universal-2 is the strongest managed alternative with native medical vocabulary boosting. |
| **Annotation / structuring** | Claude Sonnet | Best at strict instruction-following + structured JSON output, which is the entire job here |
| **Vision (image description)** | Claude Sonnet vision | Same model, same API, multimodal — simplifies infra |
| **Embeddings (templates, dictations)** | OpenAI text-embedding-3-large | High quality, cheap, large context. Voyage-3 is a strong alternative. |
| **Voice biometrics** | WeSpeaker / ECAPA-TDNN (already in Pyannote) | Reuse the same embeddings emitted by diarization — no extra infra |
| **Boundary detection LLM signal** | Claude Haiku / GPT-4o-mini | Cheap, fast, sufficient for the constrained classification task |

### RAG: Yes, but Narrowly

RAG is used for **template selection only**, not for transcription content. The vector DB stores:
- Template embeddings (text content of each template + clinic metadata)
- Past `(dictation_opening, chosen_template_id)` pairs — system learns clinic conventions
- Doctor voice embeddings — for primary speaker identification

It does **not** store medical knowledge or clinical guidelines. The transcription must be verbatim — RAG-augmented "improvement" of medical content is dangerous.

### Agents: One, Used Surgically

Only **one agent** in the system: the **QA Agent** that runs after document assembly. It has tools to read the document, the transcript, and the audio, and produces flags like "section IMPRESSION dictated but not present in document." Pure pipeline elsewhere — agents introduce non-determinism that's wrong for the rest of the workflow.

### Fine-tuning vs Prompt Engineering

**Recommendation: prompt engineering + RAG only, for v1 and v2.** Fine-tuning is a v3+ optimization once you have:
- 10K+ corrected transcripts per specialty
- Per-doctor profiles with stable patterns
- Whisper word-error-rate ceiling actually hit

What to fine-tune *eventually*, in priority order:
1. Whisper on per-doctor speech samples (massive accuracy win for stable doctor pool)
2. A small classifier for formatting-instruction extraction (faster + cheaper than LLM)
3. Embedding model on (dictation, correct-template) pairs

### Auxiliary Models Needed

| Task | Approach |
|---|---|
| Template selection | Hybrid: deterministic match (clinic+patient+procedure) → semantic retrieval → confidence gate |
| Formatting instruction extraction | LLM with strict JSON schema validation |
| Speaker separation | Pyannote diarization + WeSpeaker biometric matching |
| Image-to-text mapping | Vision model produces structured image descriptions; LLM matches dictation references to images |
| Patient boundary detection | Hybrid: lexical regex + acoustic pause detection + LLM semantic check, ensemble-scored |
| Report structuring | LLM annotation pass producing structured JSON; deterministic Apache POI assembly |

---

## 3. Data Requirements

### Training Data

For v1: **none**. You're not training models from scratch. You'll need data for:
- Prompt engineering iteration (~50 representative examples)
- Eval harness (~200 audio + gold-standard documents)
- Custom Whisper vocabulary boost list (~500 medical terms per specialty — easily sourced from RxNorm + ICD-10)

### Inference-Time Data (Per Job)

- Audio file (.wav, .mp3, .m4a) — typically 1–60 minutes
- One or more Word templates (.docx)
- Image set (PNG/JPEG, optionally numbered)
- Optional metadata: clinic ID, expected patients (worklist), expected doctor

### Labeled Data Needed (For Eval, Not Training)

| Task | What you need | How much for MVP |
|---|---|---|
| Template selection | (audio_or_transcript, correct_template_id) pairs | 50–100 |
| Formatting extraction | (transcript_segment, expected_formatting_JSON) pairs | 100–200 |
| Speaker ID / diarization | Audio with manually labeled speaker turns | 20–50 recordings |
| Image mapping | (transcript_with_image_refs, correct_image_id_per_ref) | 50 examples |
| Report structuring | (raw_transcript, gold_standard_docx) pairs | 100–200 |
| Patient boundary detection | Multi-patient audio with marked boundaries | 30–50 recordings |

**Total realistic labeling effort for MVP eval:** ~40–60 hours, ideally with your mother as the gold-standard labeler.

### Data Collection, Cleaning, Storage

- **Source**: synthetic dictations (you record them based on real workflow patterns) + de-identified samples your mother has worked on (with explicit consent + PHI removed)
- **Cleaning**: strip names, MRNs, DOBs from any real data; replace with synthetic identifiers; verify with a PHI scrubber (Microsoft Presidio works well)
- **Labeling tool**: build a simple internal React tool — show audio + expected output, let labeler mark boundaries / corrections
- **Storage**: encrypted MinIO bucket separate from production; access logged

### Privacy, Security, Compliance

| Concern | Mitigation |
|---|---|
| HIPAA (US doctors → India) | BAA-compliant LLM provider (Anthropic offers BAA, OpenAI via Azure); encrypted at rest (AES-256) and in transit (TLS 1.3); PHI-aware audit logs; data residency commitments per customer |
| DPDP Act (India) | Consent capture; data deletion APIs; processing record |
| Doctor voice biometrics | Treated as biometric data — explicit enrollment consent, separate encryption keys |
| Cross-border data flow | Customer-configurable: process in US region for US clinics, India region for India workflows |
| LLM data retention | Use providers' zero-retention APIs (Anthropic and OpenAI both offer this for enterprise) |

---

## 4. System Architecture

### High-Level Architecture

```mermaid
flowchart TB
    UI["React + TS Workspace<br/>Upload · Review · Export"]
    GW["Spring Cloud Gateway<br/>Auth · Rate · Audit"]
    
    UI --> GW
    
    GW --> JOB[Job Service]
    GW --> TPL[Template Service]
    GW --> IMG[Image Service]
    GW --> DOC[Document Assembler]
    GW --> QA[QA Agent Service]
    
    JOB -->|Kafka| AP[Audio Pipeline Orchestrator]
    
    AP -->|gRPC| W1[Denoise Worker<br/>DeepFilterNet]
    AP -->|gRPC| W2[VAD Worker<br/>Silero]
    AP -->|gRPC| W3[Diarize Worker<br/>Pyannote]
    AP -->|gRPC| W4[Separate Worker<br/>Sepformer]
    AP -->|gRPC| W5[ASR Worker<br/>Whisper-large-v3]
    
    AP -->|Kafka| DA[Document AI Workers]
    DA --> A1[Annotation<br/>Claude]
    DA --> A2[Vision<br/>Claude]
    DA --> A3[Boundary Detect<br/>Claude]
    
    JOB --> PG[(PostgreSQL)]
    TPL --> QD[(Qdrant)]
    JOB --> S3[(MinIO/S3<br/>encrypted)]
    JOB --> RD[(Redis)]
    
    DOC --> S3
    QA -->|reads| S3
```

### Module Breakdown

| Service | Responsibility | Why separate |
|---|---|---|
| **Gateway** | Auth, rate limiting, request audit | Single trust boundary |
| **Job Service** | Job lifecycle, state machine, Kafka orchestration | Central coordinator |
| **Audio Pipeline Orchestrator** | Sequences audio AI workers, handles retries | Audio pipeline is complex enough to warrant its own service |
| **Template Service** | Template CRUD, embedding, retrieval | Reused across jobs |
| **Image Service** | Image storage, vision analysis, reference matching | Reusable, stateless |
| **Document Assembler** | Apache POI-based `.docx` generation | Pure deterministic logic, no AI |
| **QA Agent Service** | Post-assembly review with tool use | Async, slow, isolated |
| **Audio AI Workers** (Python) | DeepFilterNet, Pyannote, Whisper, etc. | ML stack is Python-native; gRPC-served |
| **Document AI Workers** | Claude calls for annotation, vision, boundary | Java-side, Spring AI |

### Monolith vs Microservices for MVP

**Recommendation: modular monolith for MVP, with one Python sidecar.**

- Single Spring Boot app with clear module boundaries (`com.transcribemd.{job, template, image, document, qa}`)
- One Python service exposing all audio AI via FastAPI (gRPC overhead not worth it at MVP scale)
- Migrate to true microservices in v2 once load patterns reveal hot spots

Reason: solo developer + 3-week timeline. Microservices add deployment, observability, and testing complexity that buys nothing until you're scaling beyond one server.

### Data Flow (Step-by-Step)

```mermaid
sequenceDiagram
    participant U as User
    participant API as Spring API
    participant K as Kafka
    participant PY as Python Workers
    participant CL as Claude
    participant POI as POI Assembler
    participant S3 as MinIO

    U->>API: Upload audio + templates + images
    API->>S3: Store files (encrypted)
    API->>API: Create Job (status=UPLOADED)
    API->>K: emit audio.process

    K->>PY: denoise + VAD + diarize + (separate) + ASR
    PY->>S3: store intermediate artifacts
    PY->>API: callback with transcript + diarization JSON
    API->>API: Job (status=TRANSCRIBED)

    API->>CL: boundary detection prompt
    CL->>API: candidate boundaries
    API->>API: Job (status=SEGMENTED)

    loop For each patient segment
        API->>CL: annotation pass (formatting JSON)
        API->>CL: vision pass (per image)
        API->>API: template selection
        API->>POI: assemble .docx
        POI->>S3: store output .docx
        API->>CL: QA agent review
    end

    API->>U: Notify ready for review (WebSocket/SSE)
    U->>API: GET /jobs/{id}
    API->>U: transcripts + docs + QA flags
    U->>API: corrections + approve
    U->>API: GET /jobs/{id}/docs/{patient_id}/download
```

### Async Processing

- **Kafka topics**: `job.audio.process`, `job.boundary.detect`, `job.assemble`, `job.qa.review`
- **Why async**: ASR alone takes 30s–3min; full pipeline 2–10min. Sync would tie up HTTP connections.
- **Retry strategy**: exponential backoff with dead-letter topics. Manual reprocess endpoint for stuck jobs.
- **Status delivery**: SSE channel from API → React for real-time job state updates (cheaper than WebSocket, sufficient for one-way push)

### Caching

- Redis for: job state, template embeddings (avoid re-embedding on every retrieval), Whisper model warm cache, doctor voice embeddings
- Eviction: LRU, 24h TTL on transient; doctor profiles never expire

---

## 5. Tech Stack Recommendation

| Layer | Choice | Why |
|---|---|---|
| **Frontend** | React 18 + TypeScript, Vite, TanStack Query, shadcn/ui + Tailwind, WaveSurfer.js, docx-preview, react-pdf | Modern, fast, your learning track. WaveSurfer is essential for audio-synced UI. |
| **Backend** | Spring Boot 3.2+, Spring AI, Spring Security (OAuth2/JWT), Spring Cloud Gateway, Spring Kafka | Your strength. Spring AI makes LLM integration idiomatic. |
| **Document generation** | Apache POI 5.x (XWPF) | The only mature library for programmatic .docx with full formatting fidelity |
| **Python workers** | FastAPI, faster-whisper, pyannote.audio, deepfilternet, silero-vad, speechbrain, gRPC (later) | Industry standard for ML serving |
| **AI APIs** | Claude Sonnet (primary), Claude Haiku (cheap classification), OpenAI text-embedding-3-large | Best instruction-following + cost balance |
| **Vector DB** | Qdrant (self-hosted, MIT) | Best self-hosted vector DB; Pinecone if you want managed |
| **Relational DB** | PostgreSQL 16 + Flyway migrations + HikariCP | Standard. JSONB columns for flexible metadata. |
| **Object storage** | MinIO (dev/self-hosted) → S3 (production) | S3-compatible API; portable |
| **Message broker** | Apache Kafka 3.x (or Redpanda for ops simplicity) | Persistence + replay critical for audit trail |
| **Cache** | Redis 7.x | Standard |
| **Authentication** | Keycloak (self-hosted) or Auth0 (managed) | OIDC standard, RBAC support |
| **OCR (if scanned reports come in)** | Tesseract 5 + LLM cleanup pass | Cheap and good enough |
| **Deployment** | Docker → Docker Compose (dev) → Kubernetes (prod), Helm charts, ArgoCD for GitOps | Industry standard |
| **Cloud** | AWS (preferred) or GCP. Use S3 + EKS + RDS + MSK. | Best HIPAA story, mature managed services |
| **GPU hosting** | EKS GPU node pool (g5.xlarge — A10G) for Whisper-large; spot instances for QA agent batch | Whisper-large needs ~10GB VRAM |
| **Monitoring** | OpenTelemetry → Grafana + Prometheus + Loki + Tempo | Open source, vendor-neutral |
| **Error tracking** | Sentry | Standard |
| **CI/CD** | GitHub Actions, Trivy (image scan), SonarQube | Standard |
| **Secrets** | AWS Secrets Manager + KMS | Standard |
| **Background jobs** | Spring Scheduler + Kafka consumers | No need for Quartz |

---

## 6. Database Design

### Entities

```mermaid
erDiagram
    USER ||--o{ JOB : creates
    USER ||--o{ TEMPLATE : owns
    CLINIC ||--o{ TEMPLATE : has
    CLINIC ||--o{ DOCTOR : employs
    DOCTOR ||--o{ JOB : dictates
    DOCTOR ||--|| DOCTOR_VOICE : has
    JOB ||--o{ JOB_ARTIFACT : produces
    JOB ||--o{ PATIENT_SEGMENT : splits_into
    PATIENT_SEGMENT ||--|| GENERATED_DOCUMENT : produces
    PATIENT_SEGMENT }o--|| TEMPLATE : uses
    PATIENT_SEGMENT ||--o{ QA_FLAG : has
    JOB ||--o{ AUDIT_LOG : logs
    GENERATED_DOCUMENT ||--o{ IMAGE_PLACEMENT : contains
    IMAGE ||--o{ IMAGE_PLACEMENT : referenced_in
    JOB ||--o{ IMAGE : has
```

### Pseudo-Schema (Postgres)

```sql
-- Users & Auth
CREATE TABLE users (
    id UUID PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    role VARCHAR(50) NOT NULL,  -- TRANSCRIPTIONIST, REVIEWER, ADMIN
    organization_id UUID,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE clinics (
    id UUID PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    address TEXT,
    metadata JSONB,
    organization_id UUID NOT NULL,
    INDEX idx_clinic_org (organization_id)
);

CREATE TABLE doctors (
    id UUID PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    clinic_id UUID REFERENCES clinics(id),
    specialty VARCHAR(100),
    enrollment_status VARCHAR(50),  -- ENROLLED, PENDING, NONE
    INDEX idx_doctor_clinic (clinic_id)
);

CREATE TABLE doctor_voice_profiles (
    doctor_id UUID PRIMARY KEY REFERENCES doctors(id),
    embedding VECTOR(192),  -- via pgvector OR store ID pointing to Qdrant
    sample_count INT DEFAULT 0,
    last_updated TIMESTAMPTZ
);

-- Templates
CREATE TABLE templates (
    id UUID PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    clinic_id UUID REFERENCES clinics(id),
    procedure_type VARCHAR(100),  -- 'CHEST_XRAY', 'MRI_BRAIN', etc.
    docx_path VARCHAR(500) NOT NULL,  -- MinIO key
    placeholder_schema JSONB,  -- which {{TAGS}} the template expects
    embedding_id VARCHAR(100),  -- pointer to Qdrant
    version INT DEFAULT 1,
    active BOOLEAN DEFAULT TRUE,
    INDEX idx_template_clinic_proc (clinic_id, procedure_type)
);

-- Jobs
CREATE TABLE jobs (
    id UUID PRIMARY KEY,
    user_id UUID REFERENCES users(id),
    status VARCHAR(50) NOT NULL,  -- UPLOADED, DENOISED, DIARIZED, TRANSCRIBED, SEGMENTED, ASSEMBLED, QA_DONE, REVIEWED, EXPORTED, FAILED
    audio_original_key VARCHAR(500) NOT NULL,
    audio_denoised_key VARCHAR(500),
    duration_seconds NUMERIC,
    upload_meta JSONB,  -- expected clinic, doctor, worklist
    error_details TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ,
    INDEX idx_job_user_status (user_id, status),
    INDEX idx_job_created (created_at DESC)
);

CREATE TABLE job_artifacts (
    id UUID PRIMARY KEY,
    job_id UUID REFERENCES jobs(id) ON DELETE CASCADE,
    artifact_type VARCHAR(50),  -- DENOISED_AUDIO, DIARIZATION_JSON, RAW_TRANSCRIPT, ANNOTATED_TRANSCRIPT
    storage_key VARCHAR(500),
    metadata JSONB,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Patient segments (multi-patient split)
CREATE TABLE patient_segments (
    id UUID PRIMARY KEY,
    job_id UUID REFERENCES jobs(id) ON DELETE CASCADE,
    sequence_index INT NOT NULL,
    audio_start_sec NUMERIC,
    audio_end_sec NUMERIC,
    extracted_patient_name VARCHAR(255),
    extracted_patient_mrn VARCHAR(100),
    extracted_dob DATE,
    template_id UUID REFERENCES templates(id),
    template_match_confidence NUMERIC,
    boundary_confidence NUMERIC,
    transcript TEXT,
    annotated_json JSONB,
    status VARCHAR(50),
    INDEX idx_segment_job (job_id)
);

-- Images
CREATE TABLE images (
    id UUID PRIMARY KEY,
    job_id UUID REFERENCES jobs(id) ON DELETE CASCADE,
    storage_key VARCHAR(500) NOT NULL,
    sequence_number INT,  -- "image 1, 2, 3" as labeled by user
    vision_description JSONB,  -- output of vision model
    INDEX idx_image_job (job_id)
);

CREATE TABLE image_placements (
    id UUID PRIMARY KEY,
    document_id UUID,
    image_id UUID REFERENCES images(id),
    paragraph_index INT,
    caption TEXT,
    anchor_text TEXT  -- the dictation phrase that triggered placement
);

-- Generated documents
CREATE TABLE generated_documents (
    id UUID PRIMARY KEY,
    patient_segment_id UUID REFERENCES patient_segments(id),
    docx_key VARCHAR(500) NOT NULL,
    pdf_preview_key VARCHAR(500),
    version INT DEFAULT 1,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- QA flags
CREATE TABLE qa_flags (
    id UUID PRIMARY KEY,
    patient_segment_id UUID REFERENCES patient_segments(id),
    severity VARCHAR(20),  -- INFO, WARNING, ERROR
    category VARCHAR(50),  -- MISSING_SECTION, IMAGE_NOT_PLACED, IDENTITY_MISMATCH
    message TEXT,
    resolved BOOLEAN DEFAULT FALSE,
    INDEX idx_flag_segment (patient_segment_id)
);

-- Audit log (immutable, hash-chained)
CREATE TABLE audit_log (
    id BIGSERIAL PRIMARY KEY,
    job_id UUID,
    actor_id UUID,
    event_type VARCHAR(50),
    event_payload JSONB,
    previous_hash VARCHAR(64),
    current_hash VARCHAR(64),
    created_at TIMESTAMPTZ DEFAULT NOW(),
    INDEX idx_audit_job_time (job_id, created_at)
);
```

### ORM Strategy

- **Spring Data JPA** with Hibernate for transactional entities
- **JPA Native Queries** or **jOOQ** for complex reads (segment lists with joins)
- **Flyway** for schema migrations — every change versioned
- **Avoid** `@OneToMany` lazy fetch traps — use explicit DTO projections

### Storage Layout (MinIO/S3)

```
s3://transcribemd/
  jobs/{job_id}/
    audio/original.wav
    audio/denoised.wav
    audio/speakers/spk_00.wav  (after diarization)
    transcripts/raw.json
    transcripts/annotated.json
    images/{image_id}.png
    output/segment_{idx}.docx
    output/segment_{idx}.pdf
  templates/{clinic_id}/{template_id}/v{n}.docx
```

### Indexing Strategy

- All FK columns indexed
- Composite index on `(user_id, status, created_at DESC)` — main dashboard query
- GIN index on JSONB columns used for filtering (`upload_meta`, `vision_description`)
- Partial index on `jobs WHERE status NOT IN ('EXPORTED', 'FAILED')` for active queue

---

## 7. API Design

REST throughout. GraphQL adds complexity that doesn't pay off for this app's read patterns.

### Core Endpoints

```
# Auth (handled by Keycloak; backend just validates JWT)
POST   /api/v1/auth/login
POST   /api/v1/auth/refresh

# Jobs
POST   /api/v1/jobs                     -- create job, multipart: audio + images + meta
GET    /api/v1/jobs                     -- list with filter/pagination
GET    /api/v1/jobs/{id}                -- detail with all segments
GET    /api/v1/jobs/{id}/status         -- light poll endpoint
GET    /api/v1/jobs/{id}/events         -- SSE stream of state changes
POST   /api/v1/jobs/{id}/reprocess      -- retry failed pipeline
DELETE /api/v1/jobs/{id}                -- soft delete with retention rules

# Patient segments (within a job)
GET    /api/v1/jobs/{id}/segments
PATCH  /api/v1/segments/{id}            -- update boundaries, template, transcript
POST   /api/v1/segments/{id}/regenerate -- re-run document assembly

# Documents
GET    /api/v1/segments/{id}/document            -- metadata
GET    /api/v1/segments/{id}/document/download   -- .docx stream
GET    /api/v1/segments/{id}/document/preview    -- HTML preview
POST   /api/v1/segments/{id}/document/approve

# Templates
POST   /api/v1/templates                -- upload .docx
GET    /api/v1/templates
GET    /api/v1/templates/{id}
PATCH  /api/v1/templates/{id}
DELETE /api/v1/templates/{id}
POST   /api/v1/templates/{id}/embed     -- re-embed after edits

# Images
POST   /api/v1/jobs/{id}/images         -- upload images
GET    /api/v1/images/{id}
DELETE /api/v1/images/{id}

# Doctors / voice enrollment
POST   /api/v1/doctors/{id}/enroll      -- upload reference samples
GET    /api/v1/doctors/{id}/voice-profile

# QA flags
GET    /api/v1/segments/{id}/flags
PATCH  /api/v1/flags/{id}/resolve

# Admin
GET    /api/v1/admin/clinics
POST   /api/v1/admin/clinics
GET    /api/v1/admin/users
GET    /api/v1/admin/audit-log
```

### Sample Request/Response

**Create Job**
```json
POST /api/v1/jobs
Content-Type: multipart/form-data

{
  "audio": <file>,
  "images": [<file>, <file>],
  "meta": {
    "clinic_id": "uuid",
    "expected_doctor_id": "uuid",
    "expected_patients": [{ "name": "John Smith", "mrn": "12345" }]
  }
}

→ 202 Accepted
{
  "job_id": "uuid",
  "status": "UPLOADED",
  "estimated_completion_seconds": 240,
  "events_url": "/api/v1/jobs/uuid/events"
}
```

**Get Job Detail**
```json
GET /api/v1/jobs/{id}

{
  "id": "uuid",
  "status": "REVIEWED",
  "duration_seconds": 720,
  "segments": [
    {
      "id": "uuid",
      "sequence_index": 0,
      "audio_start_sec": 0,
      "audio_end_sec": 240,
      "extracted_patient": { "name": "John Smith", "mrn": "12345" },
      "template": { "id": "uuid", "name": "Chest X-Ray Report v2", "match_confidence": 0.94 },
      "boundary_confidence": 0.91,
      "transcript_url": "...",
      "document": { "id": "uuid", "preview_url": "...", "download_url": "..." },
      "flags": [
        { "severity": "WARNING", "category": "MISSING_SECTION", "message": "IMPRESSION dictated but only one of two items captured" }
      ]
    }
  ]
}
```

### Error Handling

- Standard problem+JSON format ([RFC 7807](https://datatracker.ietf.org/doc/html/rfc7807))
- Idempotency keys on `POST /jobs` (header `Idempotency-Key`)
- Retry policy: HTTP 5xx auto-retry from frontend with backoff; pipeline failures auto-retry once before marking FAILED
- Stuck-job recovery: cron sweeps jobs in non-terminal state for >30min, requeues them

---

## 8. UI/UX Design

### User Journey

```mermaid
flowchart LR
    A[Login] --> B[Dashboard: Job Queue]
    B --> C[New Job: Upload]
    C --> D[Job Processing: Live Status]
    D --> E[Review: Segment Browser]
    E --> F[Per-Segment Review]
    F --> G[Approve & Export]
    B --> H[Templates Mgmt]
    B --> I[Doctors / Voice Enroll]
    B --> J[Admin Settings]
```

### Screens (Wireframe-Level Description)

#### 1. Login Screen
- Centered card, organization logo top
- Email + password fields (or SSO button)
- "Forgot password" link
- Below: small "Powered by TranscribeMD" tagline

#### 2. Dashboard (Job Queue)
- Top bar: org logo, search, notifications, avatar menu
- Left sidebar: Jobs (active count), Templates, Doctors, Settings
- Main: filterable job table
  - Columns: Job ID, Created, Doctor, Clinic, # Patients, Status (pill), Duration, Actions
  - Status pills color-coded (UPLOADED gray, PROCESSING blue, READY_FOR_REVIEW amber, EXPORTED green, FAILED red)
  - Top-right: "+ New Job" CTA button
- Empty state: large "Upload your first job" with illustration

#### 3. Upload Screen (New Job)
Three-step wizard:
- **Step 1 — Audio**: drag-drop zone, file size shown, audio player preview, duration shown
- **Step 2 — Images**: drag-drop multiple, thumbnails with editable sequence numbers, "Image 1", "Image 2"... (renumber by drag)
- **Step 3 — Context (optional)**: clinic dropdown, expected doctor dropdown, expected patients (add multiple), submit
- Progress strip at top showing the 3 steps
- Submit → redirect to processing screen

#### 4. Job Processing Screen (Live Status)
- Header: job ID, "Processing... ETA 3m 12s"
- Vertical timeline of pipeline stages with checkmarks/spinners:
  - Audio uploaded ✓
  - Noise reduction ✓
  - Speaker identification (in progress)
  - Transcription
  - Patient segmentation
  - Document assembly
  - Quality review
- Live log panel (collapsible) — shows technical stage events
- "Cancel" + "Notify me when done" options

#### 5. Job Review — Segment Browser
- Header: job summary, "X of Y segments reviewed"
- Left rail: list of patient segments (cards)
  - Each card: patient name (extracted), template name, confidence score, status (NEEDS_REVIEW / APPROVED), QA flag count
- Main: empty state "Select a segment" or selected segment view (next screen)

#### 6. Per-Segment Review Screen (the workhorse)
Three-pane layout:

**Left pane — Audio + Transcript** (40%)
- WaveSurfer audio waveform with regions marked for current segment
- Playback controls + speed adjustment + 5s skip back/forward
- Below: synchronized transcript (auto-scrolling with playback)
- Click a word in transcript → audio jumps to that timestamp
- Edit-in-place: click word to correct
- Visual diff highlighting: words system flagged as low-confidence underlined yellow

**Middle pane — Document Preview** (40%)
- Live `.docx` rendering via docx-preview
- Annotations overlay: hover a paragraph → see which transcript section produced it
- Image placements visible inline
- "Re-generate" button if user changes upstream

**Right pane — Controls + Flags** (20%)
- Template indicator: shown template + confidence + "Change template" dropdown
- Patient identity: extracted name/MRN/DOB with "Edit" + "Match worklist" buttons
- QA flags list: each flag shows severity, message, "Resolve" button, "Jump to location"
- Image gallery: thumbnails, drag-to-reorder placement, "Insert here" on document hover
- Bottom: "Approve segment" CTA, "Skip" (mark for second review), "Reject + reprocess"

**Keyboard shortcuts** (essential for productivity):
- `Space` — play/pause audio
- `J / K` — prev / next word
- `Shift+J / K` — prev / next segment boundary
- `B / U / Cmd+Shift+K` — toggle bold / underline / all-caps on selection
- `A` — approve segment
- `?` — shortcut cheatsheet overlay

#### 7. Final Report Preview Screen
- Full-page document preview, zoom controls
- Side panel: list of all patient documents in this job, click to switch
- Top: "Download .docx", "Download all (.zip)", "Email to..." (if integration enabled)
- Print button

#### 8. Templates Management
- List view: thumbnails, clinic, procedure, version, last used
- Upload new template: drop `.docx` → preview → assign clinic + procedure type → save
- Each template has "Edit placeholders" view (visual mapping of `{{FINDINGS}}` etc. to dictation sections)

#### 9. Doctors / Voice Enrollment
- List of doctors per clinic
- Per doctor: enrollment status, sample count, "Add reference sample" (upload 30s of clean speech)
- Voice match testing: upload an audio, see which enrolled doctor it matches

#### 10. Admin / Configuration
- Org settings: name, billing, retention policies, data residency
- User management: invite, role assignment, disable
- Audit log viewer: filterable, exportable
- Integration settings: webhook URLs, S3 export targets

### Usability Enhancements

- **Auto-save** every 10s on review screen — never lose work
- **Bulk approve** for segments with no QA flags and >0.95 confidence everywhere
- **Doctor/clinic memory** — system remembers last-used and pre-fills on upload
- **"Suggest correction"** — when transcriptionist edits a word, system asks "Apply this correction to similar instances?" (typo patterns)
- **Worklist integration** — paste expected patient list from CSV/clipboard

---

## 9. Document Generation

This is the technical heart of the system. Get this right and the rest is downstream value.

### The Two-Pass Architecture (Reiterated)

1. **AI pass** produces a structured intermediate representation (annotated transcript JSON)
2. **Apache POI pass** deterministically assembles `.docx` from that JSON + the template

No AI runs during document generation itself. This makes it deterministic, debuggable, and fast.

### Annotated Transcript Schema

```json
{
  "patient": { "name": "John Smith", "mrn": "12345", "dob": "1958-04-12" },
  "template_id": "chest_xray_clinic_a_v2",
  "sections": [
    {
      "heading": "TECHNIQUE",
      "heading_format": { "all_caps": true, "bold": true, "alignment": "left" },
      "body_format": { "alignment": "left", "font": "Times New Roman", "size": 12 },
      "paragraphs": [
        {
          "runs": [
            { "text": "PA and lateral views of the chest were obtained.", "format": {} }
          ]
        }
      ]
    },
    {
      "heading": "FINDINGS",
      "heading_format": { "all_caps": true, "bold": true, "alignment": "left" },
      "paragraphs": [
        {
          "runs": [
            { "text": "The cardiac silhouette ", "format": {} },
            { "text": "is mildly enlarged", "format": { "bold": true } },
            { "text": ".", "format": {} }
          ],
          "image_after": { "image_id": "img_2", "caption": "Cardiomegaly", "anchor_text": "arrow indicates" }
        }
      ]
    },
    {
      "heading": "IMPRESSION",
      "heading_format": { "all_caps": true, "bold": true, "underline": true },
      "list_style": "numbered",
      "items": [
        { "text": "Mild cardiomegaly." },
        { "text": "No acute pulmonary findings." }
      ]
    }
  ]
}
```

### Apache POI Assembly Algorithm

```
1. Open template .docx
2. Locate placeholder paragraphs ({{PATIENT_NAME}}, {{REPORT_BODY}})
3. Replace patient placeholders with extracted patient data
4. Find the {{REPORT_BODY}} anchor; insert content before it; remove anchor
5. For each section in JSON:
   a. Create paragraph for heading
   b. Apply heading_format (caps via String.toUpperCase + run formatting; bold/underline via run properties; alignment via paragraph properties)
   c. For each paragraph in body:
      - Create XWPFParagraph
      - For each run, create XWPFRun with format applied
      - If image_after present, insert image after this paragraph
6. For images: read from MinIO, embed via XWPFRun.addPicture(InputStream, format, name, width_emu, height_emu)
7. Save to output stream → MinIO
```

### Format Application Rules

| Instruction | POI implementation |
|---|---|
| ALL CAPS | `text.toUpperCase()` (don't use Word's caps style — fragile) |
| Bold | `run.setBold(true)` |
| Underline | `run.setUnderline(UnderlinePatterns.SINGLE)` |
| Italic | `run.setItalic(true)` |
| Font | `run.setFontFamily("Times New Roman")` |
| Size | `run.setFontSize(12)` |
| Alignment | `paragraph.setAlignment(ParagraphAlignment.LEFT)` |
| Heading | manual styling — don't rely on Word heading styles unless template defines them |
| Numbered list | XWPFNumbering API; or simpler: prefix text with "1. ", "2. " |
| Image | `run.addPicture()` with EMU dimensions (1 inch = 914400 EMU) |

### Template Preservation

Critical principle: **never construct documents from scratch**. Always start from the customer's `.docx` template, which contains:
- Letterhead (header section)
- Patient placeholders
- Footer with signature lines
- Page setup (margins, paper size)
- Predefined styles

The assembler **inserts content into placeholder positions**, leaving the template's styling untouched. This is the only way to guarantee output looks like the customer's existing reports.

### Image Insertion Specifics

- Read image bytes from MinIO
- Detect format (PNG/JPEG/TIFF) → choose POI picture type constant
- Default sizing: width = 4 inches (3657600 EMU), height proportional, capped at 5 inches
- Insert as inline image (anchored breaks layout)
- Caption added as italic paragraph below image
- Center-align the image paragraph

### Validation Pre-Export

Before finalizing, run automatic checks:
- All `{{PLACEHOLDERS}}` from template have been replaced (regex match must return zero)
- All `[IMAGE_REF]` tags from annotated transcript have been resolved
- Document opens without warnings (test by reading back with POI)
- Patient identity in document matches extracted patient

If any check fails, document is marked NEEDS_REVIEW, not READY.

---

## 10. Deployment and Hosting

### Cloud Choice: AWS (Primary Recommendation)

**Why AWS:**
- Best HIPAA story (BAA available, comprehensive controls)
- All services needed are managed: EKS, RDS, S3, MSK, ElastiCache, KMS
- GPU instance variety (g5 family) for Whisper/Pyannote
- Strong India region presence (ap-south-1) + US regions for cross-border workflows

**Alternative**: GCP if cost is the primary driver (cheaper egress, GKE Autopilot is excellent). Avoid Azure for this — DX is worse for ML serving.

### Deployment Topology

```
Production (EKS cluster)
├── Nodepool: general (m6i.xlarge, 3 nodes)
│   ├── Spring Boot services
│   ├── Frontend (S3 + CloudFront actually, not in cluster)
│   └── Python FastAPI (CPU workloads: VAD, embedding lookups)
├── Nodepool: gpu (g5.xlarge spot + g5.2xlarge on-demand)
│   ├── Whisper-large workers
│   ├── Pyannote workers
│   ├── DeepFilterNet workers
│   └── Sepformer workers (occasional)
├── Managed services
│   ├── RDS Postgres (multi-AZ, 30-day PITR)
│   ├── ElastiCache Redis
│   ├── MSK (Kafka) or self-host on small nodepool
│   └── S3 (encrypted with customer-managed KMS keys)
```

### Frontend Hosting

- Build artifact → S3 → CloudFront with WAF
- Versioned deploys; rollback by changing CloudFront origin

### CI/CD Pipeline

```
GitHub PR → Actions:
  1. Lint + unit tests + build
  2. Trivy security scan
  3. Build Docker images, push to ECR
  4. Helm chart bump
  5. ArgoCD detects, deploys to dev → integration tests → manual promote → prod
```

### Environments

| Env | Purpose | Data | Cost target |
|---|---|---|---|
| Local | Dev laptop | Synthetic only | $0 |
| Dev | Shared, ephemeral | Synthetic | $50/mo |
| Staging | Pre-prod, mirrors prod | De-identified copies | $300/mo |
| Prod | Live customers | Real PHI | Scale-dependent |

### Scaling Strategy

- Stateless Spring services: HPA on CPU + custom metric (Kafka consumer lag)
- GPU workers: HPA on Kafka queue depth — scale 0–10
- Postgres: read replicas for dashboard queries; main DB writes only
- S3: not a bottleneck
- Multi-tenancy: row-level security in Postgres + per-tenant S3 prefix; isolate noisy neighbors with QoS classes

### Security Hardening

- All traffic TLS 1.3 (CloudFront → ALB → ingress)
- Network policies restricting pod-to-pod traffic
- Secrets in Secrets Manager, mounted via External Secrets Operator
- KMS envelope encryption for PHI; per-org keys for enterprise tier
- VPC endpoints for S3 (no internet path for PHI)
- WAF rules: rate limit, OWASP top 10, custom rules for upload abuse
- Audit log shipped to immutable S3 bucket (Object Lock)
- Penetration test before first paying customer

---

## 11. Training and Improvement Strategy

### v1 Approach: Prompt Engineering + RAG Only

For 6+ months, ship without fine-tuning. Iterate on:

| Component | How to improve without training |
|---|---|
| Whisper accuracy | Custom vocabulary boost lists per specialty; per-doctor `initial_prompt` |
| Annotation quality | Few-shot examples in prompt; output schema validation + retry |
| Template selection | Better embeddings; per-clinic learned preferences via past-pair RAG |
| Boundary detection | Refine lexical patterns from observed false negatives |

### Feedback Loop

Every transcriptionist correction is gold. Capture them:
- Word-level diffs between AI output and approved final
- Template overrides ("system picked A, user changed to B")
- Boundary adjustments
- QA flag dispositions (resolved as: real issue / false alarm)

Stored in `corrections` table. Reviewed weekly:
- High-frequency word errors → add to vocabulary boost
- Template selection errors → add to past-pair training set in Qdrant
- Format extraction errors → improve prompt examples

### v2: Targeted Fine-Tuning

Once you have:
- 5K+ corrected transcripts → fine-tune Whisper on top per-doctor (huge accuracy lift, ~30% WER reduction in domain)
- 1K+ template selections → fine-tune embedding model on (dictation_opening, template_id) pairs
- Domain-specific extraction patterns stable → train a small classifier (DistilBERT) for formatting instructions, replacing the LLM call (10x cheaper, 10x faster)

### Production Quality Monitoring

Metrics dashboard:
- Word error rate (vs human-corrected gold) — sampled 10% of jobs daily
- Template selection accuracy
- Boundary precision/recall
- QA flag resolution rate (real issues / total flags)
- Time-to-approve (proxy for system quality — high quality = low correction time)
- LLM cost per job
- Pipeline stage failure rates

Alerts when any metric drifts >2 std dev from baseline.

---

## 12. User Guide

### For the Transcriptionist

**Step 1 — Receive a job**
You'll see a new entry in your dashboard when a job is assigned. Click "New Job" to upload, or "Open" if it's already been uploaded.

**Step 2 — Upload (if needed)**
- Drag your audio file into the upload area
- Drag your image set; verify the numbering matches what the doctor referenced (rename if needed)
- Optionally select the clinic and expected doctor — this speeds processing
- Click "Submit"

**Step 3 — Wait for processing**
You'll see live progress. Most jobs complete in 2–5 minutes. You'll get a notification (and an email if enabled) when ready.

**Step 4 — Review**
Open the job. You'll see a list of patients on the left (the system splits multi-patient recordings automatically). Click each one to review.

For each patient:
- **Listen and verify** — use the audio player; click any word in the transcript to jump to that moment
- **Check the template** — top-right shows which template was used; change if wrong
- **Review the document** — the live preview shows the final Word output
- **Resolve QA flags** — the right panel lists anything the system flagged. Click each to see what's wrong and fix it.
- **Check images** — verify images are at the right positions; drag to reorder if needed
- **Approve** — when you're satisfied, click "Approve segment"

**Step 5 — Export**
Once all segments are approved:
- Click "Download" for individual reports, or "Download all" for a zip
- Or use the email/integration option if your org has it set up

### Tips for Speed

- Learn the keyboard shortcuts (press `?` anywhere to see them)
- Use bulk-approve on segments with no flags
- Enroll voices for your most frequent doctors — accuracy goes up dramatically

### What to Do If Something's Wrong

- **Audio is missing or wrong**: open the job, click "Reprocess" with corrected files
- **Template doesn't exist**: ask your admin to upload it; jobs needing it will be flagged AWAITING_TEMPLATE
- **System keeps failing**: check the error message; common causes are corrupted audio (re-export from source) or missing required template

---

## 13. MVP Plan

**Hard rule**: 2–3 weeks, solo, working software at the end. Cut everything that's not on the critical path.

### What to Build (MVP Scope)

| Week | Focus | Deliverable |
|---|---|---|
| **Week 1** | Foundation + simple audio path | Upload audio + template + images → Whisper transcribes → see transcript |
| **Week 2** | Document generation core | Annotation pass + Apache POI assembler for ONE template type → downloadable .docx |
| **Week 3** | Multi-patient + review UI | Lexical-only boundary detection + segment review screen + approval flow |

### Detailed Week-by-Week

**Week 1**
- Spring Boot monolith scaffolding, Postgres, MinIO, basic auth (single user)
- React app with upload form + job list
- Python FastAPI sidecar with faster-whisper
- End-to-end: audio uploads → Whisper runs → transcript displayed
- One template type loaded manually

**Week 2**
- Annotation prompt for Claude Sonnet with strict JSON schema
- Apache POI assembler (this is where you'll spend the most hours)
- Image vision call + simple `[IMAGE_REF]` substitution
- Output `.docx` downloadable
- Validation: round-trip a real dictation, output matches template

**Week 3**
- Lexical boundary detection (regex + keyword)
- Segment list UI + per-segment review screen with audio sync
- Edit-and-approve flow
- Demo + your mother's evaluation

### What to Ruthlessly Skip

❌ Microservices · Kafka · gRPC
❌ DeepFilterNet, Pyannote, source separation, voice biometrics
❌ Acoustic + LLM boundary signals (lexical-only is enough)
❌ QA Agent
❌ Multi-tenant, billing, RBAC beyond basic
❌ Multiple specialties / template types
❌ HIPAA-grade security polish (synthetic data only)
❌ Custom medical vocabulary
❌ Real-time / streaming transcription
❌ Mobile UI
❌ Doctors / clinics admin screens beyond manual DB seeding

### Success Criteria

A real synthetic dictation containing 3 patients, mostly clean audio, single speaker, with formatting commands → 3 separate `.docx` files, ~85% formatting correct, ~95% content correct, boundaries within ±2s of ground truth, approved by your mother as "I'd accept this as a draft."

---

## 14. Enhancements and Future Roadmap

### Quarter 1 Post-MVP (Audio Intelligence)

- DeepFilterNet integration
- Pyannote diarization
- Primary speaker identification (linguistic + SNR signals)
- Acoustic + LLM signals for boundary detection (full hybrid scoring)
- Custom medical vocabulary per specialty

### Quarter 2 (Trust + Scale)

- QA Agent (full implementation)
- Doctor voice enrollment + biometric primary-speaker ID
- Per-doctor profiles (vocabulary, format preferences)
- HIPAA-grade encryption + BAA setup
- Multi-tenancy
- Worklist integration (paste CSV, fetch from EHR if customer has API)

### Quarter 3 (Specialty Depth)

- Radiology specialty pack: image-driven findings extraction
- Pathology specialty pack
- Real-time / streaming mode for direct doctor dictation
- Mobile app for doctors

### Quarter 4 (Platform)

- Open the document-assembly engine as an API for other healthcare apps
- Marketplace of templates
- White-label for transcription company customers
- US market entry through partnerships

### Long-Term (Year 2+)

- Fine-tuned Whisper per customer
- Fine-tuned embeddings for template selection
- Distilled formatting classifier replacing LLM calls
- Computer-vision findings extraction direct from images (bypassing dictation for images)

### Commercial Evolution

- **Tier 1**: Per-seat SaaS for transcription companies — ₹1500/seat/month
- **Tier 2**: Per-document for hospitals — ₹20–50/report
- **Tier 3**: Enterprise on-prem with white-label for hospital chains
- **Tier 4**: API platform for third-party developers

---

## 15. Risks and Limitations

| Risk | Impact | Mitigation |
|---|---|---|
| **Whisper hallucinations** | Wrong content in clinical record | Confidence-based filtering; human review mandatory; audit trail |
| **Cross-patient contamination** | Patient A's findings in patient B's report | Hard requirement: human reviews every boundary; identity cross-checked against worklist; never silent merge |
| **Template fidelity drift** | Output doesn't match clinic's expected look | Always start from customer template; never construct from scratch; validation checks |
| **Drug name accuracy** | Incorrect medication = patient safety issue | RxNorm post-pass; flag unknowns; human review |
| **HIPAA breach** | Regulatory action, customer loss | BAA-compliant providers, encrypted PHI, no LLM data retention, audit logs, principle of least privilege |
| **Multi-speaker confusion** | Wrong speaker treated as primary | Voice biometric enrollment; multi-signal primary speaker ID; human-in-loop for confidence < threshold |
| **Doctor accent / mumbling** | High WER for some doctors | Per-doctor profile + custom vocabulary; option to fall back to managed STT (AssemblyAI) per-doctor |
| **Audio quality (recording bitrate, codec)** | Pipeline fails or low quality | Pre-flight check rejects unsupported formats with clear error; recommended recording settings in onboarding |
| **Image-text mismatch** | Wrong image inserted | Vision-extracted descriptions cross-referenced with dictation references before placement |
| **LLM downtime / cost spikes** | Service outage | Multi-provider fallback (Anthropic + OpenAI via Azure); circuit breakers; cached responses where appropriate |
| **Solo developer burnout** | Project stalls | Strict MVP scope; weekly progress checkpoints with mother as user; ship vertical slices |
| **Compliance complexity in Year 2** | Sales blocked on enterprise deals | Start documentation early (SOC 2 readiness); work with a compliance consultant when ARR > $200K |

### Building Trust

- Every output is a draft, not a final
- Every AI decision is auditable (transcript → annotation → assembly all logged)
- Confidence scores visible in UI — transcriptionist always knows what to scrutinize
- Versioned outputs — never lose previous versions
- Easy "report a problem" flow that creates a labeled training example

---

## 16. Final Deliverables

### Recommended Tech Stack

| Layer | Choice |
|---|---|
| Frontend | React 18 + TS, Vite, TanStack Query, shadcn/ui, Tailwind, WaveSurfer.js, docx-preview |
| Backend | Spring Boot 3.2, Spring AI, Spring Security, Spring Cloud Gateway, Spring Kafka |
| Document gen | Apache POI 5.x |
| Python ML | FastAPI, faster-whisper, pyannote.audio, deepfilternet, silero-vad, speechbrain |
| Databases | Postgres 16, Qdrant, Redis 7, MinIO/S3 |
| Messaging | Kafka 3.x (or Redpanda) |
| Auth | Keycloak |
| Cloud | AWS (EKS, RDS, S3, MSK, ElastiCache, KMS) |
| Monitoring | OpenTelemetry → Grafana, Prometheus, Loki, Tempo |

### Recommended AI Stack

| Task | Model |
|---|---|
| Denoise | DeepFilterNet 3 |
| VAD | Silero VAD |
| Diarization | Pyannote 3.1 |
| Source separation | SpeechBrain Sepformer (selective) |
| ASR | faster-whisper (large-v3) |
| Voice embeddings | ECAPA-TDNN (via Pyannote) |
| Annotation / structuring | Claude Sonnet |
| Vision | Claude Sonnet vision |
| Cheap classification / boundary | Claude Haiku or GPT-4o-mini |
| Embeddings | OpenAI text-embedding-3-large |
| Agent orchestration | LangChain4j (Java side) |

### Recommended Architecture

Modular monolith Spring Boot + one Python FastAPI sidecar for ML for MVP. Migrate to microservices + Kafka pipeline + GPU-pooled K8s for production.

### Recommended MVP Scope

3-week solo build:
- Single-speaker, clean-audio path
- One template type
- Whisper + Claude annotation + Apache POI assembly + image insertion
- Lexical-only multi-patient detection
- Segment review UI with audio sync
- `.docx` download

### Recommended Database Design

Postgres with the entity model in section 6 — 12 core tables covering users, clinics, doctors, templates, jobs, segments, images, documents, QA flags, audit log. JSONB for flexible metadata, FK indexes everywhere, partial index on active jobs.

### Recommended UI Screen List

1. Login
2. Dashboard (job queue)
3. Upload (3-step wizard)
4. Processing (live status)
5. Job review (segment browser)
6. Per-segment review (3-pane: audio+transcript / document preview / controls+flags)
7. Final report preview
8. Templates management
9. Doctors / voice enrollment
10. Admin / configuration

### Recommended Implementation Sequence

| Phase | Duration | Output |
|---|---|---|
| **Phase 0 — Setup** | 2 days | Repo, CI, Docker Compose, base Spring Boot + React skeleton |
| **Phase 1 — Audio in/out** | 3 days | Upload audio → Whisper → display transcript |
| **Phase 2 — Document core** | 5 days | Claude annotation + Apache POI assembler → `.docx` download |
| **Phase 3 — Image insertion** | 2 days | Vision call + reference matching + image embedding in POI |
| **Phase 4 — Multi-patient** | 3 days | Lexical boundary detection + per-segment processing |
| **Phase 5 — Review UI** | 4 days | 3-pane review screen with audio sync, edit, approve |
| **Phase 6 — Polish + demo** | 2 days | Bug fixes, validation with your mother, demo video |
| **MVP TOTAL** | **~21 days** | Production-shaped prototype |

After MVP, sequence by customer pain:
1. Audio intelligence (denoise → diarize → primary speaker) — when accuracy on real noisy audio becomes the bottleneck
2. QA Agent — when transcriptionist time on review starts dominating
3. Voice biometrics — when doctor pool stabilizes per customer
4. Multi-tenancy + HIPAA — when first paying customer is in pipeline
5. Specialty packs — as you sign customers in different specialties

---

## Closing Notes and Stated Assumptions

**[ASSUMPTIONS] I've made:**
1. You're targeting transcription companies as the primary buyer (most fitting given the workflow), with hospitals as a secondary direct-sale path.
2. Initial deployment region is India (where your mother works), with US data-residency support added when first US-direct customer signs.
3. You have AWS or GCP credits / can afford ~$200/month dev infra during build.
4. "Solo developer" means you alone for code; your mother as domain expert for validation.
5. v1 customers will tolerate human-review-required output (because it still saves them 80% of effort); fully autonomous mode is v3+.

If any of those is wrong, several recommendations shift — let me know and I'll revise.

The most important thing I want to emphasize before you start coding: **the document assembler is the moat, not the audio AI.** Most teams will look at this problem and over-invest in Whisper customization. Your differentiation is producing a `.docx` that an experienced transcriptionist looks at and says "this is exactly how I would have formatted it." Apache POI work in week 2 is where you should spend your best engineering hours.

Want me to drill into any specific layer next? The two highest-leverage deep-dives I'd suggest:

1. **The annotation JSON schema + Claude prompt design** — concrete prompt with few-shot examples and validation rules
2. **The Apache POI assembler — full Java class structure** with the assembly algorithm in code-level detail

Either one is the difference between "I understand the design" and "I can start building tomorrow."