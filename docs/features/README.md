# Features Index

This directory serves as the repository for feature-specific technical specifications. When implementing a feature, create a markdown document in this directory following the template below to detail its requirements, database updates, component structures, API endpoints, and test plans.

---

## 1. Phase 1 Feature Roadmap

The following modular features comprise the implementation of **Phase 1: LinkedIn Search & Dashboard**.

| ID | Title | Status | Description |
| :--- | :--- | :--- | :--- |
| **F1** | Database Connection & Models Setup | In Progress | Setup Mongoose models for `Job` and `Keyword`. |
| **F2** | RapidAPI Job Sync Service | Pending | Fetch jobs using RapidAPI LinkedIn Jobs Search endpoint. |
| **F3** | Keyword Management Panel | Pending | CRUD operations for keywords in sidebar with tag inputs. |
| **F4** | Sync Trigger & Status UI | Pending | Dashboard refresh button to pull jobs for active keywords. |
| **F5** | Interactive Job Feed Dashboard | Pending | Display jobs with title, location, tags, and fade animations. |
| **F6** | Application Status & History | Pending | Flag jobs as applied, tracking timestamps in history view. |
| **F7** | Job Dismissal & Ignore List | Pending | Hide dismissed jobs from feed and prevent re-sync overrides. |

---

## 2. Feature Specification Template

When creating a new feature file (e.g., `f1_db_setup.md`), use the following structure:

```markdown
# Feature: [Feature Name]

## 1. Overview
Brief description of the feature and what value it adds.

## 2. Technical Design
- **Database Changes**: Mongoose schema updates or new collections.
- **API Routes**: New endpoints, payload schemas, and response formats.
- **UI Components**: Component hierarchy, props list, and interactivity.

## 3. Implementation Steps
Ordered task checklist for the developer.

## 4. Verification Plan
- **Automated Tests**: Unit/integration tests.
- **Manual Verification**: Step-by-step verification steps.
```
