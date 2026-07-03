# Wp Favs — Improvement Backlog

_Prioritized technical backlog. Companion to [CODEBASE-REVIEW.md](./CODEBASE-REVIEW.md)._

Priorities: **P0** = ship-blocker (security / breakage) · **P1** = important ·
**P2** = quality / maintainability · **P3** = nice-to-have.

Effort: **S** ≈ <½ day · **M** ≈ 1–2 days · **L** ≈ 3+ days.

---

## P0 — Security & correctness

- [ ] **Escape all remote output (XSS).** `S` — In `print_wpfavs()` and
  `register_required_plugins()` wrap every API-sourced string in `esc_html()`,
  `esc_url()`, or `wp_kses_post()` for the description. Never echo
  `$wpfav['name']` / `$plugin['name']` / `$wpfav['description']` raw.
- [ ] **Verify nonces on all table actions.** `M` — `handle_actions()` runs
  install/activate/deactivate/delete straight from `$_GET`/`$_POST`. Add
  `check_admin_referer()` for single actions and `check_admin_referer('bulk-...')`
  for bulk actions before performing anything destructive.
- [ ] **Sanitize & unslash every superglobal.** `S` — `sanitize_text_field(
  wp_unslash( $_POST['api_key'] ) )`, `absint( $_GET['plugin_id'] )`,
  `array_map('sanitize_text_field', (array) $_POST['plugin'])`, etc. Apply
  across `class-wpfavs-admin.php` and `class-plugins-table.php`.
- [ ] **Capability checks on AJAX callbacks.** `S` — Add
  `current_user_can('install_plugins')` (or `manage_options`) inside each
  `wp_ajax_*` callback in addition to the nonce.
- [ ] **Fix or delete the broken custom-install path.** `M` — Either (a) restore
  `class-wpfavs-plugin-installer-skin.php` and use the correct download-link key
  (`download_link`, not the never-set `dlink`), or (b) **delete** the dead custom
  table install flow entirely and standardize on TGMPA. Recommended: **(b)**.

## P1 — Remove dead code & modernize the base

- [ ] **Delete dead code.** `S` — `print_plugins_table()`, `populate_file_path()`,
  the commented `run-list.php` include, and the unused custom-table actions if
  P0's option (b) is taken. Removing these shrinks the surface area a lot.
- [ ] **Bump compatibility metadata & test on WP 6.x / PHP 8.x.** `M` — Update
  `Tested up to`, `Requires at least`, `Requires PHP` headers; fix PHP 8
  deprecations (dynamic properties like `$this->quick_key` need declaration).
- [ ] **Update or replace vendored TGMPA.** `M` — Pull the latest TGMPA release
  (or evaluate dropping it for WP core's `Plugin_Upgrader` + a thin skin) so we
  aren't shipping a 2018 fork.
- [ ] **Fix the `7331` magic number & inconsistent property names.** `S` —
  Introduce a named constant (`const WP_ORG_LIST_ID = 7331;`) and reconcile
  `api_key_reponse` vs `api_key_response`.
- [ ] **Harden the remote API layer.** `M` — Centralize all `wp_remote_get`
  calls in one client method with: timeout, `wp_remote_retrieve_response_code()`
  handling, JSON-decode error handling, and an allow-list check that download
  links resolve to `downloads.wordpress.org` (or the user's own uploads on
  premium).

## P2 — Engineering infrastructure

- [ ] **Add `composer.json` + PSR-4 autoloading.** `M` — Namespace the classes
  (`Timersys\WpFavs\...`), autoload instead of manual `require_once`.
- [ ] **Add coding standards + CI.** `M` — `phpcs` with the **WordPress-Extra**
  and **WordPress-Docs** rulesets, plus **PHPStan/Psalm**. Wire a GitHub Actions
  workflow that runs lint + static analysis on every PR. (See
  [`.github/`] — no workflow exists yet.)
- [ ] **Add automated tests.** `L` — PHPUnit + WP test suite (or `wp-env` +
  Playwright) covering: API-key import, quick-key import, wp.org import, and each
  bulk action. Mock the remote API.
- [ ] **Introduce a build for assets.** `S` — the JS/CSS are tiny; at minimum add
  versioned enqueue via `filemtime()` and lint the JS with ESLint. Consider a
  small `@wordpress/scripts` setup if the UI grows (see ROADMAP).
- [ ] **i18n cleanup.** `S` — Text-domain must be a **string literal** for tooling
  (`__( 'x', 'wpfavs' )`, not `__( 'x', $this->plugin_slug )`), and
  `sprintf()` should wrap `__()`, not the reverse (see
  `class-wpfavs-admin.php:491`). Regenerate the `.pot`.

## P3 — UX & polish

- [ ] **Replace inline jQuery AJAX HTML with JSON responses.** `M` — Return
  structured JSON and render client-side (or via a small React/`@wordpress/element`
  app) instead of echoing server-rendered HTML into `#wpfav-response`.
- [ ] **Loading / error states.** `S` — the spinner uses a hardcoded
  `wp-admin/images/wpspin_light.gif`; use `spinner` class and show proper error
  notices via the `admin_notices` pattern.
- [ ] **Accessibility pass.** `S` — labels for the three text inputs, ARIA on the
  async region, keyboard focus management after load.
- [ ] **Persist "last import" & show diff.** `M` — Cache the resolved list and
  show which plugins are new/updated vs the site's current state before running.

---

## Suggested execution order

1. **Sprint 1 (P0):** XSS escaping → nonce/cap checks → sanitize inputs → decide
   fix-vs-delete on the custom installer. Ship a **security patch release**.
2. **Sprint 2 (P1):** delete dead code, WP 6.x/PHP 8 compat, TGMPA refresh,
   API-layer hardening.
3. **Sprint 3 (P2):** composer + phpcs + PHPStan + CI + first tests.
4. **Ongoing (P3 + ROADMAP):** UX modernization and new features.
