---
name: mcpfs full-stack integration
overview: Sunpool agents + Drawing/CAD on ComfyUI/mcpfs/ZenStack, plus Glass/staff chatbot NomadWorks delegation — emit task-template workflow syntax and dispatch via product_manager / workflow_runner (CodeNomad PMA pattern) for document oversight and generator orchestration.
todos:
  - id: zenstack-persist-auth
    content: "Extend schema.zmodel — Role.PTO, StudioDocument(+Version), DrawingArtifact, ComfyJob, BlueprintPack, AgentConversation/Message, NomadTask; policies + migrate"
    status: pending
  - id: nomadworks-chat-dispatch
    content: "Chatbot intent→NomadWorks task MD (task-template syntax); MCP nomad_task_*; staff dispatch to PMA/workflow_runner; docs/generator slices"
    status: pending
  - id: sunpool-agent-mcp
    content: "sunpool-agent MCP — ZenStack auth gates; include nomad_task_draft/dispatch/status"
    status: pending
  - id: wire-chat-voice
    content: "Glass chat/voice — Q&A hot path; staff/signed-in document-oversight intents emit tasks (visitor cannot dispatch)"
    status: pending
  - id: sme-agents
    content: "Engineering + construction SME — STAFF packs; can propose tasks to PMA"
    status: pending
  - id: compliance-blueprints
    content: "Compliance packs as BlueprintPack + StudioDocument; pack_put; docs-slice tasks for oversight"
    status: pending
  - id: pto-role-spec
    content: "PTO Role + FR/TR; oversight + task dispatch for drawing/CAD/doc packs"
    status: pending
  - id: drawing-blueprint-agent
    content: "Drawing Assistant + page — Comfy/CAD; complex gens spawn NomadWorks tasks when multi-agent"
    status: pending
  - id: cad-interchange
    content: "CAD IR + cad_* MCP; DXF/IFC/DWG"
    status: pending
  - id: cad-from-sources
    content: "Generate IR from image/PDF/MD+Mermaid; persist versions"
    status: pending
  - id: comfy-workflows-nodes
    content: "ComfyUI /Users/alexshapiro/ComfyUI — workflows/nodes; ComfyJob rows"
    status: pending
  - id: mcpfs-artifacts
    content: "mcpfs pack/job paths + tasks/ mirror for NomadTask.taskPath; promote MediaAsset"
    status: pending
  - id: directory-tenant
    content: "tenants/{organisationId}/... + org tasks queue; ZenStack tenant filter"
    status: pending
  - id: dataset-rag
    content: "KnowledgeSourceKind extensions; eval gates"
    status: pending
  - id: ollama-pto-runtime
    content: "Ollama qwen4:35b-a3b Modelfiles for staff agents"
    status: pending
  - id: mcpfs-loi-tree
    content: "Kiri mcpfs mount; health optional"
    status: pending
  - id: verify-agents
    content: "Policy + NomadWorks draft/dispatch gates; Glass visitor cannot nomadflow; staff can"
    status: pending
  - id: deferred-platform
    content: "Defer CodeNomad Catalog UI mega-build, native .rvt, Qwen4-Max fine-tune"
    status: pending
isProject: false
---

# Sunpool agents, PTO, Drawing Blueprint Assistant, mcpfs (plan)

## Goal

1. **Glass chat/voice**, **engineering/construction SME**, **compliance blueprints creator**, **PTO** on shared `sunpool-agent` MCP + mcpfs LOI packs.
2. **Drawing Blueprint Assistant + drawing page** — ComfyUI + CAD interchange (DXF/DWG/IFC) and generate-from image/PDF/Markdown+Mermaid.
3. **NomadWorks delegation from the chatbot** — same structured **task-template / workflow task syntax** CodeNomad **`product_manager`** uses to orchestrate **document oversight** (`slice: docs` / BA) and **generator orchestration** (`workflow_runner` / `nomadflow_*`), so staff chat can draft → dispatch → track work like the PMA.
4. PTO/construction model path: RAG-first; Ollama **`qwen4:35b-a3b`**.
5. Multi-tenant ZenStack + mcpfs directory + RAG indexing.

Canonical app: [`/Users/alexshapiro/sunpooltech`](/Users/alexshapiro/sunpooltech). Align KB1/KB2 corpus→eval→fine-tune gates.

**ComfyUI integration root (locked):** [`/Users/alexshapiro/ComfyUI`](/Users/alexshapiro/ComfyUI) — runtime, allowlisted workflow files, and `custom_nodes/sunpool-blueprint/` (or equivalent). Default API `http://127.0.0.1:8188` (TattooApp `IMAGE_ENDPOINT_URL` / Kiri `host.docker.internal:8188` when sunpool-web runs in Docker). Comfy Cloud is not the primary target for this slice.

**Persistence SSOT (locked):** [`/Users/alexshapiro/sunpooltech/zenstack/schema.zmodel`](/Users/alexshapiro/sunpooltech/zenstack/schema.zmodel) (ZenStack v3 + `@zenstackhq/plugin-policy`). mcpfs holds pack/job **files**; Postgres holds **authoritative metadata, authz, versions, and RAG embeddings**. Dual-write: create/update DB row ↔ path under `tenants/{organisationId}/…`.

---

## ZenStack v3 — current state and required extensions

Evidence from schema review ([ZenStack v3 schema map](ed77a390-67a3-47cd-9f48-703570d11cf4)): 52 models, 40 enums; tenant = `Organisation`; `auth()` = `AuthInfo { id, role, organisationId, email }`.

### What already works (reuse)

| Piece | Role in solution |
|---|---|
| `Organisation` | Multi-tenant root — maps 1:1 to mcpfs `tenants/{organisationId}` |
| `User` + `Role` + `Session`/`AuthToken` | Human auth (magic-link); Session/AuthToken deny-all to policy client — keep |
| Org-scoped `@@allow` pattern | Staff: `auth().role != 'CLIENT' && auth().organisationId == organisationId`; SUPER_ADMIN escape |
| `KnowledgeDocument` / `KnowledgeChunk` + `KnowledgeAudience` | Glass/SME RAG (`VISITOR`/`STAFF`/`INTERNAL`); `vector(1024)` bge-m3 |
| `MediaAsset` (`DRAWING`/`DIAGRAM`/`DOCUMENT` …) | Promote target for Comfy/CAD outputs (signed `storageKey`) |
| `Project` / portal models | Optional FK from drawing/CAD artifacts to portfolio or client delivery |

### Gaps vs this architecture (must add)

| Gap | Impact |
|---|---|
| No `Role.PTO` | Cannot gate oversight tools in ZenStack |
| No `StudioDocument` / versions | No DB register for packs, IR, compliance blueprints |
| No `DrawingArtifact` / CAD job meta | Drawing page import/export not durable across deploys |
| No `ComfyJob` | No lease/queue/status for TattooApp-style worker |
| No `BlueprintPack` | Compliance LOI packs only on disk |
| No `AgentConversation` / `AgentMessage` | Glass/staff agent history stuck in `localStorage` |
| `AssetChannel` enum unused | Promote path cannot tag WEB/PRINT/… channel |
| `KnowledgeSourceKind` lacks studio/IR/pack | Cannot embed IR/pack summaries into one store cleanly |

### Auth / authorization seam (locked)

```mermaid
flowchart TB
  Browser[Browser Glass or staff]
  Auth[web auth Session sets AuthInfo]
  MCP[sunpool-agent MCP]
  ZS[ZenStack policy client]
  FS[mcpfs path allowlist]
  Browser --> Auth
  Auth -->|"id role organisationId"| MCP
  Auth --> ZS
  MCP -->|"tool + orgId"| ZS
  MCP -->|"packPath under tenants/orgId"| FS
  ZS --> PG[(Postgres)]
  FS --> Vol[Kiri volume]
```

**Rules:**

1. MCP **never** trusts client-supplied `organisationId`; take from `AuthInfo` (visitor Glass uses studio org + VISITOR audience only).  
2. Every staff tool requires ZenStack-allowed read/write on the backing row **before** FS mutate.  
3. `CLIENT` / anonymous: no `ComfyJob`, no CAD export queue, no STAFF packs.  
4. `PTO` (+ `ADMIN`) oversight: promote/reject/delete on Drawing/Comfy/StudioDocument.  
5. `TECHNICAL_REVIEWER` / `PROJECT_MANAGER`: create/update drawings & IR; not platform SUPER_ADMIN.  
6. Keep existing Knowledge/Media public-read gates for published VISITOR content.

### Schema changes to implement (in `schema.zmodel`)

**Enums**

- Add `PTO` to `Role`.  
- Add `StudioDocumentKind`: `LOI_PACK | DRAWING_IR | DRAWING_SHEET | CAD_IMPORT | CAD_EXPORT | COMPLIANCE_BLUEPRINT | CONTEXT_PACK`.  
- Add `StudioDocumentStatus`: `DRAFT | IN_REVIEW | APPROVED | PUBLISHED | REJECTED | ARCHIVED` (or reuse `PublicationStatus` where identical).  
- Add `ComfyJobStatus`: `QUEUED | RUNNING | SUCCEEDED | FAILED | CANCELLED | EXPIRED`.  
- Extend `KnowledgeSourceKind` with `STUDIO_DOC | DRAWING_IR_SUMMARY | BLUEPRINT_PACK`.  
- Wire unused `AssetChannel?` onto `MediaAsset`.

**Models (Organisation-scoped)**

| Model | Purpose | Auth sketch |
|---|---|---|
| `StudioDocument` | Register for mcpfs pack (`packPath`, `kind`, `audience`, `status`, optional `projectId`, `mediaAssetId`, `currentVersionId`) | Public read if `PUBLISHED`+`VISITOR`; staff read org; write ADMIN\|PTO\|PM\|TECHNICAL_REVIEWER\|EDITOR; delete ADMIN\|PTO |
| `StudioDocumentVersion` | Immutable versions (`version`, `contentHash`, optional `irJson`/pointer, `storageKey`) | `check(document, read/update)` |
| `DrawingArtifact` | Drawing-page working set (`sourceKind`, `irPath`, `sheetPath`, links to StudioDocument) | Staff ≠ CLIENT org; write ADMIN\|PTO\|PM\|TECHNICAL_REVIEWER |
| `ComfyJob` | Queue (`workflowId`, `promptId`, `status`, `jobPath`, `manifestJson`, `leasedUntil`, `createdById`) | Staff roles incl. PTO; **no** visitor/CLIENT |
| `BlueprintPack` | Compliance/LOI pack index (`loiTier`, `packPath`, `digestSha256`) | Same visitor/staff split as Knowledge |
| `AgentConversation` | Persisted agent threads (`agentKind`: glass\|sme\|pto\|drawing\|compliance) | Owner user or ADMIN/PTO; Glass visitor policy TBD |
| `AgentMessage` | Turns + `citationsJson` | `check(conversation, …)` |
| `NomadTask` | Chat-emitted NomadWorks task register (`taskId`, `taskPath`, `complexity`, `track`, `slice`, `status`, `assignedTo`, `conversationId?`, `dispatchSessionId?`) | Staff ≠ CLIENT create/read org; dispatch ADMIN\|PTO\|PM\|EDITOR; visitor **deny** create/dispatch |

**Relations:** add reverse collections on `Organisation`, optional FKs to `User` / `Project` / `MediaAsset` / `AgentConversation`. Migrate via `zenstack/migrations/` + `db:migrate`.

**Policy tests required:** cross-tenant deny; CLIENT deny on ComfyJob; VISITOR Knowledge still readable; PTO can reject DrawingArtifact; SUPER_ADMIN escape remains with go-live TODO.

### Dual-write contract (DB ↔ mcpfs)

| Operation | DB | FS |
|---|---|---|
| `pack_put` / compliance save | Upsert `StudioDocument` + `StudioDocumentVersion` | Write under `packPath` |
| `cad_import` / `cad_export` | `DrawingArtifact` + version; optional `MediaAsset` on promote | `cad/imports|exports/` |
| `comfy_run` | Insert `ComfyJob` QUEUED | Create `comfy/jobs/{id}/` |
| `comfy` success | Job SUCCEEDED; optional promote | outputs/ then MediaAsset PutObject |
| `artifact_reject` | Status REJECTED | Move/mark queue; do not delete audit trail |
| Embed IR/pack summary | `KnowledgeDocument` sourceKind new + chunks | Source text from IR/MD extract |

Hash idempotency: `contentHash` / `digestSha256` mirror KnowledgeDocument pattern.

---

## NomadWorks chat delegation (PMA / document oversight / generator)

Evidence: [NomadWorks task syntax](e95d8b16-b499-4331-9400-5e992c3bdfe7). Canonical protocol — do **not** invent a parallel orchestrator.

| Artifact | Path |
|---|---|
| Task template | [`macmini/nomadworks-upstream/tasks/task-template.md`](/Users/alexshapiro/macmini/nomadworks-upstream/tasks/task-template.md) |
| Task model SSOT | [`starworld/docs/core/task_model.md`](/Users/alexshapiro/starworld/docs/core/task_model.md) |
| Dispatch matrix | [`starworld/docs/core/agent-dispatching.md`](/Users/alexshapiro/starworld/docs/core/agent-dispatching.md) |
| Ecosystem workflow policy | [`starworld/.nomadworks/policies/ecosystem-workflow.md`](/Users/alexshapiro/starworld/.nomadworks/policies/ecosystem-workflow.md) |
| PMA (orchestrator) | [`starworld/.nomadworks/agents/product_manager.md`](/Users/alexshapiro/starworld/.nomadworks/agents/product_manager.md) (+ sunpooltech `.nomadworks/agents/product_manager.md`) |
| Workflow Runner | [`starworld/.nomadworks/agents/workflow_runner.md`](/Users/alexshapiro/starworld/.nomadworks/agents/workflow_runner.md) |

**Capability map (owner language → NomadWorks)**

| Desired capability | NomadWorks mechanism |
|---|---|
| Document oversight | `track: spec` or `slice: docs` → BA (Document Steward) + PMA docs closure; outputs → `StudioDocument` / knowledge PAGE |
| Generator orchestrator | PMA → `nomadflow_run_workflow` / `Task` → `workflow_runner` + specialists (dev/QA/…) for multi-step generation pipelines (drawings, packs, CAD) |
| Chatbot performs similar capabilities | Staff Glass/SME/PTO **emit** valid task files + **dispatch** to PMA path; chatbot does **not** self-implement as PMA |

### Structured task syntax (locked)

Chat-emitted tasks MUST match NomadWorks frontmatter + body contract:

```yaml
---
id: TASK-YYYY-MM-DD-<slug>
title: "Short description"
complexity: tiny|standard|complex
track: implementation|investigation|spec
slice: foundation|core|logic|ui|polish|qa|docs
status: todo
assigned_to: product_manager
scr: null
parent: null
organisation_id: <Organisation.id>
conversation_id: <AgentConversation.id optional>
---
```

Required body: `# Task:…`, `## Task Routing`, numbered `## Acceptance Criteria` (AC-1…), documentation impact (product/technical or explicit none). Complex parallel work may add fenced `## Scope Contract` YAML ([workflow-scope-contract](file:///Users/alexshapiro/starworld/docs/core/workflow-scope-contract.md)).

### Dispatch flow

```mermaid
flowchart TB
  Chat[Glass or staff chatbot]
  Intent[Intent classifier Q and A vs workflow]
  Draft[nomad_task_draft emit MD]
  Row[NomadTask + mcpfs or tasks/todo]
  PMA[product_manager CodeNomad]
  WR[workflow_runner nomadflow]
  Spec[BA docs or specialists]
  Art[StudioDocument MediaAsset packs]
  Chat --> Intent
  Intent -->|"Q and A"| RAG[kb_search /api/context]
  Intent -->|"oversight or generate"| Draft
  Draft --> Row
  Row -->|"nomad_task_dispatch staff only"| PMA
  PMA -->|"tiny standard Task"| Spec
  PMA -->|"complex nomadflow_run_workflow"| WR
  WR --> Spec
  Spec --> Art
```

**Gates**

1. **Visitor Glass:** may **draft** a request ticket (optional, queued for staff) but **cannot** `nomad_task_dispatch` / `nomadflow_*`.  
2. **Staff** (ADMIN, PTO, PM, EDITOR, TECHNICAL_REVIEWER): draft + dispatch after ZenStack allow.  
3. Preflight: mirror PMA rule — run delegation preflight before spawn when dispatching into CodeNomad (`bun scripts/nomadworks-delegation-preflight.ts` where available in sunpool/starworld toolchain).  
4. Specialist without task file **must refuse** (NomadWorks law).  
5. PMA remains sole closer; chatbot only proposes/tracks status via `nomad_task_status`.

### MCP tools

| Tool | Who | Purpose |
|---|---|---|
| `nomad_task_draft` | Staff (+ optional visitor propose) | Classify intent → write task MD from template; upsert `NomadTask` |
| `nomad_task_validate` | Staff | Check frontmatter enums, ACs present, org path |
| `nomad_task_dispatch` | Staff oversight roles | Hand off to CodeNomad PMA / `nomadflow_run_workflow` with `task_path` |
| `nomad_task_status` | Staff | Read `NomadTask.status` + evidence path if any |
| `nomad_task_list` | Staff | Org-scoped open tasks linked to conversations |

### Chat UX

- Detect phrases like “generate compliance pack”, “oversee drawing register”, “create SCR/task for …” → offer **Create NomadWorks task** card.  
- Show complexity/track/slice preview; user confirms ACs before dispatch.  
- Voice: same after STT; do not block TTS on dispatch (async).  
- Status replies cite `TASK-…` id and link to staff task queue / mcpfs path.

### FR / TR — NomadWorks chat

| ID | Requirement |
|---|---|
| FR-NW-01 | Staff chatbot can draft a NomadWorks task file conforming to task-template syntax |
| FR-NW-02 | Staff can dispatch drafted tasks to PMA/workflow_runner path used by CodeNomad |
| FR-NW-03 | Document-oversight intents map to `slice: docs` / `track: spec` and BA/PMA docs protocol |
| FR-NW-04 | Multi-step generator intents (drawing/CAD/pack) map to `complex` + `nomadflow` when needed |
| FR-NW-05 | Visitor cannot dispatch; optional propose-only queue |
| FR-NW-06 | Task status visible in conversation via `NomadTask` |
| TR-NW-01 | Template SSOT = upstream task-template + task_model enums |
| TR-NW-02 | `NomadTask.taskPath` under org-scoped `tasks/todo/` or mcpfs `tenants/{org}/tasks/` |
| TR-NW-03 | Dispatch records `dispatchSessionId`; failures leave task `blocked` with reason |
| TR-NW-04 | No second orchestrator agent inside Glass — reuse product_manager / workflow_runner |

---

## Agent suite (roles)

| Agent | Audience | Primary job |
|---|---|---|
| Glass chat/voice | VISITOR | Briefing, attach UX; optional MCP enrichment; **no** NomadWorks dispatch |
| Glass/staff chatbot | STAFF | Q&A + **NomadWorks draft/dispatch** for oversight & generator orchestration |
| Engineering SME | STAFF | Engineering packs; may propose/dispatch tasks |
| Construction SME | STAFF | Construction packs; may propose/dispatch tasks |
| PTO | STAFF | Doc control + drawing/CAD oversight + task dispatch |
| Compliance blueprints creator | COMPLIANCE | Pack authoring; docs-slice tasks for oversight |
| **Drawing Blueprint Assistant** | STAFF (+ PTO) | Comfy + CAD; complex pipelines via NomadWorks |
| **product_manager** (external) | Ops | Sole orchestrator — closes workflows (CodeNomad/NomadWorks) |
| **workflow_runner** (external) | Ops | Executes complex task lifecycles when PMA dispatches |

```mermaid
flowchart LR
  subgraph agents [Agents]
    Glass[Glass]
    SME[SME]
    PTO[PTO]
    Comp[Compliance]
    Draw[Drawing Blueprint Assistant]
  end
  subgraph mcp [sunpool-agent MCP]
    Packs[pack and kb tools]
    ComfyTools[comfy_run watch download]
    DrawTools[drawing_breakdown register]
  end
  subgraph runtime [Runtime]
    Ollama[qwen4:35b-a3b]
    Comfy[ComfyUI workflows and custom nodes]
    Fuse[mcpfs tenant LOI and artifacts]
    Pg[pgvector bge-m3]
  end
  Glass --> Packs
  SME --> Packs
  PTO --> Packs
  Comp --> Packs
  Draw --> ComfyTools
  Draw --> DrawTools
  Draw --> Packs
  ComfyTools --> Comfy
  Comfy --> Fuse
  Packs --> Fuse
  Packs --> Pg
  Draw --> Ollama
```

---

## Model reality (locked)

| Name | Use |
|---|---|
| Qwen4-Max API | Teacher / synthesis only — **not** fine-tunable, not Ollama weights |
| Ollama `qwen4:35b-a3b` | Staff PTO/SME/Drawing agent runtime (+ gated LoRA) |
| `bge-m3` | Sole embedder; one pgvector store |
| Local [`/Users/alexshapiro/ComfyUI`](/Users/alexshapiro/ComfyUI) (`:8188`) | Blueprint **graph** generation; custom nodes; vision breakdown — primary GPU runtime |

Facts → RAG. Role/tool discipline → Modelfile + MCP. Images/sheets → Comfy workflows, not LLM pixel invention in chat.

---

## Drawing Blueprint Assistant (TattooApp + overlay patterns)

Evidence from [Find tattooapp ComfyUI](59039a1d-c4c7-4d2f-868e-dfefd3857aa9): product code at [`starworld/TattooApp/TattooApp`](file:///Users/alexshapiro/starworld/TattooApp/TattooApp) — not under TOOLS. Overlay SPEC remains secondary reference for validation gates.

### Locked architecture (copy TattooApp product shape)

| Layer | TattooApp today | Sunpool Drawing Assistant |
|---|---|---|
| Provider | `GenerationProvider` (`generate` / `edit` → `Buffer[]`); Comfy via [`comfyImages.ts`](file:///Users/alexshapiro/starworld/TattooApp/TattooApp/src/server/providers/comfyImages.ts) | Same interface; Comfy swappable with fake/cloud later |
| Submit path | `POST /prompt` → poll `/history/{id}` → `/view` PNG buffers; edit uses `/upload/image` | Same REST against **`/Users/alexshapiro/ComfyUI`** on `:8188` (`IMAGE_ENDPOINT_URL`) |
| Durability | Worker → PutObject tenant storage; Comfy `input/`/`output/` ephemeral | Stage mcpfs `comfy/jobs/{id}/` then promote MediaAsset; **never** use `ComfyUI/output/` as SSOT (ephemeral staging only) |
| Prompt compile | Brief gate / `compilePrompt` before provider | Compile structured sheet spec before provider |
| Sync vs async | Sync probes; **async worker** for product | Sync smoke only; Drawing/PTO = queued jobs + reaper |
| MCP in TattooApp | KB only — not Comfy | Sunpool `comfy_*` / `artifact_*` on `sunpool-agent` |
| Workflows on disk | Inlined SDXL in TS | Allowlisted API JSON / recipes live under **`/Users/alexshapiro/ComfyUI`** (e.g. `blueprints/` or dedicated `sunpool_workflows/`) + mirrored allowlist refs on mcpfs `comfy/workflows/` |
| Custom nodes | None in TattooApp | Install under **`/Users/alexshapiro/ComfyUI/custom_nodes/sunpool-blueprint/`** only when adapter templates insufficient |

Also keep overlay SPEC rules: validate in adapter before submit. **Graphics and CAD interchange ship in the same product slice** (CAD via structured IR, not by asking Comfy to emit `.rvt` bytes).

### What Comfy vs CAD pipeline will and will not do

| In scope | Out of scope (deferred) |
|---|---|
| Graphical sheets via Comfy (PNG/PDF pages, schematics, title-block composites) | Guaranteed code-stamped / PE-sealed construction docs |
| Vision **breakdown** → structured Drawing IR | Treating Comfy as Autodesk Revit/AutoCAD replacement as SoR |
| **Import** DXF (primary), DWG (via converter), IFC (Revit-oriented) → IR + preview pages | Perfect round-trip of every proprietary Revit family / DWG proxy |
| **Export** IR → DXF (+ DWG converter), IFC for open in Revit; download from drawing page | Native binary `.rvt` write without Autodesk/Revit API host (Phase later: optional Revit add-in) |
| **Generate CAD/IR from** image, PDF page(s), Markdown+Mermaid spec docs | Mermaid as lossless floor-plan CAD (mermaid is schematic — map to IR with explicit scale/units assumptions) |
| Agent + drawing-page oversight on mcpfs | Mounting Comfy `output/` or raw MinIO as MCP |

Sunpool drawings = PDF + page images ([`schema.ts`](file:///Users/alexshapiro/sunpooltech/web/src/lib/content/schema.ts)) — raster side stays that shape; CAD files are sibling artifacts on the same drawing pack.

### CAD interchange + generate-from sources (locked)

**Canonical model:** `DrawingIR` JSON (units, layers, entities: line/poly/arc/text/hatch/block-ref, optional spaces/levels for IFC). All import/export and generate-from paths go through IR.

```mermaid
flowchart LR
  subgraph inputs [Inputs]
    DXF[DXF DWG]
    IFC[IFC from Revit]
    Img[Image]
    PDF[PDF]
    MD[Markdown Mermaid]
  end
  IR[DrawingIR]
  subgraph outs [Outputs]
    DXFo[DXF DWG]
    IFCo[IFC for Revit]
    Pages[PDF page images]
  end
  DXF --> IR
  IFC --> IR
  Img -->|"Comfy vision + agent"| IR
  PDF -->|"page raster + vision"| IR
  MD -->|"mermaid parse + LLM structure"| IR
  IR --> DXFo
  IR --> IFCo
  IR -->|"Comfy sheet compose"| Pages
```

| Format | Import | Export | Library / ops note |
|---|---|---|---|
| **DXF** | Yes — primary AutoCAD path | Yes — primary | `ezdxf` (or equiv) server-side |
| **DWG** | Yes — convert DWG→DXF then IR | Yes — IR→DXF→DWG when converter available | ODA File Converter / licensed path; if converter missing, export DXF + clear UI message |
| **IFC** | Yes — Revit-oriented BIM interchange | Yes — open/link in Revit | `ifcopenshell`; map IR spaces/walls/slabs subset for pool/AEC sheets |
| **`.rvt`** | Via user export to IFC/DWG from Revit (documented) | Not direct binary in v1 | Optional later: Revit API add-in consuming IFC/IR |
| **Image / PDF** | Rasterize PDF pages; vision→IR (+ human confirm) | N/A (export CAD or composed PDF sheets) | Comfy breakdown workflows + IR refine |
| **Markdown + Mermaid** | Parse fenced `mermaid` + prose constraints (scale, units, layer legend) → IR | Export IR + regenerated MD summary | Mermaid types: flowchart / C4-ish / sequence for process; **geometry** from annotated mermaid or accompanying YAML front-matter (`units`, `scale`, `bounds`) |

**Drawing page UI (staff):** Import (DXF/DWG/IFC/PDF/image/MD) → preview + IR editor/summary → Export (DXF/DWG/IFC/PDF pages). Agent can drive same ops via MCP.

### Comfy surface (provider + workflows + nodes)

| Artifact | Mechanism | Notes |
|---|---|---|
| `BlueprintImageProvider` | Port TattooApp provider interface | `generate` / `edit` / optional `breakdown`; returns buffers + sidecar meta |
| `wf_blueprint_sheet_compose` | Allowlisted API workflow (file or compiled recipe) | Title block + plan raster + notes |
| `wf_blueprint_diagram_gen` | Workflow / recipe | Schematic from structured JSON |
| `wf_drawing_breakdown` | Vision + text nodes | Page image → markdown/JSON breakdown |
| `wf_revision_cloud` | Workflow | Revision markers on sheet |
| `SunPoolTitleBlock` / `SunPoolLayerLegend` | Custom nodes (V3) **only if** adapter insufficient | Path: [`ComfyUI/custom_nodes/sunpool-blueprint/`](file:///Users/alexshapiro/ComfyUI/custom_nodes); not inside Next bundle |
| Queue worker | Mirror TattooApp `generationService` + `worker/jobs/generate.ts` | Claim/lease/reap; manifest; promote |
| Adapter | Validate sheet size, DPI, meta, tenant | Reject before `/prompt`; endpoint = local ComfyUI |

### MCP tools for Drawing + Comfy oversight

| Tool | Who | Purpose |
|---|---|---|
| `comfy_workflow_list` | Drawing, PTO | Allowlisted workflow ids |
| `comfy_run` | Drawing | Enqueue validated job → `jobId` (async; not sync GPU in MCP request) |
| `comfy_watch` / `comfy_status` | Drawing, PTO | Status until terminal |
| `comfy_cancel` | Drawing, PTO | Cancel / abandon lease |
| `comfy_download` | Drawing | Materialize outputs into mcpfs job dir (from buffers/storage keys) |
| `drawing_breakdown` | Drawing, Eng SME | Vision/PDF → breakdown + optional IR draft |
| `cad_import` | Drawing, PTO | Upload DXF/DWG/IFC → IR under tenant `cad/` |
| `cad_export` | Drawing, PTO | IR → DXF/DWG/IFC download path |
| `cad_from_image` / `cad_from_pdf` | Drawing | Queue vision→IR (+ optional Comfy assist) |
| `cad_from_markdown` | Drawing | Parse MD+Mermaid (+ front-matter) → IR |
| `artifact_list` / `artifact_promote` / `artifact_reject` | PTO, Drawing | Oversight; promote MediaAsset / register |
| `pack_*` / `kb_search` / `asset_get` | Shared | Context + store |

**Ops:** Primary runtime = [`/Users/alexshapiro/ComfyUI`](/Users/alexshapiro/ComfyUI) on `:8188`. Containers reach it via `IMAGE_ENDPOINT_URL=http://host.docker.internal:8188` (TattooApp/Kiri pattern). Partner/cloud Comfy nodes are secondary and need spend consent.

### FR / TR — Drawing Blueprint Assistant

| ID | Requirement |
|---|---|
| FR-DRAW-01 | Staff Drawing (or PTO) can request sheet/diagram gen with project + sheet meta |
| FR-DRAW-02 | Every gen/CAD job writes `jobs/{jobId}/manifest.json` + tenant mcpfs outputs; promote MediaAsset |
| FR-DRAW-03 | Breakdown / generate-from yields structured outline or IR with cites; no invented standards |
| FR-DRAW-04 | PTO approve/reject/promote into drawing register / MediaAsset |
| FR-DRAW-05 | Glass never triggers Comfy/CAD jobs or staff artifact queues |
| FR-DRAW-06 | Drawing page **import** DXF, DWG, IFC, PDF, image, Markdown+Mermaid |
| FR-DRAW-07 | Drawing page **export** DXF (always), DWG when converter present, IFC for Revit, PDF page set |
| FR-DRAW-08 | Agent can run same import/export/generate-from via MCP with tenant isolation |
| TR-DRAW-01 | Comfy provider REST against `/Users/alexshapiro/ComfyUI` |
| TR-DRAW-02 | Async worker for Comfy and CAD convert jobs; allowlisted workflows only |
| TR-DRAW-03 | Workflows/custom nodes in local ComfyUI repo |
| TR-DRAW-04 | Raster artifacts match sunpool drawing schema; Comfy disk ephemeral |
| TR-DRAW-05 | Timeout, cancel, reaper; failures in manifest |
| TR-DRAW-06 | All CAD paths through `DrawingIR`; DXF via `ezdxf`; IFC via `ifcopenshell` |
| TR-DRAW-07 | DWG only through documented converter; degrade to DXF with explicit status |
| TR-DRAW-08 | Markdown+Mermaid requires units/scale (front-matter or prompts); reject ambiguous geometry-only mermaid without scale |

---

## PTO + other roles (summary)

| Responsibility | Agent | Store/MCP |
|---|---|---|
| Visitor briefing | Glass | VISITOR kb / packs |
| Eng / construction detail | SME | STAFF packs |
| Compliance packs | Creator | `loi/compliance` |
| Doc control + oversight of drawing artifacts | **PTO** | `pto_*` + `artifact_*` |
| Graphical + CAD import/export + generate-from | **Drawing Assistant + page** | `comfy_*` + `drawing_*` + `cad_*` |

PTO FR/TR from prior revision remain binding (FR-PTO-01…07, TR-PTO-01…07).

---

## Directory + multi-tenant (chosen)

Tenant = Organisation; LOI under tenant; drawings/comfy under staff.

```text
/mnt/mcp/sunpool/
  tenants/{organisationId}/
    loi/
      visitor/
      staff/
        engineering/
        construction/
        pto/
          projects/{projectId}/register|correspondence|as-built/
        drawings/
          projects/{projectId}/
            sources/                   # images, PDF pages, MD+Mermaid specs
            breakdowns/
            sheets/                    # composed blueprint graphics
            ir/                        # DrawingIR JSON (canonical)
        cad/
          projects/{projectId}/
            imports/                   # original DXF/DWG/IFC
            exports/                   # generated DXF/DWG/IFC
      compliance/blueprints/{blueprintId}/
    comfy/
      workflows/
      jobs/{jobId}/
        manifest.json
        inputs/
        outputs/
      queue/
    tasks/
      todo/                            # NomadWorks task MD (chat-emitted)
      done/
      blocked/
    datasets/pto-sft|pto-rag-eval|drawing-eval|cad-ir-eval/
  _shared/loi/staff/drawings/templates/
  _shared/cad/layer-standards/
  _shared/nomadworks/
    task-template.md                   # vendored copy of upstream template
```

Alternatively mirror sunpooltech repo `tasks/todo/` for CodeNomad-native dispatch (preferred when PMA runs in sunpooltech worktree); mcpfs path remains the multi-tenant mirror + `NomadTask.taskPath` SSOT in DB.

**Authz:** MCP uses ZenStack `AuthInfo` (`organisationId` + `Role`); path allowlist `tenants/{organisationId}/…` must match row `packPath`/`jobPath`. Comfy/CAD queues never readable by CLIENT/visitor.

---

## RAG / indexing / performance

| Content | Home |
|---|---|
| SOP / PTO text | KnowledgeChunk + STAFF embed |
| Breakdown JSON + DrawingIR + sheet meta | mcpfs + selective embed of text/IR summaries |
| Raster sheets / PDFs / CAD binaries | mcpfs → promote MediaAsset (signed); **no** raw bucket mount |
| Mermaid/MD specs | `drawings/.../sources/*.md` + IR; embed prose + IR summary |
| Comfy workflows | local ComfyUI repo + mcpfs allowlist refs |

Query path Drawing: `pack_get` known sheet → else `kb_search` → else `drawing_breakdown` job. Glass: unchanged `/api/context` hot path.

---

## Implementation sequence

1. **ZenStack:** models incl. `NomadTask` + `Role.PTO`; migrate; policy tests.  
2. Vendor task-template into sunpooltech; wire intent→draft validator.  
3. MCP: `pack_*`, `kb_search`, `nomad_task_*` with `$setAuth`.  
4. Staff chatbot: draft/dispatch UX; visitor propose-only.  
5. PMA/workflow_runner handoff from sunpooltech CodeNomad (document oversight + generator paths).  
6. Tenant LOI + comfy/cad/tasks trees on mcpfs.  
7. SME + PTO + compliance packs (`StudioDocument`/`BlueprintPack`).  
8. ComfyUI provider + `ComfyJob`; DrawingIR + `cad_*`.  
9. Drawing page import/export + generate-from sources.  
10. Promote MediaAsset; embed summaries; eval; LoRA only if gated.

---

## Success criteria

1. Glass visitor Q&A safe; cannot NomadWorks-dispatch or open Comfy/CAD queues.  
2. Staff chatbot drafts valid NomadWorks tasks and dispatches to PMA/`workflow_runner` for docs oversight and generator orchestration.  
3. ZenStack: `PTO` + `NomadTask` + studio/drawing/comfy models; tenant/CLIENT denials tested.  
4. MCP refuses when ZenStack denies; paths under `organisationId`.  
5. Packs dual-write `StudioDocument`/`BlueprintPack` ↔ mcpfs.  
6. Drawing Comfy + CAD IR round-trips; promote `MediaAsset`.  
7. One `bge-m3` store; no raw MinIO MCP; no parallel Glass-native orchestrator.

## Explicitly deferred

- CodeNomad Catalog mega-UI / broad non-Sunpool mounts  
- Replacing PMA with an in-Glass orchestrator agent  
- Native `.rvt` without Revit API host  
- Auto PE stamp / legal certification  
- Fine-tune Qwen4-Max; second vector store  
- Unallowlisted Comfy graphs  
- Lossless mermaid→geometry without units/scale  
- Visitor full NomadWorks dispatch
