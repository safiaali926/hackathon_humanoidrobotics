<!--
---
Sync Impact Report
---
- **Version change**: 0.0.0 → 1.0.0
- **List of modified principles**:
  - `[PRINCIPLE_1_NAME]` → Automation-First
  - `[PRINCIPLE_2_NAME]` → Docusaurus-Native
  - `[PRINCIPLE_3_NAME]` → Deployment-Ready
  - `[PRINCIPLE_4_NAME]` → Source-of-Truth
- **Added sections**:
  - Key Standards & Constraints
  - Success Criteria
- **Removed sections**:
  - `[PRINCIPLE_5_NAME]`
  - `[PRINCIPLE_6_NAME]`
- **Templates requiring updates**:
  - ✅ updated: .specify/templates/plan-template.md
  - ✅ updated: .specify/templates/spec-template.md
  - ✅ updated: .specify/templates/tasks-template.md
  - ✅ updated: .gemini/commands/*.toml
  - ✅ updated: README.md
- **Follow-up TODOs**: none
-->
# AI/Spec-Driven Book Creation Constitution

## Core Principles

### Automation-First
Prioritize the use of **Spec-Kit Plus** and **Gemini CLI** for all structural definition and content generation tasks.

### Docusaurus-Native
All content must conform to Docusaurus's structural conventions (Markdown/MDX files, configured sidebars).

### Deployment-Ready
Output must be optimized for static generation and seamless deployment to GitHub Pages.

### Source-of-Truth
The Spec-Kit definitions (constitution, entities, scenarios) must serve as the single source of truth for the book's structure and content scope.

## Key Standards & Constraints

- **Content Generation Tool:** **Gemini CLI** is the exclusive AI model for writing the core book content, based on highly structured prompts derived from Spec-Kit definitions.
- **Framework:** The project must be built on the **Spec-Kit Plus** methodology.
- **Book Structure:** The book must be organized into clear sections using the Docusaurus sidebar configuration (`sidebars.js`).
- **File Format:** All chapters and modules must be written in **Markdown (.md)** or **MDX (.mdx)** format.
- **Source Control:** All generated content and Docusaurus configuration must be tracked via **Git/GitHub**.
- **Publishing Platform:** Must use **Docusaurus** for site generation and structure.
- **Deployment Host:** The final build must be deployed to **GitHub Pages**.
- **Content Source:** All primary book text must be generated via the **Gemini CLI** integration.
- **Minimum Content Volume:** The book must contain a minimum of **5 distinct Docusaurus Modules/Chapters**, each containing a minimum of **3 sub-sections**.
- **Tool Integration:** The Spec-Kit Plus agent must be configured to pass structured, templated prompts directly to the **Gemini CLI**.

## Success Criteria

- **Accessibility:** The completed book is successfully built and publicly accessible via the designated **GitHub Pages URL**.
- **Structural Integrity:** The Docusaurus build process completes without error, and the sidebar structure accurately reflects the planned book modules.
- **Traceability:** Every module's content can be traced back to a specific **Spec-Kit Plus** `sp.entity` or `sp.scenario` that generated the prompt used for **Gemini CLI**.
- **Automation Verification:** A change to a core Spec-Kit definition can trigger an automatic, successful regeneration of the affected book chapter content via the **Gemini CLI** pipeline.

## Governance

All PRs/reviews must verify compliance with this constitution.

**Version**: 1.0.0 | **Ratified**: 2025-12-05 | **Last Amended**: 2025-12-05