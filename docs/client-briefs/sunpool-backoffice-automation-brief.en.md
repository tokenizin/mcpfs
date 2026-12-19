# SUN&POOL — Construction Back-Office Automation  
### Feature brief for client review (English)

**Prepared for:** Sunpool Technologies — internal construction operations  
**Product surface:** sunpool.tokenizin.com Glass agents + staff studio  
**Status:** Planned capability suite (implementation roadmap ready)

---

## Outcome in one sentence

Give Sunpool’s construction back office a **secure, multi-tenant AI operating layer** that helps staff **find, generate, oversee, and hand off project artifacts and compliance packs** — with chat/voice assistance — without exposing visitor clients to internal tools or inventing unverified technical claims.

---

## What we are implementing (high level)

### 1. Studio chat & voice (Glass)
- Visitor-safe briefing in chat and voice.
- Grounded answers from the curated knowledge base (local retrieval).
- Staff mode adds richer tools; visitors never reach Comfy/CAD or internal task dispatch.

### 2. Construction SME & PTO assistants
- **Engineering / construction SME** agents for working-level technical reference.
- **PTO (production & technical department) role** for document control, registers, technical drafts, and artifact oversight — aligned to how a PTO specialist supports production.

### 3. Compliance blueprint orchestration
- Author, version, and store **compliance / method packs** with clear access tiers (visitor / staff / compliance).
- Promote only after review — no automatic leak of staff detail to the public site.

### 4. Drawing Blueprint Assistant
- Graphical blueprint sheets and **drawing breakdown** (understand uploaded plans).
- Driven by **local ComfyUI** workflows (same operational pattern as TattooApp image jobs).
- **Import / export** AutoCAD-oriented **DXF** (DWG via converter when available) and Revit-oriented **IFC**.
- **Generate structured drawings** from image, PDF, or Markdown + Mermaid specification documents.

### 5. NomadWorks work orchestration from chat
- Staff chatbot can turn a request into a **structured NomadWorks task** (same template syntax CodeNomad’s product manager uses).
- Dispatch for **document oversight** and **multi-step generation** workflows — draft → assign → track — instead of ad-hoc chat-only work.

### 6. Secure persistence & tenancy
- Organisation-scoped database (ZenStack) for auth, versions, jobs, and registers.
- Fast file packs on curated storage (mcpfs); durable media via signed assets — **not** raw object-storage mounts.

---

## Russia market — deployment architecture

**Default:** data and inference on **local hardware** (studio GPU / Mac Studio / Kiri).  
**Optional hybrid:** Russian-region approved cloud APIs for overflow only — never the system of record for project packs.

### Step-by-step stack
1. **Embedded knowledge** — RU/EN corpus → chunks → local **bge-m3** → Postgres **pgvector**; visitor/staff audiences + publish gate.  
2. **mcpfs + MCP** — curated packs as a fast local tree; **sunpool-agent** tools (kb, packs, CAD, Comfy, NomadWorks); no raw S3 mounts.  
3. **Reasoning chat orchestrator** — local Ollama (e.g. **qwen4:35b-a3b**); retrieve first, optional MCP enrichment; staff may draft NomadWorks tasks; hybrid overflow to RU-region LLM if needed.  
4. **Graphical assistant orchestrator** — chat/voice → local **ComfyUI** jobs + mcpfs manifests; PTO promote/reject; optional RU GPU cloud only for capacity.  
5. **Voice** — same-origin STT/TTS proxies; local speech preferred; RU speech APIs optional; voice stays async vs Comfy/CAD.  
6. **Hosting** — local-first SoR; hybrid = same local packs + approved RU providers for overflow LLM/speech/GPU.

| Mode | When |
|---|---|
| Local-first | PTO packs, CAD IR, compliance drafts, maximum residency |
| Hybrid overflow | Local queue saturated; results still land in local packs after review |
| Not default | Full corpora to non-approved foreign regions; raw object storage as MCP |

---

## Benefits for construction back-office operations

| Benefit | What changes day-to-day |
|---|---|
| **Faster PTO throughput** | Registers, correspondence drafts, and pack lookups from one agent surface |
| **Fewer lost artifacts** | Versions, job manifests, and promote/reject oversight for drawings and packs |
| **Compliance discipline** | Separate LOI tiers; publish gate before visitor-facing knowledge |
| **CAD / BIM handoff** | DXF/IFC paths to work with AutoCAD/Revit ecosystems without replacing them as system of record |
| **Assisted automation** | Chat-initiated structured tasks for docs and generators — auditable, not free-form |
| **Lower risk** | Role-based access; visitors cannot run GPU/CAD queues or internal orchestration |
| **One knowledge spine** | Same retrieval stack for chat; staff packs for depth; no duplicate “shadow” databases |

---

## What this is not

- Not a full Revit/AutoCAD replacement.  
- Not automatic PE stamps or legal certification.  
- Not unsupervised public access to internal engineering detail.

---

## Expected value for Sunpool Technologies

Internal **assisted construction automation**: project artifacts and compliance orchestration stay inside Sunpool’s controlled tenancy, with agents that accelerate PTO and SME work while preserving the studio’s quality bar — **curated truth, reviewed publish, measurable oversight**.

---

*SUN&POOL · Confidential client brief · English*
