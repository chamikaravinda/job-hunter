# Project Requirements Document (PRD)

This document defines the requirements for the **Job Hunter** project across all planned phases. The core objective of the project is to aggregate, filter, and track job listings from major platforms (LinkedIn, Foundit, Seek, Indeed) to streamline the job application process.

---

## 1. Project Phases Overview

The project is structured into four distinct phases to incrementally build functionality, scaling from a single-user LinkedIn scraper dashboard to an AI-powered, multi-user job recommendation system.

```mermaid
graph TD
    P1[Phase 1: LinkedIn Search & Dashboard] --> P2[Phase 2: Multi-Platform Support]
    P2 --> P3[Phase 3: User Accounts & Multi-Tenancy]
    P3 --> P4[Phase 4: AI Matching & CV Analysis]
```

---

## 2. Phase 1: LinkedIn Search & Dashboard
The MVP focus is building a responsive local dashboard linked to LinkedIn via RapidAPI.

### Functional Requirements
1. **Keyword-Based Job Search**:
   - The system must query LinkedIn jobs via a RapidAPI LinkedIn Jobs endpoint using user-defined keywords (e.g., "Full Stack Developer", "Next.js", "React").
   - The search must support location filtering (e.g., "Worldwide", "Remote", or specific cities).
2. **Dashboard Display**:
   - Display a list of matching job listings.
   - For each job, show: Job Title, Company Name, Location, Date Posted, Matching Keywords, and a brief Description snippet.
   - Provide a direct link to redirect the user to the original job post.
3. **Application Tracking (History)**:
   - Allow users to mark a job listing as **"Applied"**.
   - Moving a job to "Applied" must transition it from the active dashboard to the "Applied History" tab.
   - Record the timestamp of when it was marked as applied.
4. **Job Dismissal (Clean Dashboard)**:
   - Allow users to dismiss/remove job listings they are not interested in.
   - Dismissed jobs must be hidden from the active dashboard and excluded from future search refreshes.

---

## 3. Phase 2: Multi-Platform Support
Expand sources to aggregate listings from multiple job sites.

### Functional Requirements
1. **Support for Additional Job Boards**:
   - Integrate connectors for **Foundit** (formerly Monster APC) and **Indeed** (and optionally **Seek**).
   - Use specialized search API integrations or web crawlers/scrapers to fetch job data.
2. **Unified Job Feed**:
   - Consolidate results from LinkedIn, Foundit, and Indeed into a single dashboard.
   - Deduplicate listings if the same job is posted across multiple platforms (matching by company + title similarity + location).
   - Add a "Source Platform" badge to show where the job was scraped from.

---

## 4. Phase 3: User Accounts & Multi-Tenancy
Scale the project to support multiple users with personalized dashboards.

### Functional Requirements
1. **User Authentication**:
   - Implement secure registration and login (using NextAuth.js/Auth.js).
   - Support credentials-based login and Google/GitHub OAuth.
2. **Personalized Profiles & Dashboards**:
   - Each user gets their own private dashboard.
   - User-defined keywords, location preferences, applied history, and dismissed jobs must be saved and queried per user ID.
3. **Search Settings Configuration**:
   - A settings panel where users can add, edit, or delete their search keywords.
   - Allow scheduling automated background search updates per user (e.g., daily search triggers).

---

## 5. Phase 4: AI Capabilities
Inject intelligence into job matching, filtering, and resume alignment.

### Functional Requirements
1. **Natural Language Filtering (AI Prompts)**:
   - Replace or supplement basic keyword matching with an AI filtering prompt (e.g., "Find mid-level remote React jobs that don't require more than 3 years of experience").
   - Use an LLM (e.g., Gemini API) to evaluate job descriptions against the prompt and output a match score/rationale.
2. **Resume (CV) Parsing & Skill Extraction**:
   - Allow users to upload their CV (PDF/Word format).
   - Automatically extract skills, experience levels, and primary technologies from the CV using an LLM.
3. **AI-Driven Match Score**:
   - Calculate and display a percentage match score (e.g., "85% Match") comparing the user's extracted CV profile against each job listing's requirements.
   - Highlight missing skills or recommended adjustments to tailoring the resume for specific jobs.

---

## 6. Non-Functional Requirements (All Phases)

1. **Security**:
   - API keys (RapidAPI, MongoDB URI, LLM keys) must be stored securely using environment variables (`.env.local`).
   - Secure routing so that user-specific data is shielded behind authentication checks (Phase 3+).
2. **Scalability & Performance**:
   - Job search queries must be cached in MongoDB to avoid redundant API requests and stay within RapidAPI rate limits.
   - NextJS routes must render efficiently with optimized layout shifts.
3. **Extensibility**:
   - The job fetching backend must be architected using an adapter/factory pattern so that adding new platforms (Phase 2) is modular.
