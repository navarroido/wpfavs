# Wp Favs — Product Roadmap & New Features

_Product + engineering roadmap. Companion to [CODEBASE-REVIEW.md](./CODEBASE-REVIEW.md)
and [IMPROVEMENTS.md](./IMPROVEMENTS.md)._

## Product framing

Wp Favs' core value is **"set up a WordPress site's plugin stack in a few
clicks."** Today that means importing a **static, hand-curated list**. The
market has moved on — site builders and agencies now expect **intelligent,
context-aware** recommendations, safe bulk operations, and reusable "stacks."

This roadmap keeps the simple import flow but layers on (a) table-stakes
features every modern plugin manager has, and (b) **AI-assisted** capabilities
that are a natural fit for a plugin that already knows a site's full plugin
inventory. Each item has a rationale ("why this makes sense") so we're not
adding AI for its own sake.

Legend: **Impact** (user value) · **Effort** (S/M/L) · **Depends on** (from the
improvement backlog).

---

## Theme 1 — Core product (non-AI, table stakes)

### 1.1 Plugin "Stacks" / profiles (local + shareable)
Save the current site's plugins as a named stack, apply a stack to a new site,
and share via a link/token — without a wpfavs.com account required for basic use.
- **Impact:** High · **Effort:** M
- **Why:** This is the job users hire the plugin for; today it depends entirely
  on the external site. Local stacks make it useful offline and stickier.

### 1.2 Dependency & conflict awareness
Before running a list, detect required PHP version, WP version, and known plugin
conflicts; warn instead of installing blindly.
- **Impact:** High · **Effort:** M · **Depends on:** API-layer hardening (P1)
- **Why:** Bulk installing 20 plugins is exactly when conflicts bite. Turns a
  risky action into a safe one.

### 1.3 One-click rollback / snapshots
Record the active-plugins state before a bulk action; offer "undo last run."
- **Impact:** High · **Effort:** M
- **Why:** Directly answers the #1 fear of bulk delete/deactivate.

### 1.4 WP-CLI command
`wp wpfavs run <token>` / `wp wpfavs export` for headless & CI provisioning.
- **Impact:** Medium · **Effort:** S · **Depends on:** API client refactor (P2)
- **Why:** Agencies provision sites from scripts; a CLI makes Wp Favs part of the
  pipeline.

### 1.5 Health/version dashboard for a list
Show, per plugin in a list: latest version, last-updated, whether it's abandoned
(no update >2 yrs), open vuln advisories.
- **Impact:** Medium · **Effort:** M
- **Why:** Curated lists rot over time; surfacing staleness keeps them trustworthy.

---

## Theme 2 — AI-assisted features

> These build on data Wp Favs already has (the site's plugin inventory) or can
> cheaply fetch (wp.org metadata). The AI layer should run through a **pluggable
> provider** (OpenAI / Anthropic Claude / a self-hosted model) configured by the
> admin, with the API key stored via the WP options API and **never** logged.
> Every AI feature must **degrade gracefully** when no key is configured.

### 2.1 Natural-language stack builder ⭐ flagship
Type _"I'm building a WooCommerce store with a blog and multilingual support"_
and get a recommended, de-duplicated plugin list (with reasons), ready to install
as a Wp Fav.
- **Impact:** Very High · **Effort:** M
- **Why it makes sense:** The hardest part of setting up a site is _knowing which
  plugins to pick_. This is the exact gap between "I have a list" (today) and "I
  know what I need." It also creates net-new lists to import, feeding Theme 1.
- **How:** Prompt the model with the user's intent + a retrieved shortlist of
  candidate plugins from the wp.org API (RAG over plugin directory metadata:
  name, tags, active installs, rating, last updated). Model ranks & justifies;
  we resolve slugs and build the standard `plugins[]` structure. Constrain
  recommendations to plugins that actually exist on wp.org (validate every slug).

### 2.2 AI plugin-stack audit / "second opinion"
Analyze the site's current plugins and report: redundant plugins (two caching
plugins), consolidation opportunities, security/abandonment risks, and lighter
alternatives — with a one-click "apply suggestions" that produces a new stack.
- **Impact:** High · **Effort:** M · **Depends on:** 1.5 (health data as input)
- **Why it makes sense:** Wp Favs already enumerates every installed/active
  plugin (see `main.php` export buttons). Feeding that inventory to a model for
  analysis is a small step with high perceived value for agencies auditing
  inherited sites.

### 2.3 Semantic search over lists & the plugin directory
"Find me a lightweight contact form without reCAPTCHA" → embeddings-based search
across wpfavs.com lists and wp.org, instead of keyword matching.
- **Impact:** Medium · **Effort:** L (needs an embeddings index; backend work)
- **Why it makes sense:** Keyword search on plugin names is poor; intent search
  is where users actually are. Best delivered from `wpfavs-backend` (see below).

### 2.4 AI-generated list descriptions & changelog summaries
Auto-write a clear description for a user-created stack, and summarize "what
changed" when a shared list is updated.
- **Impact:** Low–Medium · **Effort:** S
- **Why it makes sense:** Cheap, low-risk win that improves the content quality
  of shared lists; good first AI feature to validate the provider plumbing.

### 2.5 Guided troubleshooting assistant
After a bulk install, if the site errors (fatal/whitescreen detection via a
mu-plugin health check), suggest the likely culprit plugin and offer to
deactivate it.
- **Impact:** Medium · **Effort:** L
- **Why it makes sense:** Closes the loop on the riskiest moment (post-bulk-install
  breakage) and pairs naturally with rollback (1.3).

---

## Theme 3 — Platform / backend (`wpfavs-backend`)

The `wpfavs-backend` repo is **currently empty**. To support Themes 1–2 it needs,
at minimum:

- **Documented, versioned REST API** (the plugin already targets `/api/v1`) with
  an OpenAPI spec checked into the repo.
- **Auth & rate limiting** for API keys.
- **Embeddings index** of the plugin directory + user lists (for 2.3).
- **AI orchestration service** so API keys/models live server-side and the WP
  plugin stays thin (optional — some users will prefer bring-your-own-key in WP).

A short **[wpfavs-backend/README + architecture doc]** should be the first commit
there, capturing the current external API contract the plugin depends on.

---

## Suggested sequencing

| Phase | Ships | Notes |
|-------|-------|-------|
| **0. Stabilize** | P0/P1 from IMPROVEMENTS.md | Security patch first — prerequisite for anything new. |
| **1. Core value** | 1.1 Stacks, 1.3 Rollback, 2.4 AI descriptions | Local stacks + safety net; first AI plumbing behind a flag. |
| **2. Intelligence** | 2.1 NL stack builder ⭐, 1.2 Conflict checks, 1.5 Health | The differentiators. |
| **3. Depth** | 2.2 Audit, 1.4 WP-CLI, 2.3 Semantic search | Agency/pro tier; needs backend. |
| **4. Loop-closing** | 2.5 Troubleshooting assistant | After rollback + health data exist. |

## Monetization note (PM)

The free plugin should keep the import/run flow. Natural **premium/AI tier**
candidates: 2.1 NL builder, 2.2 audit, 2.3 semantic search, 1.4 WP-CLI, and
team-shared stacks — all high-value, usage-metered, and cost-bearing (model
inference), which aligns cost with the paid tier.
