# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this project is

An interactive SVG mind map for the World Bank FCV (Fragility, Conflict, and Violence) Analytics Team, mapping team projects and their relationships to FCV outcomes. It exists in two parallel deployment modes that share the same Supabase backend for live state.

## Running the app

**Streamlit (local dev):**
```bash
pip install -r requirements.txt
# Create .env with SUPABASE_URL and SUPABASE_ANON_KEY
streamlit run fcv_analytics_mind_map.py
```

**Static (GitHub Pages):** Push to `main` — the deploy workflow at `.github/workflows/deploy.yml` serves the repo root (including `index.html` and `data/`) directly to GitHub Pages. No build step.

## Architecture

### Two deployment modes, one backend

The project has two runtime forms that share state through a single Supabase table (`mind_map_state`, row `id='main'`):

1. **`fcv_analytics_mind_map.py`** — Streamlit app. Python reads Supabase (or falls back to `data/*.json` files), serialises data as JSON, then string-replaces `__PLACEHOLDERS__` inside the large HTML template string (`MIND_MAP_HTML_TEMPLATE`) before passing the whole thing to `components.html()`. The map renders fullscreen inside Streamlit's iframe. Supabase credentials come from `.env` / environment variables (`SUPABASE_URL`, `SUPABASE_ANON_KEY`).

2. **`index.html`** — Self-contained static build deployed to GitHub Pages. Instead of server-side injection, a JavaScript boot loader (`_loadData()`) fetches from Supabase at page load time and falls back to bundled `_DEF_*` constants if the fetch fails. Supabase credentials are hardcoded in the file. All functionality is identical to the Streamlit version.

> `_build_static.py` (gitignored) is a local script that regenerates `index.html` from the Streamlit template when they need to be kept in sync.

### State management

All interactive changes auto-save to Supabase via `saveToSupabase()`, which is debounced 1.2 s and uses a `POST` with `Prefer: resolution=merge-duplicates` to upsert the single `main` row. The columns stored are: `nodes` (JSONB array), `edges`, `user_connections`, `teammates`, `user_types`, `updated_at`.

`localStorage` is used for purely local UI preferences: `fcv_node_descs` (node description overrides), `fcv_tab_states` (sidebar tab open/closed), `fcv_sb_w` (sidebar width).

### Data files (canonical defaults)

- `data/projects.json` — node definitions (`id`, `label`, `x`, `y`, `type`, `w`, `h`, `people`, `desc`, `users`) and static `edges`
- `data/team_members.json` — teammate color palettes and user-type colors
- `node_descriptions_april_1.json` — rich multi-paragraph descriptions for the Country Engagement (CE) sidebar panel nodes (SCD, CPF, ABP, RRA, etc.)

When Supabase has live state, `data/*.json` is only used as a migration source for the goal-node migration (replacing the old `fcv_informed` cluster with `goal_*` nodes).

### Node schema

Each node in `data/projects.json` / Supabase has:
- `id` — unique string key
- `label` — string or array of strings (multi-line)
- `x`, `y` — SVG canvas position (centre)
- `type` — one of `project`, `research`, `sub`, `goal`, `goals_bg`
- `w`, `h` — bounding box dimensions
- `people` — array of `{name, status}` where `status` is `"current"` or `"want_to_be"`
- `users` — optional array of user-type strings (e.g. `["CMUs", "FCV Team"]`)
- `desc` — freetext description shown in the detail panel
- Optional: `hasTitle`, `bulletAlign`, `fontSize`, `lineAnnotations`

### Two interactive canvases

The UI has two separate SVG drawing surfaces:

1. **Main map** — the full-screen draggable/zoomable canvas with project nodes
2. **CE sidebar** — a fixed-width left panel showing the Country Engagement cycle diagram (SCD → CPF → outcomes → projects). Clicking a CE node opens a detail popup backed by `node_descriptions_april_1.json`. The CE diagram is static inline SVG; user-drawn arrows on it are stored in-memory only (not persisted to Supabase).

### Database setup

Run `supabase_setup.sql` once in the Supabase SQL editor to create the `mind_map_state` table and its RLS policies.
