---
id: 001
title: Establish Project Constitution v1.0.0
stage: constitution
date: 2025-12-26
surface: agent
model: gemini
feature: none
branch: main
user: unknown
command: /sp.constitution /sp.constitution Project: AI/Spec-Driven Book Creation with RAG Chatbot; Core principles: Accuracy using Spec-Kit Plus and Claude Code, clarity for tech-savvy readers, reproducibility of all code/examples, interactivity via embedded RAG chatbot; Key standards: Verified sources only, Docusaurus structure, deployable to GitHub Pages, chatbot uses OpenAI Agents/ChatKit SDKs, FastAPI backend, Neon Serverless Postgres DB, Qdrant Cloud Free Tier, responses based on user-selected text, professional tech tone; Constraints: Must use Spec-Kit Plus and Claude Code, fully deployable with working chatbot, provide all code/configurations, min 10 chapters with at least one interactive code example each; Success criteria: Book deployable on GitHub Pages, chatbot answers questions reliably, all code works as expected, user testing confirms clarity and functionality.
labels: [constitution, setup]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
 - .specify/memory/constitution.md
 - .specify/templates/plan-template.md
tests:
 - 
---

## Prompt

/sp.constitution /sp.constitution Project: AI/Spec-Driven Book Creation with RAG Chatbot; Core principles: Accuracy using Spec-Kit Plus and Claude Code, clarity for tech-savvy readers, reproducibility of all code/examples, interactivity via embedded RAG chatbot; Key standards: Verified sources only, Docusaurus structure, deployable to GitHub Pages, chatbot uses OpenAI Agents/ChatKit SDKs, FastAPI backend, Neon Serverless Postgres DB, Qdrant Cloud Free Tier, responses based on user-selected text, professional tech tone; Constraints: Must use Spec-Kit Plus and Claude Code, fully deployable with working chatbot, provide all code/configurations, min 10 chapters with at least one interactive code example each; Success criteria: Book deployable on GitHub Pages, chatbot answers questions reliably, all code works as expected, user testing confirms clarity and functionality.

## Response snapshot

I have created the project constitution and updated the relevant templates.

*   **New Constitution**: Created `.specify/memory/constitution.md` with version 1.0.0, defining 7 core principles for the project.
*   **Template Updates**: Updated `.specify/templates/plan-template.md` to include a checklist based on the new constitution.
*   **Suggested Commit Message**: `docs: establish v1.0.0 constitution for AI/Spec-Driven Book`

## Outcome

- ✅ Impact: {{OUTCOME_IMPACT}}
- 🧪 Tests: {{TESTS_SUMMARY}}
- 📁 Files: {{FILES_SUMMARY}}
- 🔁 Next prompts: {{NEXT_PROMPTS}}
- 🧠 Reflection: {{REFLECTION_NOTE}}

## Evaluation notes (flywheel)

- Failure modes observed: {{FAILURE_MODES}}
- Graders run and results (PASS/FAIL): {{GRADER_RESULTS}}
- Prompt variant (if applicable): {{PROMPT_VARIANT_ID}}
- Next experiment (smallest change to try): {{NEXT_EXPERIMENT}}
