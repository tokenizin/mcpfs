## Learned User Preferences

- Use Kiri (`docker --context kiri`) as the mcpfs container runtime; do not fall back to Docker Desktop.
- Prefer a `kiri:mcpfs:*` package.json key family (via `scripts/kiri-mcpfs.sh`); do not add a separate `mcpfs:*` family.
- Keep the public Cloudflare surface `https://mcpfs.tokenizin.com` health-only (`/health`); no tool invoke, catalog listing, or MCP proxy on that hostname.
- Do not replace OpenCode native MCP with mcpfs until an explicitly gated later phase; mcpfs is additive (FS catalog / skills / curated mounts).
- Primary product goal: enable Sunpool Glass chat/voice and construction SME agents (PTO-style technical documentation, compliance blueprints, drawing assistant) with fast curated asset/document access via `sunpool-docs` MCP through mcpfs — not raw object storage.
- Delegate Glass chat long-running document and workflow work through NomadWorks/CodeNomad template workflow task syntax (product_manager / document-generator orchestrator protocol); do not invent a parallel task format.
- Client-facing Sunpool proposal HTML should follow the SSOT liquid-glass SunPoolTech layout and include EN and RU variants when requested.
- Russian-market architecture narratives should describe local-first or hybrid hosting (embedded LLM, KB, mcpfs, MCPs, chat/voice/graphical orchestrators) with optional Russia-region-approved providers.

## Learned Workspace Facts

- mcpfs is an MCP **client** that projects configured servers into a read-only Linux FUSE tree (`/mnt/mcp`); it is not an MCP server and should not be wrapped back as one.
- The FUSE sidecar runs on Kiri with a path-locked health HTTP probe on loopback `:9191`; CodeNomad/status should prefer local `:9191` / `mcpfs.kiri.local`, while public DNS must stay wired through starworld tunnel ingress SSOT with origin `http://127.0.0.1:9191`.
- Never mount raw MinIO/S3 (including tattoo MinIO or upload-widget origins) as MCP; never put `MINIO_ROOT_*` in mcpfs env — storage stays behind the curated `sunpool-docs` adapter (signed/proxied reads).
- Keep three retrieval engines separate: Hindsight (agent retain/recall memory), Glass KB (Ollama `bge-m3` + Postgres pgvector `/api/context`), and mcpfs (SSD-visible catalog/resources/skills facade). mcpfs does not replace Hindsight or pgvector.
- Phase 0 ships the Kiri FUSE platform + health-only `mcpfs.tokenizin.com`; Phases S1–S3 ship `sunpool-docs` MCP, versioned StudioDocument APIs, and Glass conversation attach/wire-up.
- Canonical Sunpool app lives in `/Users/alexshapiro/sunpooltech` (`sunpool-web` on `:9996` → `sunpool.tokenizin.com`); persistent entities and auth extend the ZenStack v3 `.zmodel` SSOT there.
- Local ComfyUI for Sunpool drawing-blueprint workflows lives at `/Users/alexshapiro/ComfyUI`; use tattooapp-style Comfy submit/watch/artifact patterns with curated storage behind adapters, not raw MinIO mounts.
- Drawing assistant scope includes Revit/AutoCAD interchange plus image, PDF, and markdown (including mermaid) specification inputs.
