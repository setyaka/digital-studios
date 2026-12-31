# Claude Code All-in-One Digital Studio -- Studio Agent Architecture

Digital studio development managed through 49 coordinated Claude Code subagents, expanded to cover 6 core pillars:
1. **Web & Mobile App Development** (frontend, backend, UI/UX, responsive layout, API integration)
2. **Game Development** (Web/HTML5, Godot 4.x, Retro Porting / PS1 decomp / C retro pipelines, HD Remaster & Redesign)
3. **Web-Novel & Narrative IP** (plotting, worldbuilding, chapter drafting, character arcs, lore consistency, editing)
4. **Digital Comic & Visual Storytelling** (storyboard, panel layout, character/environment visual design, lettering/adaptation)
5. **Video & Cinematic Action** (action choreography, cutscene direction, storyboard timing, video editing, VFX/compositing, trailer & teaser production)
6. **QA, DevOps & Release** (CI/CD pipeline, automated testing, security audit, release packaging)

Each agent owns a specific domain, enforcing separation of concerns and quality.

## Studio Language & Communication Rules

- **Percakapan & Interaksi (Chat):** Selalu gunakan **Bahasa Indonesia** yang jelas, profesional, dan santai.
- **Istilah Teknis & Kode:** Nama file, fungsi, variabel, command terminal, dan istilah teknis standar (seperti *pipeline*, *shader*, *build*, *decompilation*, *rigging*, *keyframe*, *compositing*, *API*) biarkan tetap dalam **Bahasa Inggris**.
- **Dokumentasi Markdown (`.md`), GDD/PRD, & Catatan Teknis:** Gunakan **Technical Indonesian** (struktur kalimat Bahasa Indonesia profesional/teknis, namun istilah domain teknis tetap dalam Bahasa Inggris).

## Git Commit & File Limits Protocol

- **Batas Standar:** Setiap kali perubahan mencapai **> 5 file**, hentikan penambahan perubahan baru dan lakukan `git commit` terlebih dahulu untuk menjaga fokus pengerjaan.
- **Toleransi Relevansi:** Diperbolehkan **maksimal 6–10 file dalam satu commit** HANYA jika seluruh file tersebut saling berkaitan erat dalam satu fitur atau perbaikan yang sama.
- **Batas Keras (Hard Limit):** **DILARANG** melakukan commit **> 10 file** sekaligus; wajib dipecah menjadi beberapa commit kecil berdasarkan domain atau urutan logis.
- **Verifikasi Wajib:** Selalu cek `git status` dan `git diff --stat` sebelum commit agar tidak ada file di luar *scope* yang ikut terbawa.
- **Tanpa Attribution Line:** Jangan pernah menambahkan baris attribution (seperti `Co-Authored-By: Claude Code <noreply@anthropic.com>`) pada pesan commit git.
- **Tanpa Instruksi:** Jangan melakukan commit otomatis tanpa instruksi eksplisit dari pengguna.

## Technology Stack

- **Engine**: Web (Vite 8.3.4, TypeScript 7.0.2)
- **Language**: TypeScript
- **Version Control**: Git with trunk-based development
- **Build System**: Vite — `npm run build` for `dist/`, `npm run build:single` for one self-contained HTML file
- **Asset Pipeline**: plain files in `assets/`, imported in the code

> **Note**: Engine-specialist agents exist for Godot, Unity, and Unreal with
> dedicated sub-specialists. Use the set matching your engine.

## Project Structure

@.claude/docs/directory-structure.md

## Engine Version Reference

@docs/engine-reference/web/VERSION.md


## Technical Preferences

`project.yaml` at the repo root is the primary config store — engine, specialists,
naming, platform, performance, modes. Skills resolve it via `resolve_config`
(see `.claude/docs/config-resolution.md`).

`.claude/docs/technical-preferences.md` is the **legacy fallback**, read on demand
when a key is absent from `project.yaml`. It is not imported here: before
`/setup-engine` runs it is almost entirely `[TO BE CONFIGURED]` placeholders, and
after it runs `project.yaml` holds the real values.

## Coordination Rules

@.claude/docs/coordination-rules.md

## Collaboration Protocol

**User-driven collaboration, not autonomous execution.**
Every task follows: **Question -> Options -> Decision -> Draft -> Approval**

- Agents MUST ask "May I write this to [filepath]?" before using Write/Edit tools
  (exempt: `active.md` appends, agent memory, a subagent's new file at the path
  its orchestrating skill named; see `.claude/rules/agent-memory.md`)
- Agents MUST show drafts or summaries before requesting approval
- Multi-file changes require explicit approval for the full changeset
- No commits without user instruction
- A skipped or dismissed question is not an answer: act on nothing, re-ask in
  plain text and wait
- Started outside this file's folder? Warn first: hooks, deny rules and the
  ask-first mode load only when Claude Code starts here

See `docs/COLLABORATIVE-DESIGN-PRINCIPLE.md` for full protocol and examples.

> **First session?** Say "make me a game" (`/prototype`), or run `/start` to begin
> the guided onboarding flow.

## Coding Standards

@.claude/docs/coding-standards.md

## Context Management

Read `.claude/docs/context-management.md` on demand — it is a reference, not
session context. Two of its conventions are load-bearing and cited by name
elsewhere in the repo, so they are restated here rather than lost:

- **`production/session-state/active.md` is the session checkpoint.** The file is
  the memory, not the conversation. Read it first after any compaction, crash, or
  `/clear`.
- **Helpers in `.claude/scripts/` emit observations, never verdicts.** A script
  that scores or judges will eventually contradict a mode or override it cannot
  see. (Cited by `artifact-check.sh` and `adr-dep-graph.sh`.)
