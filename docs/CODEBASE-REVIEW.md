# Wp Favs — Codebase Review

_Senior engineering review — 2026-07-03_

## 1. What this plugin is

**Wp Favs** is a WordPress admin tool that lets you import, install, activate,
deactivate and delete **lists of plugins** ("favs") in bulk. Lists come from
three sources:

1. **API key** — pulls all of a user's lists from `https://wpfavs.com/api/v1`.
2. **Quick key** — pulls a single shared list by token.
3. **wordpress.org username** — builds a list from a user's wp.org favorites.

The actual installation is delegated to a bundled copy of **TGM Plugin
Activation** (`class-tgm-plugin-activation.php`, ~4,000 lines). The plugin lives
under **Tools → Wp Favs**.

## 2. Architecture at a glance

```
wpfavs.php                         → bootstrap; loads admin class on plugins_loaded
admin/class-wpfavs-admin.php       → singleton; menu, enqueue, 3 AJAX endpoints, API calls
admin/includes/
  class-plugins-table.php          → WP_List_Table subclass; bulk install/activate/etc
  class-tgm-plugin-activation.php  → vendored TGMPA (drives real install UI)
  class-wpfavs-plugin-installer-skin.php  → REFERENCED BUT MISSING (see §4)
admin/views/                       → header / main / footer partials
admin/assets/                      → 1 jQuery file (38 lines), 1 CSS file
```

Data flow: JS posts a key → AJAX callback calls the remote API → response cached
in a `wpfav_install` transient → user clicks **Run this list** → `register_required_plugins()`
reshapes the cached list into TGMPA's format → TGMPA renders the install screen.

## 3. Overall assessment

The plugin **works for its happy path** (import a list, view it, run TGMPA) but
is **legacy and unmaintained**:

- **Age / compatibility.** Header says _Tested up to 4.9.7_; current WordPress is
  6.x. Copyright 2014. No updates to the vendored TGMPA.
- **Two overlapping install mechanisms.** An older custom `WP_List_Table` flow
  (`class-plugins-table.php` + `print_plugins_table()`) was **half-replaced** by
  TGMPA. The custom flow is now largely **dead code** and is also **broken**
  (§4). This is the single biggest source of confusion in the codebase.
- **Security debt.** Direct use of `$_POST`/`$_GET` without sanitization,
  missing nonce _verification_ on table actions, and unescaped output of remote
  API data (XSS). Details in [IMPROVEMENTS.md](./IMPROVEMENTS.md).
- **No engineering infrastructure.** No `composer.json`, no autoloader, no
  tests, no linting/CI, no build step, no coding-standard config.
- **Empty backend repo.** `wpfavs-backend` currently has no code; the API it
  depends on (`wpfavs.com/api/v1`) is external and undocumented here.

## 4. Confirmed bugs (not just style)

| # | File / line | Problem |
|---|-------------|---------|
| B1 | `class-plugins-table.php:101` | Requires `class-wpfavs-plugin-installer-skin.php`, **which does not exist in the repo**. Any custom-table `install` action fatals with a missing-file error. |
| B2 | `class-plugins-table.php:112,133` | Installs from `$this->plugins[...]['dlink']`, but no code path ever sets a `dlink` key (the data uses `download_link` / `source`). Even with B1 fixed, install would pass `null`. |
| B3 | `class-wpfavs-admin.php:562` `print_plugins_table()` & `:594` `populate_file_path()` | **Dead code** — never called on the live TGMPA path. Misleads maintainers into thinking the custom table is active. |
| B4 | `class-plugins-table.php:308-317` | `$_GET['wpfav']` is read but never set anywhere → PHP notice / broken action URLs. |
| B5 | `class-wpfavs-admin.php:259` | `views/run-list.php` include is commented out and the file doesn't exist; the `run_wpfav` branch of `display_plugin_admin_page()` does nothing. |
| B6 | `class-wpfavs-admin.php:291` | Magic number `7331` hardcoded to mean "wordpress.org favorites list". Fragile and unexplained. |
| B7 | `class-wpfavs-admin.php:186,183` | `$this->api_key_reponse`/`api_key_response` naming is inconsistent (typo'd property `api_key_reponse` is declared but a differently-spelled one is assigned). |

## 5. Security findings (summary — full list in IMPROVEMENTS.md)

- **S1 (High) — Stored/reflected XSS.** Remote API fields (`name`, `description`,
  `plugins[].name`) are echoed directly in `print_wpfavs()` and the TGMPA
  `message` without `esc_html`/`wp_kses`. A malicious or compromised list can
  inject markup into the admin.
- **S2 (High) — Missing nonce verification on bulk actions.** `handle_actions()`
  performs `install`/`activate`/`deactivate`/`delete` based on `$_GET`/`$_POST`
  with **no `wp_verify_nonce()` check** (the AJAX callbacks verify a nonce, but
  the table actions do not). CSRF could trigger plugin deletion.
- **S3 (Medium) — Unsanitized superglobals.** `$_POST['plugin']`,
  `$_GET['plugin_id']`, `$_POST['api_key']`, `$nonce = $_POST['nonce']` used
  without `sanitize_*` / `wp_unslash`.
- **S4 (Medium) — SSRF-ish trust of remote payload.** Download links from the
  remote API are passed straight to the installer; there is no allow-listing to
  wordpress.org or signature verification.

## 6. What's good

- Clear separation of views vs logic; readable, well-commented methods.
- Uses core primitives correctly in most places (`wp_remote_get`, transients,
  `add_submenu_page`, `WP_List_Table`).
- AJAX endpoints _do_ verify a nonce.
- Leaning on TGMPA for the risky install UX is a sensible choice.

## 7. Where to start

See **[IMPROVEMENTS.md](./IMPROVEMENTS.md)** for a prioritized, actionable
backlog (P0 security/bugs → P3 nice-to-haves) and **[ROADMAP.md](./ROADMAP.md)**
for new features, including the AI-assisted capabilities that differentiate the
product.
