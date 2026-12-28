# Changelog

All notable changes to Warder Cookie Consent are documented here.

## [2.3.6] - 2026-12-28

### Fixed
- On a site whose home URL has a path (subdirectory multisite, or a single site in a subfolder), withdrawing consent did not delete tracking cookies set at `/`, such as WooCommerce's `sbjs_*`. Since 2.2.1 the consent cookie is scoped to the site path, and cookie clearing inherited that path. Each configured cookie is now cleared at both `/` and the site path. Root and subdomain installs were not affected.

## [2.3.5] - 2026-11-26

### Changed
- Confirmed compatibility with WordPress 7.2 (tested on 7.2-RC3, PHP 8.5) and updated `Tested up to`.
- Annotated the settings save handler so Plugin Check no longer flags `$_POST['warder_options']` as unsanitized. It was already sanitized by `warder_sanitize_options_input()`, behind a nonce and capability check. No behavior change.

## [2.3.4] - 2026-11-16

### Fixed
- Unchecking a settings checkbox — including "Show a floating button" — and saving now persists the off state. Each checkbox is paired with a hidden `0` field so the key is always present in the POST payload, and `warder_validate_options()` now tests for a truthy value instead of `isset()` (which is also true for an empty string, so a missing or empty value could be stored as `true`). Reported in the WordPress.org support topic "Floating button setting and translations not working".
- Admin: the Consent Modal section now explains that the pre-filled English texts override the built-in translation of the selected Language, and that clearing a field falls back to that language's built-in string. Previously, picking a non-English language appeared to translate only the strings the settings screen does not expose (e.g. "Manage preferences"), because the banner title, description and button labels are pre-filled with the English defaults.

## [2.3.3] - 2026-11-10

### Security
- Updated `fast-uri` 3.1.8 → 3.1.9 (transitive `devDependency` pulled in by the webpack build) via `npm audit fix`, resolving GHSA-w74x-v6f9-j3xg, GHSA-wjr9-j795-jxcr, GHSA-333x-w4r6-6crp and GHSA-xhq7-xmqj-769h (URI scheme spoofing via percent-encoded scheme decoding, host confusion via unchecked WHATWG host canonicalization, scheme injection via an unescaped first-segment colon, and improper path equivalence in relative reference normalization). Build-time only; it never ships in the plugin.

## [2.3.2] - 2026-10-30

### Fixed
- Adding or deleting a cookie or category showed a blank settings page (the change was saved; a reload showed it). `warder_handle_admin_actions()` ran inside the page render callback, after admin output had started, so `wp_safe_redirect()` could not send its headers and the following `exit` cut the page off. It now runs on `load-settings_page_warder-cookie-consent`, before any output.
- Slimstat (`wp_slimstat` handle) is back in the default `warder_blocked_scripts` list, so its tracker and `slimstat_tracking_code` cookie wait for Analytics consent. **This reverses 2.1.1**, which removed it as "dead code for most sites" and left it to the filter. An unused entry costs nothing; a missing one let Slimstat set its cookie before consent on imagewize.com, whose filter was never added. The function's docblock still claimed Slimstat was blocked.

### Added
- `slimstat_tracking_code` (exact match) in the default Analytics cookies, so rejecting or withdrawing consent clears it. Only new installs get it automatically: saved `cookie_categories` are kept as they are, so existing Slimstat sites should add it under Settings > Warder Consent.

### Documentation
- README "Automatic Script Blocking" table lists `wp_slimstat`; removed the now-redundant Slimstat filter example. readme.txt feature list and pre-configured cookie list updated.

## [2.3.1] - 2026-10-09

### Security
- Updated `source-map-js` 1.2.1 → 1.2.2 (transitive `devDependency` pulled in by the webpack/postcss build) via `npm audit fix`, resolving GHSA-68fv-2mgg-jv7q / CVE-2026-93749 (high: event-loop denial of service through indexed source-map section offsets; Dependabot alert #26). Build-time only; it never ships in the plugin.

## [2.3.0] - 2026-10-09

### Added
- `uninstall.php`, a WordPress-standard uninstall handler. When the plugin is deleted via Plugins > Delete, it removes `warder_options`, `warder_options_last_updated` and the `warder_options_cache` transient, but only if the site opted in. On multisite it iterates every subsite and respects each site's own setting.
- **Danger Zone** section at the bottom of the settings page with a "Remove Data on Uninstall" checkbox, backed by a new `remove_data_on_uninstall` option (default `false`). Data is preserved unless the admin explicitly opts in, matching the convention of major plugins (Yoast SEO, WooCommerce). Supersedes #36, ported onto the current codebase.

### Compatibility
- Confirmed compatibility with WordPress 7.1, the current latest release (7.1.3). `Tested up to: 7.1` already covers all 7.1.x point releases.

## [2.2.2] - 2026-09-17

### Security
- Updated `browserslist`, `baseline-browser-mapping`, `fast-uri` and `postcss-selector-parser` (transitive `devDependencies` pulled in by the webpack build) to versions without open advisories, via `npm audit fix`. These are build-time only; `dist/cookieconsent.bundle.js` rebuilds byte-identical.

### Documentation
- Replaced `.vibe/prompts/vibe.md` with `AGENTS.md` at the repo root, matching the `nynaeve` and `aludra` sibling repos: agent instructions now live in `AGENTS.md` (a "Repository Guidelines" structure deferring to `CLAUDE.md` for architecture/versioning detail), so the custom prompt override is redundant. `.vibe/config.toml`'s `system_prompt_id` reverts from `vibe` to the `cli` default for the same reason.
- Added a "Local Testing" section to `CLAUDE.md` (and a matching summary in `AGENTS.md`) documenting the local Trellis/Bedrock sync workflow: rather than cutting a release to test a local change, sync this working copy into `~/code/imagewize.com/site`'s pinned plugin install via wp-ops' `rsync-package-to-site`.

## [2.2.1] - 2026-08-31

### Fixed
- **Consent bled between subsites on a subdirectory WordPress multisite.** `src/index.js`'s `defaultConfig.cookie` set `name` and `expiresAfterDays` but no `path`, so `vanilla-cookieconsent` fell back to its own default of `/`. On a subdirectory multisite (`example.com/site-a/`, `example.com/site-b/`, …) every subsite shares one domain, so a path-less cookie set by accepting or rejecting on one subsite was also sent on every other subsite's requests — the library read it as "this visitor already answered" everywhere, not just on the subsite where they actually answered. New `warder_cookie_path()` in `inc/frontend.php` resolves the current site's own path from `home_url( '/' )` and localizes it as `cookie_path`; `createConfigFromSettings()` in `src/index.js` applies it to `config.cookie.path` before `CookieConsent.run()`. Defaults to `/` on a normal single-site install — same as before — so single-site behaviour is unchanged. Found while auditing `demo.imagewize.com`'s subdirectory multisite (9 subsites) after activating the plugin on two of them.

## [2.2.0] - 2026-08-25

### Fixed
- **Setting the banner language to anything other than English stopped the consent banner from rendering at all.** `src/index.js` assigned `config.language.default` from the `current_lang` setting but defined `language.translations` for `en` only. `vanilla-cookieconsent`'s `run()` resolves the language before it builds any modal and throws ``Could not load translation for the '<code>' language`` when the key is missing; because `run()` is async, that rejection escaped the synchronous `try/catch` around it and surfaced as an unhandled promise rejection with nothing on the page. The settings screen has offered a six-language dropdown since 1.0.0, so five of its six options disabled the plugin's only user-facing feature. Reproduced in a browser against the shipped bundle before the fix (`modalRendered: false`, `unhandledrejection: Could not load translation for the 'fr' language`) and after (`modalRendered: true`, no errors).
- Removed twelve `console.log` calls that shipped in the production bundle and ran on every page load for every visitor, including a dump of the full plugin settings object and of the final consent configuration. 1.1.0's changelog claimed these were removed; that pass missed `src/index.js`. Genuine error reporting is kept and now carries a `Warder Cookie Consent:` prefix so it is attributable in a crowded console.
- `CookieConsent.run()` is now awaited via `Promise.resolve(...).catch()`, so an initialisation failure is reported to the console rather than becoming a silent unhandled rejection. This is what made the language bug so hard to see from the outside: no banner, and nothing that named the plugin.

### Added
- Interface translations for Dutch, German, French, Spanish and Italian, alongside the existing English, so every option in the language dropdown now works. Covers the strings the settings screen does not expose: `showPreferencesBtn`, the preferences modal title, `savePreferencesBtn`, `closeIconLabel` and the intro section. Site-owner text (banner title, description, both button labels, category titles and descriptions) continues to override the built-in strings for whichever language is selected. **These translations have not been reviewed by native speakers** — they are standard consent-banner phrasing and worth a check before you lean on them.
- An English fallback in `resolveLanguage()`. An unknown or stale language code now renders the banner in English instead of preventing it from loading, so a bad stored value can never leave a site with no consent banner at all. Verified with an invalid code (`lang=xx` → renders, falls back to English, no errors).
- Bundle grows from 61,792 to 64,148 bytes (17,628 → 18,370 gzipped) for the five added languages.

### Changed
- Rewrote the readme description around what the plugin does and who it suits, rather than which library it wraps. The old version was eight generic bullets; the new one covers differentiators that are verifiable (no external HTTP requests, no paid tier, ~18KB gzipped, opt-in defaults, scripts rewritten to `type="text/plain"` before they can run), the pre-configured WordPress/WooCommerce and analytics cookie lists, and a developer section for `data-category` and the `warder_blocked_scripts` filter.
- Added an explicit "What it does not do" section — no consent log, no Google Consent Mode v2, no cookie scanner, no CCPA flow — so someone who needs one of those can rule the plugin out before installing rather than after. Paired with a note that the plugin is a tool and not legal advice.
- Plugin title is now "Warder Cookie Consent - GDPR Cookie Banner". The directory weights the title heavily in search, and "Warder" alone tells a searcher nothing.
- Short description leads with what the plugin does instead of naming the bundled library. Tags moved from single words (`cookie`, `consent`, `compliance`) to the phrases people search (`cookie banner`, `cookie consent`, `consent management`).
- FAQ expanded from four questions to eleven, covering what decides the install: Google Analytics and GTM blocking, whether any data is sent anywhere, whether a consent record is kept, page weight, and language.
- Installation now names the Plugins > Add New path and lists the first-run steps, starting with the privacy policy URL — it ships as the placeholder `#privacy-policy` and is the one setting that should not be skipped.
- `== Source Code ==` moved below the changelog. WordPress.org concatenates unrecognised sections into the Details tab in file order, so keeping it directly under the feature list (where 2.1.3 put it) placed build instructions ahead of the description for every visitor. Reviewers read the raw readme, so the guideline 4 disclosure loses nothing by sitting lower.

## [2.1.6] - 2026-08-13

### Compatibility
- Confirmed compatibility with WordPress 7.1 and updated `Tested up to` to 7.1. No code changes were required: the plugin does not interact with the post editor canvas/iframe, client-side media processing, `@wordpress/components`, the admin toolbar, or jQuery UI.

### Build
- Updated build/lint tooling to their latest in-range versions: `webpack` 5.107.2 → 5.109.2, `css-loader` 7.1.2 → 7.1.4, `wp-coding-standards/wpcs` 3.3.0 → 3.4.1, `phpcsstandards/phpcsutils` 1.2.2 → 1.2.3, `phpcsstandards/phpcsextra` 1.5.0 → 1.5.1, `squizlabs/php_codesniffer` 3.13.5 → 3.13.6. Left the two available major bumps (`webpack-cli` 7, `squizlabs/php_codesniffer` 4) alone pending dedicated compatibility testing.
- `npm audit fix` resolved two high-severity transitive advisories (`nanoid`, `postcss`) pulled in by the webpack update.
- webpack 5.109 dropped its internal dependency on `terser-webpack-plugin` in favor of a new bundled `minimizer-webpack-plugin`; `webpack.config.js` requires `terser-webpack-plugin` directly for its `extractComments: false` banner setup, so it is now declared as an explicit devDependency instead of relying on it being hoisted transitively.
- Verified `npx webpack` and `composer exec phpcs` both still pass after the updates; rebuilt `dist/cookieconsent.bundle.js`.

## [2.1.5] - 2026-06-26

### Fixed
- Added `padding: 0` to `.warder-preferences-toggle` to prevent Astra Pro theme styles (padding: 15px 30px on button elements) from distorting the toggle button and hiding its icon. Props: gbogdan.

## [2.1.4] - 2026-06-04

### Documentation
- Added five WordPress.org listing screenshots and matching `readme.txt` captions (admin settings, frontend consent modal, cookie category management, opt-in analytics defaults, regex cookie matching).

### Build
- Added a version-controlled `.wordpress-org/` directory (banners, icon, screenshots) and `bin/prepare-svn.sh` to assemble the SVN `trunk`/`tags`/`assets` layout. Both are excluded from the distributed plugin zip via `.distignore`.

## [2.1.3] - 2026-06-03

### Build
- The compiled `dist/cookieconsent.bundle.js` now begins with a comment banner (webpack `BannerPlugin`) pointing to the uncompressed source (`src/index.js`, `webpack.config.js`) and the public repository, making the source location visible from within the compiled file. Terser comment extraction to a separate `.LICENSE.txt` is disabled so the banner stays inline at the top of the bundle.

### Documentation
- Moved the `== Source Code ==` section higher in `readme.txt` (directly after the feature list) so the human-readable source reference is easy for reviewers to find. No functional changes.

## [2.1.2] - 2026-05-30

### Documentation
- Added `CONTRIBUTING.md` at the repository root covering build-from-source, development setup, dependencies, and how to submit changes.
- Trimmed the developer-facing "Build from Source", "Development", and "Dependencies" sections out of the README and replaced them with a "Contributing" pointer to `CONTRIBUTING.md` and `docs/dev.md`. Renumbered the Composer install method accordingly.

## [2.1.1] - 2026-05-30

### Changed
- Removed `wp_slimstat` (Slimstat Analytics) from the default `warder_blocked_scripts` list — Slimstat is not bundled with WordPress or WooCommerce, so blocking it by default added dead code for the vast majority of sites. Use the `warder_blocked_scripts` filter to add it when needed.

### Documentation
- Updated README to reflect current necessary-category cookie defaults (WordPress core + WooCommerce session cookies) and analytics defaults (including `sbjs_*`).
- Added "Common examples" to the Automatic Script Blocking section showing how to extend `warder_blocked_scripts` with Slimstat and MonsterInsights.

## [2.1.0] - 2026-05-30

### Added
- `warder_block_script_until_consent()` — a `script_loader_tag` filter that rewrites known analytics/marketing script tags to `type="text/plain" data-category="<category>"` before consent is given. vanilla-cookieconsent holds these scripts and re-executes them once the user accepts the matching category. Built-in handles: `sourcebuster-js`, `wc-order-attribution`, `wp_slimstat`. Site owners can extend or replace the list via the `warder_blocked_scripts` filter.
- Expanded the `necessary` category cookie defaults to cover the full WordPress and WooCommerce session surface: `cc_cookie` (consent record), `wordpress_logged_in_*`, `wordpress_sec_*`, `wordpress_test_cookie`, `wp-settings-*`, `wp_woocommerce_session_*`, `woocommerce_cart_hash`, `woocommerce_items_in_cart`, `woocommerce_recently_viewed`, `PHPSESSID`.

### Changed
- `sbjs_*` (SourceBuster.js attribution cookies) moved from the `necessary` category to `analytics`, where they belong — they are set by an optional tracking script, not by WordPress core.

## [2.0.2] - 2026-05-30

### Security
- Settings save handler (`warder_ajax_save_settings`) now sanitizes the full `$_POST['warder_options']` array through a dedicated recursive sanitizer, `warder_sanitize_options_input()`, before validation — replacing the previous `phpcs:ignore` suppression on the raw input. The sanitizer applies `wp_kses_post()` to `description` keys (the banner renders them as markup on the front end) and `sanitize_text_field()` to every other scalar leaf. The function is registered as a `customSanitizingFunction` in `phpcs.xml`.
- Category and cookie delete handlers in `warder_handle_admin_actions()` now verify the nonce **before** any request data is used to mutate state, and call `wp_die()` on a failed check instead of silently falling through.

### Changed
- `warder_validate_options()` now guards every field access with `isset()`, preventing PHP warnings on partial form submissions under `WP_DEBUG`, and constrains `current_lang` to the supported language whitelist (`en, fr, de, es, it, nl`).
- Removed the `wp_strip_all_tags()` wrapper around the static preferences-toggle CSS in `warder_enqueue_scripts()`. The CSS is hardcoded with no user input, and `wp_strip_all_tags()` is an HTML helper, not a CSS escaper.
- `phpcs.xml` now lints the entire `inc/` directory (previously only `warder-cookie-consent.php` was scanned).

### Refactored
- Added two whitelist helpers in `inc/defaults.php` — `warder_allowed_languages()` and `warder_allowed_toggle_positions()`, each returning a `value => label` map. They are now the single source of truth for both validation and the admin `<select>` rendering: `warder_validate_options()` (`inc/settings.php`), the frontend position guard (`inc/frontend.php`), and the two admin dropdowns (`inc/admin.php`) all read from them. Previously the language and toggle-position lists were hand-copied across three files and had to be kept in sync manually.
- Removed the unused `warder_render_category_title_field()` function from `inc/admin.php`. It was never called — the category title input is rendered inline in `warder_render_options_page()` — and its markup had drifted out of sync with the live field.

### Documentation
- Clarified the "Source Code" section in `readme.txt` (placed before the changelog, the conventional spot for developer notes) to state that the uncompressed source ships both inside the deployed plugin (`src/index.js`, `webpack.config.js`) and in the public GitHub repository.
- Updated `CLAUDE.md` to reflect the current `inc/` module layout (it still described the plugin as a single ~851-line file), and corrected the documented JS settings global (`window.warderSettings`) and the cookie entry shape (`name` / `is_regex`).

## [2.0.1] - 2026-05-28

### Fixed
- `necessary` category `enabled` and `readonly` values were silently overwritten as `false` on every admin settings save. The admin form is submitted via AJAX with `form.serialize()`, which drops `disabled` fields — the readonly checkbox for `necessary` is `disabled`, so it was never submitted. `warder_validate_options` now forces `enabled = true` and `readonly = true` for the `necessary` category regardless of form input. The `enabled` checkbox in the admin UI is also now `disabled` for `necessary`, consistent with `readonly`.
- `is_regex` was always saved as `true` for every cookie. The hidden input used `value=""` for false, so PHP's `isset()` returned `true` for the empty string, silently marking non-regex cookies (`_gid`, `_gat`) as regex patterns and corrupting the autoClear list. The hidden input now outputs `'0'` for false; validation uses `!empty()` with a literal `'0'` check so only the string `'1'` is treated as true.
- Non-necessary categories (e.g. Analytics) were appearing as locked and pre-selected in the frontend preferences modal. `warder_validate_options` was using `isset()` to read `enabled`/`readonly` from DB values rather than enforcing them by policy. PHP now always saves `enabled = false, readonly = false` for non-necessary categories; `src/index.js` derives `enabled`/`readOnly` from the category id rather than trusting DB values; the admin UI replaces the confusing enabled/readonly checkboxes with descriptive lock/unlock icons.
- AJAX save handler no longer returns a misleading "No changes detected" message. `update_option()` returns `false` when the value is unchanged, but the save did succeed — the response now always says "Settings saved successfully."

## [2.0.0] - 2026-05-28

### Changed
- Split plugin logic out of the monolithic `warder-cookie-consent.php` into five focused files under `inc/`:
  - `inc/defaults.php` — `warder_get_default_options()`, `warder_get_merged_options()`
  - `inc/settings.php` — `warder_register_settings()`, `warder_validate_options()`, `warder_update_options_timestamp()`, `warder_plugin_activate()`
  - `inc/ajax.php` — `warder_ajax_save_settings()`, `warder_handle_admin_actions()`
  - `inc/admin.php` — `warder_add_options_page()`, `warder_enqueue_admin_scripts()`, `warder_render_options_page()`, `warder_admin_notices()`, `warder_render_category_title_field()`
  - `inc/frontend.php` — `warder_enqueue_scripts()`, `warder_get_preferences_toggle_css()`, `warder_add_preferences_button()`
- Main plugin file is now 26 lines: plugin header, `WARDER_VERSION`, `WARDER_PLUGIN_FILE`, and five `require_once` calls
- Added `WARDER_PLUGIN_FILE` constant (`__FILE__` captured at plugin root) so `plugin_dir_url()`, `get_plugin_data()`, and `register_activation_hook()` resolve correctly from within `inc/` files

No behaviour changes; all existing settings, hooks, and nonces are unaffected.

### Fixed
- Admin page title changed from "Cookie Consent Settings" to "Warder Cookie Consent"
- Settings sidebar label changed from "Cookie Consent" to "Warder Consent" to avoid ambiguity when other consent plugins are active

## [1.5.2] - 2026-05-28

### Added
- AJAX save for the settings page via `wp_ajax_warder_save_settings` (`warder_ajax_save_settings()`). Submit is intercepted in `assets/js/admin.js`, the form serializes through `$.post( ajaxurl, ... )`, and the response is shown in a dismissible `.warder-ajax-notice` injected before the form — no `options.php` redirect, no scroll-to-top
- Admin JS extracted from the inline `wp_add_inline_script()` heredoc into `assets/js/admin.js`, enqueued via `wp_enqueue_script( 'warder-admin' )` with `wp_localize_script` providing `warderAdmin.ajaxurl`, `warderAdmin.save`, and `warderAdmin.saving`
- `?warder_notice=saved` redirect-after-POST in `warder_handle_admin_actions()` so add/delete-category and add/delete-cookie actions show a success notice on the resulting page

### Fixed
- Setup welcome notice in `warder_admin_notices()` now self-suppresses once `warder_options_last_updated` is set, so it stops appearing on every admin page after configuration (WordPress.org guideline 11)
- Add Cookie form was nested inside `#warder-main-settings-form` and used the HTML5 `form="..."` attribute to target a hidden form elsewhere in the DOM. Browsers handle `display:none` target forms inconsistently, which dropped the `is_regex` checkbox state and caused the AJAX save handler to intercept Add Cookie submissions. Each Add Cookie form is now rendered as a self-contained `<form>` after `</form>` of the main settings form
- AJAX save notice is now scrolled into view via `$( 'html, body' ).animate( { scrollTop: $notice.offset().top - 50 }, 300 )` so it is visible regardless of the scroll position at submit time
- Show-add-cookie button scrolls the now-revealed container into view on open

### Changed
- Dropped the `:not([form])` filters on the change-highlight selector and submit-button lookup in `assets/js/admin.js`, and removed the JS `.after()` reposition of add-cookie containers. These were workarounds for the old nested-form layout and are no longer needed now that PHP renders the containers outside the main form

## [1.5.1] - 2026-05-28

### Fixed
- Add Cookie form now appears directly below the "Add Cookie to this Category" button instead of at the bottom of the page (below Save All Settings and Add New Category). Moved the `warder-add-cookie-form-container` divs from the end of `warder_render_options_page()` into each category section, immediately after the show-add-cookie-form button
- Add Cookie submission was silently being dropped because moving the form into the category section nested it inside the main `<form action="options.php">` — browsers discard nested `<form>` tags, so the click submitted the outer settings form instead. The actual `<form id="warder-add-cookie-form-<id>">` element now lives outside the main settings form; the visible cookie name / regex / submit inputs reference it via the HTML5 `form="..."` attribute

## [1.5.0] - 2026-05-28

### Added
- Matomo cookie patterns to the default analytics category in `warder_get_default_options()`: `/^_pk_/` (matches `_pk_id.*`, `_pk_ses.*`, `_pk_ref.*`, `_pk_cvar.*`, `_pk_hsr.*`) and `/^mtm_/` (Matomo Tag Manager consent cookies) — new installs now manage Matomo cookies out of the box alongside the existing Google Analytics patterns. Existing installs can add the same patterns via Settings → Cookie Consent

## [1.4.2] - 2026-05-28

### Fixed
- `register_setting()` updated to array format with explicit `sanitize_callback` key — satisfies WordPress.org guideline requiring formal sanitize_callback declaration
- `privacy_policy_url` now sanitized with `esc_url_raw()` instead of `sanitize_text_field()` — correct sanitizer for URL values

### Changed
- `.distignore` updated to ship `src/`, `webpack.config.js`, and `package.json` in the WordPress.org build — satisfies the human-readable source code requirement (guideline §4); `node_modules/` and `vendor/` remain excluded

## [1.4.1] - 2026-05-27

### Changed
- Replaced the `10up/wpcs-action`-based WPCS workflow with a local PHPCS workflow that runs against `phpcs.xml` — enforces `WordPress.WP.I18n` with the `warder-cookie-consent` text domain and `WordPress.Security.EscapeOutput`, catching i18n and escaping issues the old workflow missed

## [1.4.0] - 2026-05-27

### Added
- Restored the cookie category and cookie management actions in the settings page, now consolidated in `warder_handle_admin_actions()`: add a new category, add a cookie to a category, delete a cookie, and delete a category — each guarded by a dedicated nonce (`check_admin_referer()` / `wp_verify_nonce()`) and sanitized with `sanitize_key()` / `sanitize_text_field()` / `absint()`
- "Delete Category" link in each non-necessary category header so the delete-category action is reachable from the UI
- `Requires at least` (5.0) and `Requires PHP` (8.0) headers in the main plugin file so WordPress can enforce minimum-version compatibility at activation

### Changed
- Wrapped all hardcoded admin settings-page strings (section headings, field labels, descriptions, select options, buttons, placeholders, and confirm dialogs) in `esc_html_e()` / `esc_attr_e()` / `esc_html__()` / `esc_js()` with the `warder-cookie-consent` text domain — they are now translatable and escaped on output, and pass the `WordPress.WP.I18n` sniff

### Fixed
- The "Add New Category", "Add Cookie", and "Remove" cookie controls were rendering but had no backend handler after the earlier form refactor — clicking them did nothing. They now work again

## [1.3.2] - 2026-05-27

### Fixed
- Moved inline `<script>` block out of `warder_render_options_page()` and into a dedicated `warder_enqueue_admin_scripts()` function hooked to `admin_enqueue_scripts`, using `wp_add_inline_script()` — resolves WP.org guideline violation for direct `<script>` output
- Wrapped `warder_get_preferences_toggle_css()` output with `wp_strip_all_tags()` before passing to `wp_add_inline_style()` — satisfies WP.org late-escaping requirement

### Added
- `== Source Code & Build Process ==` section in `readme.txt` documenting the GitHub repository, `src/index.js` entry point, and `npm install` / `npx webpack` build steps — satisfies WP.org requirement for human-readable source documentation of compiled assets

### Changed
- `Contributors` field in `readme.txt` updated to WordPress.org username `rhand`

## [1.3.1] - 2026-05-26

### Fixed
- `composer.json` is no longer `export-ignore`d in `.gitattributes`, so the package manifest ships in Composer/Packagist dist archives (it remains excluded from WordPress.org builds via `.distignore`, which is correct since WP.org does not use Composer)

## [1.3.0] - 2026-05-26

### Added
- `languages/` directory for shipping and community-contributed translation files (WordPress 4.6+ auto-loads translations via the `Text Domain` header)

### Changed
- Plugin renamed from Simple Cookie Consent to **Warder Cookie Consent** (Wheel of Time inspired, consistent with Elayne FSE theme and Waygate pattern builder)
- Main plugin file renamed to `warder-cookie-consent.php`
- Text domain changed from `simple-cookie-consent` to `warder-cookie-consent`
- All function and option prefixes changed from `scc_` to `warder_`
- Composer package renamed to `imagewize/warder-cookie-consent`
- GitHub repository renamed to `imagewize/warder-cookie-consent`

### Fixed
- Plugin Check workflow build directory renamed to `warder-cookie-consent` to match the text domain header, resolving `textdomain_mismatch` warnings

## [1.2.1] - 2026-05-26

### Fixed
- `composer.json` license corrected from MIT to GPL-2.0-or-later to match plugin header and LICENSE.md
- `composer.json` support URLs were pointing to wrong repository (carousel-block → simple-cookie-consent)

### Added
- `.gitattributes` with `export-ignore` directives to exclude dev files from Composer installs and git archives — resolves Plugin Check false-positive warnings when installing via Composer

## [1.2.0] - 2026-05-26

### Added
- Floating preferences toggle button rendered in the page footer — a cookie icon that opens the preferences modal so users can revisit consent choices at any time
- `show_preferences_toggle` option (enabled by default) to turn the button on or off without touching code
- `preferences_toggle_position` option with four choices: `bottom-right` (default), `bottom-left`, `top-right`, `top-left`
- "Preferences Toggle Button" row in General Settings admin UI with checkbox and position dropdown
- `scc_add_preferences_button()` hooked to `wp_footer` — only outputs when both `enabled` and `show_preferences_toggle` are true
- `scc_get_preferences_toggle_css()` — button styles registered via `wp_add_inline_style` (no render-blocking CSS file)

### Changed
- `scc_get_default_options()` extended with the two new option keys
- `scc_validate_options()` sanitizes the new checkbox and allowlisted position value
- `scc_enqueue_scripts()` conditionally registers the inline style handle when the toggle is enabled
- `src/index.js` wires the button's click event to `CookieConsent.showPreferences()` after `CookieConsent.run()`

## [1.1.0] - 2026-05-26

### Added
- "Enable Plugin" toggle in General Settings — allows disabling the consent banner without deactivating the plugin
- Plugin header fields required by WordPress.org: `Author URI`, `Text Domain`, `License`, `License URI`
- Direct file access protection via `defined('ABSPATH') || exit`
- `readme.txt` in WordPress.org standard format
- `phpcs.xml` with WordPress Coding Standards configuration
- `.distignore` to exclude dev files from distribution zip
- `.github/workflows/wpcs.yml` — WPCS check on pull requests
- `.github/workflows/plugin-check.yml` — WordPress Plugin Check on pull requests
- `.github/workflows/create-release.yml` — builds and attaches plugin zip on GitHub releases
- PHPDoc blocks on all public functions

### Changed
- License updated from MIT to GPLv2 or later (required for WordPress.org)
- `in_array()` calls now use strict comparison (`true` as third argument)
- Yoda conditions applied throughout per WordPress Coding Standards

### Fixed
- Output escaping throughout admin UI (`esc_url` on `wp_nonce_url`, `esc_attr` on hidden inputs, `esc_html__` on translated strings)
- Removed all `error_log()` debug calls from `scc_validate_options()`
- Removed debug `console.log` statements from inline admin JavaScript
- Full WordPress Coding Standards compliance — PHPCS passes with 0 errors
- Plugin Check workflow now uses correct plugin directory name, resolving false `textdomain_mismatch` and `trademarked_term` warnings
- `EnqueuedScriptsScope` Plugin Check warning resolved — frontend script only enqueued when plugin is enabled

### Security
- All `in_array()` calls hardened with strict mode to prevent type coercion bypass
- All admin page output audited and escaped with appropriate `esc_*` functions

## [1.0.0] - 2026-05-26

### Added
- `CLAUDE.md` with codebase architecture and build instructions for Claude Code
- `CHANGELOG.md` documenting full version history

### Security
- Updated webpack from 5.98.0 to 5.107.2, resolving two SSRF/allowedUris bypass vulnerabilities (moderate/low)
- Updated postcss (via `npm audit fix`), resolving XSS via unescaped `</style>` in CSS output (moderate)
- Transitive fixes via webpack update: serialize-javascript (RCE via RegExp/Date, CPU exhaustion DoS), fast-uri (host confusion + path traversal via percent-encoded segments), ajv (ReDoS with `$data` option)

## [1.0.0-beta.2] - 2025-05-14

### Fixed
- Corrected script blocking attribute from `data-cookiecategory` to `data-category` per vanilla-cookieconsent v3 documentation

## [1.0.0-beta.1] - 2025-04-04

### Added
- Cookie categories and sections management with configurable necessary and analytics categories
- Admin settings page (Settings > Cookie Consent) with full form submission and logging
- `scc_get_default_options()` and `scc_get_merged_options()` for reliable settings retrieval with defaults
- Guard for missing `cookie_categories` key in options array
- README cookie management documentation

### Changed
- Migrated to vanilla-cookieconsent v3 API (language structure, `gui_options`, `settings_modal`, categories format)
- Refactored admin form to save all settings correctly
- Restored missing default values returned from options functions

### Fixed
- Frontend script not enqueuing due to missing `wp_enqueue_scripts` action hook

## [0.0.4-alpha] - 2025-03-31

### Added
- Full vanilla-cookieconsent v3 configuration: `settings_modal`, `gui_options`, language structure, categories
- `CookieConsent.run()` initialization with DOM-ready guard
- Wildcard import of vanilla-cookieconsent functions; simplified to specific module imports
- Webpack container build

### Fixed
- Run import patch and initiation build fixes (Patch v4)

## [0.0.3-alpha] - 2025-03-31

### Added
- WordPress admin options page
- Cookie consent instance initiation
- Composer installation note in README

## [0.0.2-alpha] - 2025-03-31

### Added
- MIT License
- Composer package file (`imagewize/simple-cookie-consent`)

## [0.0.1-alpha] - 2025-03-31

### Added
- Initial plugin scaffolding with WordPress plugin header
- vanilla-cookieconsent v3 integration via webpack bundle (`src/index.js` → `dist/cookieconsent.bundle.js`)
- Webpack build system with CSS bundling via style-loader
