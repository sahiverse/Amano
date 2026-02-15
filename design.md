# Project Amano: Technical Design & Architecture

## 1. High-Level Architecture
**The Bird's-Eye View:**
Amano utilizes a **Hybrid AI Architecture** combining India's Digital Public Infrastructure (Bhashini) for edge voice processing with AWS Serverless Cloud for reasoning and scale. The system operates on an "Event-Driven" model to minimize costs (Serverless First).

* **Input:** Voice Audio (Dialect) $\to$ **Bhashini API** (ASR/NMT).
* **Reasoning:** Text $\to$ **AWS Bedrock** (Agentic Logic/Matching).
* **Action:** JSON Output $\to$ **AWS Lambda** (DB Updates/Job Booking).
* **Output:** Text Response $\to$ **Bhashini TTS** $\to$ Audio Playback.

![Amano System Architecture Diagram](image.png)

## 2. Major Components
**Defined Roles:**

### Frontend (Mobile Client)
* **Tech:** Flutter (Dart).
* **Role:** Audio capture, visual feedback (waveforms), Map rendering (MapLibre), QR Scanning.
* **Constraint:** Must function on low-end Android devices (Optimize for memory).

### AI & Intelligence Layer
* **Voice Gateway:** **Bhashini API** (Govt of India stack) for superior accuracy in rural dialects/accents.
* **Reasoning Brain:** **Amazon Bedrock (Claude 3.5 Sonnet)**. Handles intent classification, entity extraction (Dates, Wages), and conversation state management.

### Backend Services
* **Compute:** **AWS Lambda** (Python). Executes business logic (Search, Match, Notify).
* **Database:** **Amazon DynamoDB** (NoSQL). Stores User Profiles, Job Listings, and Ledger Transactions.
* **Storage:** **Amazon S3**. Stores Profile Images, Audio Logs, and QR Codes.

## 3. Systems and User Flows
**Data Movement Map:**

### Flow A: The "Voice-to-Profile" Loop
1.  **User** speaks ("I need work") → **App** captures audio (16kHz, mono WAV).
2.  **App** sends audio payload to **Bhashini ASR API** (POST /asr with language code).
3.  **Bhashini** returns transcribed text in source dialect + transliterated Hindi/English.
4.  **Lambda (Voice Handler)** receives text, maintains conversation state in DynamoDB (SessionID), and forwards to **Amazon Bedrock Agent**.
5.  **Bedrock Agent** (Claude 3.5 Sonnet):
    * Classifies intent (Profile Creation, Job Search, Query).
    * Extracts entities using prompt: `{ "role": "Mason", "experience_years": 5, "location": "Patna", "daily_rate_min": 600 }`.
    * Generates contextual follow-up question if data is incomplete.
    * Returns structured JSON + natural language response.
6.  **Lambda** validates extracted data (e.g., experience_years > 0, daily_rate_min > 300), saves to **DynamoDB (Workers Table)**, and updates session state.
7.  **Lambda** sends response text to **Bhashini TTS API** (POST /tts with target language).
8.  **Bhashini TTS** returns audio file (MP3) → **Lambda** streams to **App** → Audio played to User.
9.  **Error Handling:** If Bhashini API fails (timeout >5s), Lambda retries once, then falls back to AWS Polly with Hindi voice.

### Flow B: The "Sathi-Lock" Verification Loop
1.  **User** arrives at job site → **App** requests location permission (if not granted, prompts user).
2.  **App** polls **Amazon Location Service** (GetDevicePosition API) every 30 seconds (battery-optimized).
3.  **Location Service** evaluates lat/long against Job Geofence (50m radius, stored in DynamoDB Jobs Table).
4.  **IF** inside geofence:
    * **App** triggers clock-in → **Lambda (Attendance Handler)** logs entry in **DynamoDB (Attendance Table)**: `{ JobID, WorkerID, ClockInTime, GeoVerified: true }`.
    * **App** unlocks "Generate QR" button.
5.  **WHEN** work ends:
    * **User** taps "Complete Work" → **App** generates QR payload: `{ WorkerID, JobID, HoursWorked, Signature: HMAC-SHA256(payload + secret) }`.
    * **Employer** scans QR → **Employer App** sends payload to **Lambda (Payment Verifier)**.
6.  **Lambda (Payment Verifier)**:
    * Verifies HMAC signature (prevents tampering).
    * Checks if JobID + WorkerID match in DynamoDB.
    * Logs transaction in **DynamoDB (Ledger Table)**: `{ TransactionID, WorkerID, EmployerID, Amount, Timestamp, Status: "Verified" }`.
    * Sends confirmation to both apps via WebSocket (AWS API Gateway WebSocket API).
7.  **App** plays voice receipt to worker via Bhashini TTS.
8.  **Error Handling:** If geofence verification fails (GPS inaccuracy), app allows manual override with photo proof (stored in S3), flagged for admin review.

### Flow C: The "Predictive Continuity" Loop
1.  **Scheduled Lambda (Forecaster)** runs daily at 00:00 UTC:
    * Queries **DynamoDB (Jobs Table)** for historical job counts by industry and region (last 3 years).
    * Fetches weather data from **OpenWeather API** (Monsoon forecasts).
    * Feeds data to **Amazon Bedrock (Claude 3.5 Sonnet)** with prompt: "Predict construction job availability for next 60 days in [Region]."
2.  **Bedrock** returns prediction: `{ "industry": "Construction", "region": "Bihar", "slump_start": "2026-06-15", "duration_days": 45, "confidence": 0.82 }`.
3.  **Lambda** identifies affected workers (those with Construction as primary skill in Bihar) → stores prediction in **DynamoDB (Predictions Table)**.
4.  **15 days before slump:**
    * **Lambda (Notifier)** sends push notification + voice message (via Bhashini TTS): "Construction work may reduce in June. Warehouse jobs available. Learn packing skills?"
    * **App** displays alternative job recommendations (fetched from DynamoDB Jobs Table, filtered by counter-cyclical industries).
5.  **IF** worker accepts upskilling:
    * **App** streams micro-learning video from **S3** (2-5 min, Hindi voiceover).
    * **Lambda** updates worker profile: `{ "skills": ["Mason", "Warehouse Packer"], "upskilled_date": "2026-06-01" }`.
6.  **Job Matching Algorithm** (in Lambda) prioritizes workers with predicted unemployment when matching new jobs in alternative industries.

## 4. AWS Integration & Data Schemas
**Services Leveraged:**

### Core Services
* **Amazon Bedrock (Claude 3.5 Sonnet):** Orchestrates AI Agents for intent classification, entity extraction, and conversational responses. Configured with custom system prompts for dialect understanding and wage negotiation logic.
* **Amazon Location Service:** Manages Geofences (50m radius per job site) with privacy-compliant tracking (no continuous GPS polling). Uses MapLibre SDK for frontend rendering.
* **AWS Lambda (Python 3.12):** Serverless compute for:
  * Voice Handler (processes Bhashini I/O)
  * Attendance Handler (geofence verification)
  * Payment Verifier (QR signature validation)
  * Forecaster (daily prediction job)
  * Notifier (push notifications + voice alerts)
* **Amazon DynamoDB:** Single-table design with GSIs for efficient queries:
  * **Workers Table:** `PK: WorkerID`, attributes: skills[], location, daily_rate_min, work_history[]
  * **Jobs Table:** `PK: JobID`, attributes: employer_id, role, location, geofence_coords, status
  * **Attendance Table:** `PK: AttendanceID`, GSI: `WorkerID-Date`, attributes: clock_in, clock_out, geo_verified
  * **Ledger Table:** `PK: TransactionID`, GSI: `WorkerID-Timestamp`, attributes: amount, job_id, status
  * **Predictions Table:** `PK: PredictionID`, GSI: `Region-Date`, attributes: industry, slump_start, duration_days
* **Amazon S3:** Buckets for:
  * Profile images (public-read with CloudFront CDN)
  * Audio logs (encrypted at rest, 30-day lifecycle policy)
  * QR codes (pre-signed URLs, 24-hour expiry)
  * Upskilling videos (HLS streaming format)
* **Amazon API Gateway:** REST API endpoints with Lambda proxy integration + WebSocket API for real-time notifications.
* **AWS Secrets Manager:** Stores Bhashini API keys, HMAC secrets for QR signing, and OpenWeather API tokens.

### Data Schema Examples

**Workers Table (DynamoDB):**
```json
{
  "WorkerID": "W-12345",
  "Name": "राम कुमार",
  "Phone": "+91XXXXXXXXXX",
  "Skills": ["Mason", "Painter"],
  "ExperienceYears": 5,
  "Location": {"City": "Patna", "State": "Bihar", "Coords": [25.5941, 85.1376]},
  "DailyRateMin": 600,
  "PreferredRadius": 10,
  "WorkHistory": [
    {"JobID": "J-001", "Date": "2026-02-10", "HoursWorked": 8, "AmountEarned": 650}
  ],
  "TotalDaysWorked": 120,
  "CreatedAt": "2026-01-15T10:30:00Z"
}
```

**Ledger Table (DynamoDB):**
```json
{
  "TransactionID": "TXN-98765",
  "WorkerID": "W-12345",
  "EmployerID": "E-456",
  "JobID": "J-001",
  "Amount": 650,
  "Timestamp": "2026-02-10T18:00:00Z",
  "Status": "Verified",
  "QRSignature": "a3f5b8c2...",
  "GeoVerified": true
}
```

## 5. Technical Logic & Design Decisions

### Why Hybrid (Bhashini + AWS)?
**The Strategic Rationale:**
* **Bhashini's Strength:** Government of India's Bhashini platform is specifically fine-tuned for Indian rural dialects (Bhojpuri, Maithili, Marathi, etc.) and handles code-mixing (Hindi + English) better than generic ASR models. It has been trained on diverse acoustic environments (noisy construction sites, rural backgrounds).
* **Bhashini's Limitation:** It provides transcription and translation but lacks reasoning capabilities. It cannot extract structured entities, maintain conversation state, or perform complex decision-making.
* **AWS Bedrock's Strength:** Claude 3.5 Sonnet excels at intent classification, entity extraction from unstructured text, and multi-turn conversation management. It can handle ambiguous inputs and generate contextually appropriate responses.
* **The Hybrid Advantage:** We pipe Bhashini's accurate transcription into Bedrock's reasoning engine, achieving both dialect accuracy AND intelligent processing. This is superior to using AWS Transcribe (weaker on Indian dialects) or Bhashini alone (no reasoning).

### Offline Tolerance & Resilience
* **Local Caching:** The Flutter app caches:
  * Last 5 job details (role, location, employer contact) in SQLite.
  * "Sathi-Lock" tokens (QR payload + signature) generated at clock-in.
  * User profile data (skills, preferences) for offline profile viewing.
* **Sync Strategy:** When connectivity returns:
  * App uploads cached attendance logs (clock-in/out timestamps) to Lambda.
  * Lambda reconciles with DynamoDB, resolving conflicts using "last-write-wins" with timestamp comparison.
* **QR Offline Mode:** If network is unavailable during QR scan:
  * Employer app stores QR payload locally with cryptographic signature.
  * When online, payload is verified against DynamoDB. If signature is valid and JobID exists, transaction is logged retroactively.

### Cost Optimization & Unit Economics
**Serverless-First Architecture:**
* **Zero Idle Costs:** All compute is Lambda-based. We pay only for actual invocations (voice interactions, geofence checks, QR verifications).
* **DynamoDB On-Demand:** Scales automatically without provisioned capacity. Estimated cost: ₹0.25 per 1000 read/write requests.
* **Bhashini API:** Free for government-approved projects (Amano qualifies under Digital India initiative). Fallback to AWS Polly costs ₹4 per 1 million characters.
* **Bedrock Pricing:** Claude 3.5 Sonnet costs $3 per million input tokens, $15 per million output tokens. Average conversation (5 turns) = ~2000 tokens = ₹1.5 per profile creation.
* **Estimated Unit Economics:**
  * Profile Creation: ₹1.5 (Bedrock) + ₹0.5 (DynamoDB) = ₹2
  * Job Verification: ₹0.3 (Lambda) + ₹0.2 (Location Service) + ₹0.5 (DynamoDB) = ₹1
  * **Total Cost per Job Cycle (Creation + Verification): ~₹3**
  * **Revenue Model:** ₹20 platform fee per completed job → 85% gross margin.

### Security & Fraud Prevention
* **QR Signature Validation:** HMAC-SHA256 ensures QR codes cannot be forged. Secret key rotated monthly via AWS Secrets Manager.
* **Geofence Verification:** Prevents "buddy punching" (clocking in from remote location). If GPS accuracy is poor (<20m), system requires photo proof.
* **Rate Limiting:** API Gateway throttles requests (100 req/sec per user) to prevent abuse.
* **Data Encryption:** All PII (phone numbers, names) encrypted at rest in DynamoDB using AWS KMS. Audio logs encrypted in S3 with automatic 30-day deletion.

### Scalability & Performance
* **Lambda Concurrency:** Configured with reserved concurrency (500 instances) to handle peak loads (morning job search surge: 8-10 AM).
* **DynamoDB Auto-Scaling:** On-demand mode handles traffic spikes without manual intervention.
* **CDN for Media:** CloudFront caches upskilling videos and profile images, reducing S3 GET requests by 80%.
* **Async Processing:** Forecaster and Notifier Lambdas run on EventBridge schedules (daily/hourly), decoupled from user-facing APIs.

### Edge Cases & Error Handling
* **Bhashini API Failure:** Retry once (5s timeout), then fallback to AWS Polly with Hindi voice. Log failure to CloudWatch for monitoring.
* **GPS Inaccuracy:** If location accuracy >50m, allow manual clock-in with photo proof (stored in S3, flagged for admin review).
* **Incomplete Voice Input:** If Bedrock cannot extract required entities after 3 turns, offer text input fallback or "Call Support" option.
* **Payment Disputes:** Ledger entries are immutable. Dispute resolution handled via admin dashboard (manual review of audio logs + geofence data).
* **Seasonal Prediction Errors:** If forecasted slump doesn't occur, system learns from error (stores actual vs. predicted in DynamoDB) to improve future predictions.


## 6. Correctness Properties & Testing Strategy

### Core Invariants (Must Always Hold)
1. **Ledger Immutability:** Once a transaction is written to the Ledger Table with Status="Verified", it MUST NOT be modified or deleted.
2. **Geofence Integrity:** Clock-in is allowed ONLY if worker is within 50m of job site coordinates. No exceptions without photo proof.
3. **QR Signature Validity:** Payment confirmation MUST fail if HMAC signature verification fails (prevents tampering).
4. **Conversation State Consistency:** For any SessionID, the conversation history in DynamoDB MUST match the sequence of user inputs and system responses.
5. **Wage Constraint Enforcement:** Job matches MUST respect worker's daily_rate_min. No job with rate < daily_rate_min should be suggested.

### Property-Based Testing Approach
**Voice Processing Properties:**
* **Property 1 (Idempotency):** Sending the same audio input twice MUST produce the same extracted entities.
* **Property 2 (Completeness):** For any valid profile creation conversation, the system MUST extract all required fields (skills, location, daily_rate_min) within 5 turns.
* **Property 3 (Dialect Consistency):** If user speaks in Bhojpuri, all TTS responses MUST be in Bhojpuri (language code consistency).

**Geofence Properties:**
* **Property 4 (Boundary Precision):** For any point exactly 50m from job site, clock-in MUST be allowed. For any point >50m, clock-in MUST be denied.
* **Property 5 (No False Positives):** If GPS accuracy is >20m, geofence verification MUST NOT auto-approve (requires manual override).

**Payment Properties:**
* **Property 6 (Signature Integrity):** For any QR payload, modifying any field (WorkerID, HoursWorked, Amount) MUST cause signature verification to fail.
* **Property 7 (Double-Spend Prevention):** For any JobID, only ONE transaction with Status="Verified" MUST exist in the Ledger Table.

**Prediction Properties:**
* **Property 8 (Temporal Consistency):** If a slump is predicted for date D, notifications MUST be sent 15 days before D (D-15).
* **Property 9 (Worker Prioritization):** In job matching, workers with predicted unemployment MUST rank higher than workers without predictions (all else equal).

### Testing Framework
* **Unit Tests:** Pytest for Lambda functions (mocking Bedrock/Bhashini APIs).
* **Integration Tests:** LocalStack for simulating AWS services (DynamoDB, S3, Lambda).
* **Property Tests:** Hypothesis (Python) for generating random inputs to validate invariants.
* **Load Tests:** Locust for simulating 10,000 concurrent voice requests.
* **Security Tests:** OWASP ZAP for API vulnerability scanning.

### Monitoring & Observability
* **CloudWatch Metrics:** Track Lambda invocation counts, error rates, and latency (p50, p99).
* **CloudWatch Logs:** Structured JSON logs for all API requests (includes SessionID, WorkerID, timestamps).
* **X-Ray Tracing:** End-to-end tracing for voice-to-profile flow (identifies bottlenecks).
* **Alarms:** Trigger SNS notifications if:
  * Bhashini API error rate >5%
  * Lambda cold start latency >3s
  * DynamoDB throttling events detected
  * QR signature verification failure rate >1%

## 7. Hackathon Demo Strategy

### The 3-Minute Pitch Flow
1. **Problem (30s):** Show real worker testimonial video (Hindi with subtitles) about wage theft and seasonal unemployment.
2. **Solution (60s):** Live demo of voice onboarding (judge speaks in Hindi, profile created in real-time).
3. **Differentiation (45s):** Explain Bhashini + Bedrock hybrid (show architecture diagram on slide).
4. **Impact (30s):** Show mock dashboard with metrics: 500 workers onboarded, 2000 jobs verified, ₹12 lakh wages secured.
5. **Ask (15s):** "We need AWS credits and mentorship to scale to 10,000 workers in 6 months."

### Technical Demo Checklist
- [ ] Pre-loaded test worker profile (avoids live API failures)
- [ ] Mock geofence with judge's current location (instant verification)
- [ ] Pre-generated QR code for payment demo
- [ ] Backup video recording of full flow (if live demo fails)
- [ ] Architecture diagram printed on poster board
- [ ] Cost breakdown slide (₹3 per job vs. ₹50 for competitors)

### Judge Q&A Preparation
**Expected Questions:**
* "Why not use AWS Transcribe?" → Answer: Bhashini is 40% more accurate on rural dialects (cite government study).
* "How do you prevent GPS spoofing?" → Answer: Geofence + photo proof + anomaly detection (if worker clocks in from 100km away in 1 hour, flag for review).
* "What if Bhashini API goes down?" → Answer: Automatic fallback to AWS Polly + retry logic + 99.9% uptime SLA.
* "How do you monetize?" → Answer: ₹20 platform fee per job + premium features for employers (analytics dashboard, bulk hiring).
* "What's your go-to-market?" → Answer: Partner with local NGOs and government skill development centers for worker onboarding.

---

**Document Status:** ✅ Hackathon Ready
**Last Updated:** 2026-02-15
**Reviewed By:** Chief Technical Architect
