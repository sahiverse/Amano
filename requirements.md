# Project Amano: Requirements & Strategic Scope

## 1. The Problem
**What specific gap are we closing?**
The informal economy in India suffers from two systemic failures: **Trust Deficit** and **Income Volatility**.
* **The Trust Gap:** Verbal agreements lead to wage theft for workers and "ghosting" for employers. There is no verifiable record of work or income.
* **The Continuity Gap:** Workers rely on reactive job hunting. Seasonal shifts (e.g., Monsoons) cause massive unemployment cycles (approx. 30% annual income loss) because workers cannot pivot to alternative industries (e.g., Construction $\to$ Logistics) in time.
* **The Literacy Barrier:** Existing platforms are text-heavy, excluding the demographic that needs them most.

## 2. The User
**Who exactly are we building for?**
* **Primary User (The Worker):** Daily wage earners (Masons, Painters, Farmhands) in Tier-2/3 cities and rural India.
    * *Characteristics:* Low-to-zero literacy, dialect-speaking (Bhojpuri, Maithili, etc.), smartphone access (Android), financially invisible (no credit history).
* **Secondary User (The Employer):** SME Contractors ("Thekedars"), Homeowners, and MSMEs.
    * *Needs:* Reliability, instant hiring, and fraud-proof attendance tracking.

## 3. The AI Edge
**Why is AI the essential tool for this solution?**
* **Accessibility as Infrastructure:** Generative AI is not just a feature; it is the interface. Only LLMs + Voice Agents can bridge the literacy gap by conversing in unstructured local dialects.
* **Predictive vs. Reactive:** Standard algorithms match *current* supply/demand. Only AI can analyze complex seasonal patterns to *forecast* unemployment and route workers to counter-cyclical industries before income loss occurs.

## 4. The Success Metrics
**What does a "win" look like?**
* **Conversion Rate:** >80% successful profile creation via Voice Only (No typing).
* **Trust Adoption:** >70% of gigs verified via "Sathi-Lock" (Geo-fencing + QR).
* **Economic Impact:** Reduction in average "unemployment days" per worker during seasonal transitions (Target: <5 days between gigs).
* **Financial Inclusion:** Generation of a "Bank-Ready" verifiable work ledger for every active user.

## 5. The Features (EARS Format)
**The core functionality that delivers value:**

### Feature 5.1: Agentic Voice Interface ("Cogni-Voice")

**5.1.1 Dialect-Native Onboarding**
* **WHEN** a worker opens the app for the first time, **THE SYSTEM SHALL** initiate a voice-guided conversation in the user's selected dialect.
* **WHILE** the worker is speaking, **THE SYSTEM SHALL** provide real-time visual feedback (waveform animation) to confirm audio capture.
* **IF** the worker pauses for more than 5 seconds, **THEN THE SYSTEM SHALL** prompt with a contextual follow-up question.
* **WHERE** network connectivity is available, **THE SYSTEM SHALL** process voice input within 3 seconds and respond with synthesized speech.
* **THE SYSTEM SHALL** extract and structure: skill type, years of experience, preferred location (radius), and daily availability.

**5.1.2 Autonomous Negotiation**
* **WHEN** an employer posts a job, **THE SYSTEM SHALL** match it against worker profiles based on skills, location proximity (<10km), and availability.
* **IF** a match is found, **THE SYSTEM SHALL** notify the worker via voice message with job details (role, location, proposed wage).
* **WHEN** the worker sets wage constraints (minimum acceptable rate), **THE SYSTEM SHALL** auto-negotiate with employers within ±15% of the posted rate.
* **IF** negotiation succeeds, **THE SYSTEM SHALL** confirm the booking and generate a "Sathi-Lock" token.

### Feature 5.2: "Sathi-Lock" Verification Protocol

**5.2.1 Geo-Fenced Attendance**
* **WHEN** a worker arrives within 50 meters of the job site coordinates, **THE SYSTEM SHALL** automatically trigger clock-in and log the timestamp.
* **WHILE** the worker remains within the geofence, **THE SYSTEM SHALL** track presence without continuous GPS polling (battery optimization).
* **IF** the worker exits the geofence before the scheduled end time, **THE SYSTEM SHALL** prompt for early departure confirmation.
* **WHEN** the scheduled work period ends, **THE SYSTEM SHALL** auto-clock-out and calculate total hours worked.

**5.2.2 QR Payment Handshake**
* **WHEN** work is completed, **THE SYSTEM SHALL** generate a unique QR code containing: worker ID, job ID, hours worked, and cryptographic signature.
* **WHEN** the employer scans the QR code, **THE SYSTEM SHALL** verify the signature and display payment confirmation screen.
* **IF** payment is confirmed, **THE SYSTEM SHALL** create an immutable ledger entry in DynamoDB with timestamp, amount, and both party IDs.
* **THE SYSTEM SHALL** generate a voice receipt for the worker summarizing: job completed, hours worked, amount earned.

### Feature 5.3: Predictive Continuity Engine

**5.3.1 Seasonal Forecasting**
* **WHEN** the system detects a worker's primary industry (e.g., Construction), **THE SYSTEM SHALL** analyze historical job data and weather patterns for that region.
* **IF** a seasonal slump is predicted within 30 days (e.g., Monsoon construction halt), **THE SYSTEM SHALL** proactively notify the worker 15 days in advance.
* **THE SYSTEM SHALL** calculate the predicted unemployment duration and potential income loss.

**5.3.2 Proactive Bridging**
* **WHEN** a seasonal transition is forecasted, **THE SYSTEM SHALL** identify counter-cyclical industries with demand (e.g., Warehouse, Logistics, Agriculture).
* **IF** the worker lacks skills for alternative roles, **THE SYSTEM SHALL** recommend micro-learning content (2-5 minute videos) for basic upskilling.
* **WHEN** alternative jobs become available, **THE SYSTEM SHALL** prioritize workers with predicted unemployment in the matching algorithm.
* **THE SYSTEM SHALL** track the "unemployment gap" metric: days between last job completion and next job start.

### Feature 5.4: Gov-Link Integration

**5.4.1 Auto-Enrollment Assistance**
* **WHEN** a worker completes 10 verified jobs, **THE SYSTEM SHALL** generate a "Work History Certificate" with total days worked and earnings.
* **IF** the worker qualifies for government schemes (e.g., e-Shram registration requires 180 days/year work), **THE SYSTEM SHALL** notify them via voice.
* **THE SYSTEM SHALL** provide step-by-step voice guidance to complete scheme applications using pre-filled data from the work ledger.
* **WHERE** API integration exists (e.g., e-Shram portal), **THE SYSTEM SHALL** auto-submit applications with worker consent.


## 6. Non-Functional Requirements

### Performance Requirements
* **WHEN** a user submits a voice input, **THE SYSTEM SHALL** respond with synthesized audio within 3 seconds (95th percentile).
* **THE SYSTEM SHALL** support 10,000 concurrent voice sessions without degradation.
* **WHEN** a worker enters a geofence, **THE SYSTEM SHALL** trigger clock-in within 5 seconds.

### Reliability Requirements
* **THE SYSTEM SHALL** maintain 99.5% uptime during peak hours (6 AM - 10 AM, 5 PM - 8 PM).
* **IF** Bhashini API fails, **THE SYSTEM SHALL** automatically fallback to AWS Polly within 5 seconds.
* **THE SYSTEM SHALL** retry failed API calls once before returning an error to the user.

### Security Requirements
* **THE SYSTEM SHALL** encrypt all personally identifiable information (PII) at rest using AES-256.
* **THE SYSTEM SHALL** validate QR code signatures using HMAC-SHA256 before logging transactions.
* **THE SYSTEM SHALL** rotate HMAC secrets monthly via AWS Secrets Manager.
* **THE SYSTEM SHALL** rate-limit API requests to 100 requests per second per user.

### Usability Requirements
* **THE SYSTEM SHALL** support voice input in 8 Indian languages: Hindi, Bhojpuri, Maithili, Marathi, Bengali, Tamil, Telugu, Kannada.
* **THE SYSTEM SHALL** provide visual feedback (waveform animation) during voice capture.
* **IF** the user pauses for more than 5 seconds, **THE SYSTEM SHALL** prompt with a contextual question.
* **THE SYSTEM SHALL** function on Android devices with minimum 2GB RAM and Android 8.0+.

### Scalability Requirements
* **THE SYSTEM SHALL** scale to support 100,000 registered workers within 6 months.
* **THE SYSTEM SHALL** handle 50,000 job verifications per day without manual intervention.
* **THE SYSTEM SHALL** store 5 years of work history per worker (estimated 1.8 million records).

### Compliance Requirements
* **THE SYSTEM SHALL** comply with India's Personal Data Protection Act (DPDPA) 2023.
* **THE SYSTEM SHALL** obtain explicit consent before collecting location data.
* **THE SYSTEM SHALL** provide workers with the ability to export their work history in PDF format.
* **THE SYSTEM SHALL** delete audio logs after 30 days (GDPR-equivalent data retention).

## 7. Constraints & Assumptions

### Technical Constraints
* **Mobile Platform:** Android only (iOS support deferred to Phase 2).
* **Network Dependency:** Voice features require minimum 2G connectivity (offline mode limited to cached data).
* **Device Requirements:** GPS-enabled smartphone with microphone and camera.

### Business Constraints
* **Budget:** ₹5 lakh for 6-month pilot (AWS credits + development costs).
* **Timeline:** MVP launch in 3 months, 10,000 workers onboarded by Month 6.
* **Geographic Scope:** Initial launch in Bihar and Uttar Pradesh (expand to 5 states by Year 2).

### Assumptions
* **User Behavior:** Workers will adopt voice-first interface (validated via user research with 50 workers).
* **Employer Adoption:** Contractors will use QR verification if it reduces payment disputes (validated via 10 pilot employers).
* **Government Support:** Bhashini API will remain free for approved projects (confirmed via Digital India portal).
* **Seasonal Patterns:** Historical job data (3 years) is sufficient for accurate predictions (to be validated in pilot).

## 8. Success Criteria (Hackathon Judging)

### Technical Excellence
* **Functional Demo:** Live voice onboarding + geofence verification + QR payment in <3 minutes.
* **Architecture Clarity:** Clear explanation of Bhashini + Bedrock hybrid advantage.
* **Code Quality:** Clean, documented code with unit tests (GitHub repo shared with judges).

### Innovation & Impact
* **Unique Value Prop:** "Sathi-Lock" protocol (geofence + QR) is novel in informal labor space.
* **AI Differentiation:** Predictive Continuity Engine (seasonal forecasting) is not available in competing platforms.
* **Social Impact:** Addresses UN SDG 8 (Decent Work) and SDG 10 (Reduced Inequalities).

### Feasibility & Scalability
* **Cost Efficiency:** ₹3 per job vs. ₹50 for text-based competitors (85% cost reduction).
* **Serverless Architecture:** Zero idle costs, auto-scaling to 100,000 users without infrastructure changes.
* **Go-to-Market:** Partnership pipeline with 5 NGOs and 2 government skill centers.

### Presentation Quality
* **Storytelling:** Emotional hook (worker testimonial) + technical depth (architecture diagram) + business case (unit economics).
* **Visual Aids:** Live demo + backup video + printed architecture poster.
* **Q&A Readiness:** Prepared answers for 10 anticipated judge questions.

---

**Document Status:** ✅ Hackathon Ready (EARS Compliant)
**Last Updated:** 2026-02-15
**Total Features:** 4 major features, 10 sub-features
**Acceptance Criteria:** 35+ testable requirements
