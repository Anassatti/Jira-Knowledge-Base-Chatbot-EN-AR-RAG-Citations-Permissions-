**Jira Knowledge Base Chatbot (EN/AR, RAG, Citations, Permissions)**

A private, bilingual (English + Arabic) knowledge base chatbot that answers employee questions using your Jira tickets as the single source of truth. It pulls and cleans issues from Jira (or a CSV/XLSX export), 
indexes them for hybrid retrieval (keyword + semantic embeddings), and returns grounded answers with ticket citations—respecting user permissions.
Built to be simple to deploy and easy to trust.

***Highlights**
Ask in natural language (EN/AR): “Resume CR”, “What are the fees?”, “ما هي الرسوم؟”

Grounded answers with sources: Each reply cites the exact Jira keys (e.g., SW-9491) and links to Jira.

Hybrid search: BM25 keyword + semantic embeddings + (optional) re-ranker.

Acronyms & typos: Handles CR → change request, pluralization, minor misspellings.

Attachments (OCR): Optional OCR of PDFs/images so content is discoverable.

Permissions-aware: Enforces Jira-based visibility (no leaks).

Bilingual UI + RTL: Arabic interface with right-side menu; English with left-side menu.

Two ingestion modes:

CSV/XLSX import (fastest to start)

Direct Jira Sync backend (secure token; webhooks for freshness)

