# PRC Collections (`@prc/collections`)

This plugin pairs a `collections` post type with a `collection` taxonomy, so that a group of related publications has a landing page. Editors use it to group content, and themes use its two blocks to show the collection label and the related fact sheets.

## Code map

- Bootstrap: `prc-collections.php`, then `includes/class-plugin.php`.
- PHP: `includes/class-content-type.php` (post type, taxonomy, listing filters) and `includes/class-admin-dataview-lists.php`.
- Blocks: `src/collection-kicker/` and `src/fact-sheet-collection/`. Editor panel: `includes/inspector-sidebar-panel/src/`. The panel has its own build script.
- Depends on: `prc-shared` (term data store, `load_blocks()`), the listing filters of `prc-publication-listing`, and the `languages` taxonomy of `prc-taxonomies`.
- Used by: `prc-post-like-types`, `prc-page-like-types`, `prc-quiz-builder`, `prc-interactive-features`, `prc-datasets`, `prc-block-area-modules`, `prc-schema-seo`, `prc-print-engine`, and theme files such as `themes/prc-design-system/parts/post-meta.html`.

## Rules: do not break

- The post type is `collections` (plural) and the taxonomy is `collection` (singular). Other plugins use the taxonomy slug. Check which one you need.
- `includes/class-content-type.php` registers the taxonomy at `init` 20, after other plugins have registered post types with the `prc-collections` support flag. An earlier priority drops those types from the taxonomy.
- A collection page limits its listing in two places in `includes/class-content-type.php`: `filter_self_reference_out()` for queries that carry the listing flag, and `scope_pub_listing_to_collection_on_singular()` for `core/query` blocks. Keep the two in step.
- `skip_index_visibility_for_current_request()` drops the `hidden-on-index` exclusion on collection pages on purpose. Posts that are hidden from the publications page still show in their collection.
- Each folder in `src/` needs a `class-<folder>.php` file. If one is missing, `load_blocks()` returns an error and `includes/class-plugin.php` starts neither block.
- `src/fact-sheet-collection/class-fact-sheet-collection.php` includes draft and private posts for logged-in users. It uses the cache only for logged-out requests that are not previews, and its keys hold `guest` or `auth`. Do not share one cached result between the two groups.
- `src/collection-kicker/class-collection-kicker.php` caches its data for one hour, and this plugin has no code that clears it. A change to the `kicker_pattern_slug` post meta can take an hour to show.

## Test

- PHP: `php tests/prc-collections/phpunit/test-collection-listing-visibility.php` (standalone script; there is no PHPUnit config)
- E2E (dev-env must run): `npx playwright test tests/prc-collections/e2e`
- Build: `npx turbo build --filter=@prc/collections`
- Add a changeset (`npx changeset`) when you change source files.

## Docs

- Developer docs: `docs/plugins/prc-collections/`
- User guide: https://docs.pewresearch.org/plugins/prc-collections/user-guide/ (`docs/plugins/prc-collections/user-guide.md`)
