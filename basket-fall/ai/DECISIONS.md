# Architectural Decision Log

## Format
Each decision: `YYYY-MM-DD` — **Title** — Status: [Proposed | Accepted | Deprecated | Superseded]

---

### 2026-06-08 — Project Structure Convention
**Status:** Accepted

**Context:** Need a scalable project layout that works for solo development and future team collaboration.

**Decision:** Use flat top-level directories (scenes/, scripts/, resources/, assets/) without pre-creating feature subfolders. Subdirectories within these are created only when a concrete feature requires them.

**Consequences:**
- + Minimal, clean, avoids empty abstractions
- + Easy to restructure as project grows
- - May require occasional reorganization as features accumulate

---

### 2026-06-08 — AI Documentation Hub
**Status:** Accepted

**Context:** AI-assisted development requires persistent context across sessions.

**Decision:** Centralize all AI-facing documentation in `ai/` with dedicated files for context, architecture, decisions, tasks, and design.

**Consequences:**
- + AI can bootstrap context from this directory alone
- + Human-readable and version-controlled
- - Requires discipline to keep documents current
