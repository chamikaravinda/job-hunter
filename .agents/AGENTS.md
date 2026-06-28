# Project-Scoped Agent Rules

This file outlines behavioral and structural rules for any AI agent working on the **Job Hunter** repository.

---

## 1. Compliance with Coding Standards & Design

- All code modifications must strictly follow the rules in [coding_standards.md](file:///c:/Workspace/job-hunter/docs/coding_standards.md).
- Visual UI components must conform to the styling tokens (Midnight dark mode and Glassmorphism) specified in [design_system.md](file:///c:/Workspace/job-hunter/docs/design_system.md).

## 2. Utilization of Custom Skills

- When building or editing React components, refer to the custom workspace skill `shadcn-ui-guide` located at `.agents/skills/shadcn/SKILL.md` for proper configuration.
- When creating API routes or preparing deployment optimizations, consult the custom workspace skill `react-vercel-guide` located at `.agents/skills/react_vercel/SKILL.md`.
- Ensure React and Next.js performance optimizations align with `vercel-react-best-practices`.
- Verify user interfaces adhere to the rules in `web-design-guidelines`.
- Ensure documentation and prose conform to the guidelines in `writing-guidelines`.

## 3. Modular Feature Development

- Follow the roadmap listed in [README.md](file:///c:/Workspace/job-hunter/docs/features/README.md).
- When starting a new feature (e.g. F1, F2), draft a dedicated markdown file in `docs/features/` detailing the implementation specs *before* starting source code generation.
- Update the features table in `docs/features/README.md` to reflect active status changes (from "Pending" to "In Progress" to "Completed").
