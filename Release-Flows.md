## Contents

- [Which flows to run](#which-flows-to-run)
- [Regression checks](#regression-checks)
- Flow areas:
  - [Installation](#installation) (5)
  - [Upgrade](#upgrade) (1)
  - [Settings](#settings) (7)
  - [Indexing](#indexing) (8)
  - [Security](#security) (2)
  - [Sync](#sync) (19)
  - [Autocomplete](#autocomplete) (11)
  - [Search](#search) (8)
  - [WP-CLI](#wp-cli) (9)
  - [Admin](#admin) (7)
  - [Integrations](#integrations) (9)

## Which flows to run

| Release | Run |
|---|---|
| **Patch** (e.g. 3.0.1 → 3.0.2) | [Critical Flows](Critical-Flows) only |
| **Minor** (e.g. 3.1.0) | [Critical Flows](Critical-Flows), then every [regression check](#regression-checks), then every flow in the areas the release changed |
| **Major** (e.g. 4.0.0), or a new WordPress major | [Critical Flows](Critical-Flows), then every flow on this page |

**Picking the changed areas:** read the release's changelog and pull requests, and run every flow in each area they touch (see [Contents](#contents)). If you're not sure whether an area changed, include it.

For a minor or major release, also run the Pro wiki's [Free Plugin with Pro Active](https://github.com/WebDevStudios/wp-search-with-algolia-pro/wiki/Release-Flows) flows.

Copy the tables you're running into the release's QA ticket and fill in **Status**.

### Regression checks

Each of these covers a bug that already shipped. Run all 11 for every minor and major release.

- [Upgrading from 2.x keeps settings and search working](Testing-Instructions-for-Release-Flows#upgrading-from-2x-keeps-settings-and-search-working) (Upgrade)
- [Editors can't re-index or push settings](Testing-Instructions-for-Release-Flows#editors-cant-re-index-or-push-settings) (Security)
- [Requests without a valid nonce are refused](Testing-Instructions-for-Release-Flows#requests-without-a-valid-nonce-are-refused) (Security)
- [Editing a tag shared by a post and a page](Testing-Instructions-for-Release-Flows#editing-a-tag-shared-by-a-post-and-a-page) (Sync)
- [InstantSearch on a block theme](Testing-Instructions-for-Release-Flows#instantsearch-on-a-block-theme) (Search)
- [wp algolia reindex --all keeps existing records](Testing-Instructions-for-Release-Flows#wp-algolia-reindex---all-keeps-existing-records) (WP-CLI)
- [Plugin notices only show on Algolia screens](Testing-Instructions-for-Release-Flows#plugin-notices-only-show-on-algolia-screens) (Admin)
- [Site Health works with no keys](Testing-Instructions-for-Release-Flows#site-health-works-with-no-keys) (Admin)
- [The Pro requirements check is accurate](Testing-Instructions-for-Release-Flows#the-pro-requirements-check-is-accurate) (Admin)
- [Editing a variable product](Testing-Instructions-for-Release-Flows#editing-a-variable-product) (Integrations)
- [ClassicPress](Testing-Instructions-for-Release-Flows#classicpress) (Integrations)

[Back to top](#contents)

## Installation

| User Type | Flow Name | Testing Instruction | Status |
|---|---|---|---|
| Backend | Fresh install and activation | [Refer](Testing-Instructions-for-Release-Flows#fresh-install-and-activation) |  |
| Backend | Activation is blocked on PHP below 8.1 | [Refer](Testing-Instructions-for-Release-Flows#activation-is-blocked-on-php-below-81) |  |
| Backend | Activation is blocked on WordPress below 6.2.9 | [Refer](Testing-Instructions-for-Release-Flows#activation-is-blocked-on-wordpress-below-629) |  |
| Backend | Deactivation falls back to WordPress search | [Refer](Testing-Instructions-for-Release-Flows#deactivation-falls-back-to-wordpress-search) |  |
| Backend | Deleting the plugin | [Refer](Testing-Instructions-for-Release-Flows#deleting-the-plugin) |  |

[Back to top](#contents)

## Upgrade

| User Type | Flow Name | Testing Instruction | Status |
|---|---|---|---|
| Backend | Upgrading from 2.x keeps settings and search working | [Refer](Testing-Instructions-for-Release-Flows#upgrading-from-2x-keeps-settings-and-search-working) |  |

[Back to top](#contents)

## Settings

| User Type | Flow Name | Testing Instruction | Status |
|---|---|---|---|
| Backend | Empty credentials are rejected | [Refer](Testing-Instructions-for-Release-Flows#empty-credentials-are-rejected) |  |
| Backend | A wrong Admin key is rejected | [Refer](Testing-Instructions-for-Release-Flows#a-wrong-admin-key-is-rejected) |  |
| Backend | The Admin key is rejected as the Search key | [Refer](Testing-Instructions-for-Release-Flows#the-admin-key-is-rejected-as-the-search-key) |  |
| Backend | The index prefix only allows letters, numbers and underscores | [Refer](Testing-Instructions-for-Release-Flows#the-index-prefix-only-allows-letters-numbers-and-underscores) |  |
| Backend | `wp-config.php` constants lock their fields | [Refer](Testing-Instructions-for-Release-Flows#wp-configphp-constants-lock-their-fields) |  |
| Backend | Hiding the Algolia logo | [Refer](Testing-Instructions-for-Release-Flows#hiding-the-algolia-logo) |  |
| Backend | Insights records click events | [Refer](Testing-Instructions-for-Release-Flows#insights-records-click-events) |  |

[Back to top](#contents)

## Indexing

| User Type | Flow Name | Testing Instruction | Status |
|---|---|---|---|
| Backend | Re-indexing All posts gives the right count | [Refer](Testing-Instructions-for-Release-Flows#re-indexing-all-posts-gives-the-right-count) |  |
| Backend | Re-indexing post type indexes gives the right counts | [Refer](Testing-Instructions-for-Release-Flows#re-indexing-post-type-indexes-gives-the-right-counts) |  |
| Backend | Only terms in use are indexed | [Refer](Testing-Instructions-for-Release-Flows#only-terms-in-use-are-indexed) |  |
| Backend | Only authors with posts are indexed | [Refer](Testing-Instructions-for-Release-Flows#only-authors-with-posts-are-indexed) |  |
| Backend | Leaving the page during a re-index warns you | [Refer](Testing-Instructions-for-Release-Flows#leaving-the-page-during-a-re-index-warns-you) |  |
| Backend | Long posts are split into records | [Refer](Testing-Instructions-for-Release-Flows#long-posts-are-split-into-records) |  |
| Backend | `ALGOLIA_SPLIT_POSTS` keeps long posts as one record | [Refer](Testing-Instructions-for-Release-Flows#algolia_split_posts-keeps-long-posts-as-one-record) |  |
| Backend | Push settings | [Refer](Testing-Instructions-for-Release-Flows#push-settings) |  |

[Back to top](#contents)

## Security

| User Type | Flow Name | Testing Instruction | Status |
|---|---|---|---|
| Backend | Editors can't re-index or push settings | [Refer](Testing-Instructions-for-Release-Flows#editors-cant-re-index-or-push-settings) |  |
| Backend | Requests without a valid nonce are refused | [Refer](Testing-Instructions-for-Release-Flows#requests-without-a-valid-nonce-are-refused) |  |

[Back to top](#contents)

## Sync

| User Type | Flow Name | Testing Instruction | Status |
|---|---|---|---|
| Backend | Editing, trashing and deleting a post stay in sync | [Refer](Testing-Instructions-for-Release-Flows#editing-trashing-and-deleting-a-post-stay-in-sync) |  |
| Backend | Unpublished posts are removed | [Refer](Testing-Instructions-for-Release-Flows#unpublished-posts-are-removed) |  |
| Backend | Password-protected posts are removed | [Refer](Testing-Instructions-for-Release-Flows#password-protected-posts-are-removed) |  |
| Backend | Scheduled posts aren't indexed until they publish | [Refer](Testing-Instructions-for-Release-Flows#scheduled-posts-arent-indexed-until-they-publish) |  |
| Backend | Child page URLs update after a parent slug change | [Refer](Testing-Instructions-for-Release-Flows#child-page-urls-update-after-a-parent-slug-change) |  |
| Backend | Featured image changes sync | [Refer](Testing-Instructions-for-Release-Flows#featured-image-changes-sync) |  |
| Backend | Custom field changes don't sync | [Refer](Testing-Instructions-for-Release-Flows#custom-field-changes-dont-sync) |  |
| Backend | Uploading, editing and deleting an image stay in sync | [Refer](Testing-Instructions-for-Release-Flows#uploading-editing-and-deleting-an-image-stay-in-sync) |  |
| Backend | Images attached to a draft aren't indexed | [Refer](Testing-Instructions-for-Release-Flows#images-attached-to-a-draft-arent-indexed) |  |
| Backend | A new tag added in the block editor is indexed | [Refer](Testing-Instructions-for-Release-Flows#a-new-tag-added-in-the-block-editor-is-indexed) |  |
| Backend | A new tag typed by name is indexed | [Refer](Testing-Instructions-for-Release-Flows#a-new-tag-typed-by-name-is-indexed) |  |
| Backend | Renaming a tag updates the posts that use it | [Refer](Testing-Instructions-for-Release-Flows#renaming-a-tag-updates-the-posts-that-use-it) |  |
| Backend | Renaming a tag used by more than 50 posts shows a notice | [Refer](Testing-Instructions-for-Release-Flows#renaming-a-tag-used-by-more-than-50-posts-shows-a-notice) |  |
| Backend | Editing a tag shared by a post and a page | [Refer](Testing-Instructions-for-Release-Flows#editing-a-tag-shared-by-a-post-and-a-page) |  |
| Backend | Deleting a tag removes it | [Refer](Testing-Instructions-for-Release-Flows#deleting-a-tag-removes-it) |  |
| Backend | Changing an author's display name syncs | [Refer](Testing-Instructions-for-Release-Flows#changing-an-authors-display-name-syncs) |  |
| Backend | An author's first post indexes them | [Refer](Testing-Instructions-for-Release-Flows#an-authors-first-post-indexes-them) |  |
| Backend | Deleting an author's only post removes them | [Refer](Testing-Instructions-for-Release-Flows#deleting-an-authors-only-post-removes-them) |  |
| Backend | Deleting a user removes them | [Refer](Testing-Instructions-for-Release-Flows#deleting-a-user-removes-them) |  |

[Back to top](#contents)

## Autocomplete

| User Type | Flow Name | Testing Instruction | Status |
|---|---|---|---|
| Backend | Autocomplete with no indexes shows a warning | [Refer](Testing-Instructions-for-Release-Flows#autocomplete-with-no-indexes-shows-a-warning) |  |
| Backend | Saving autocomplete settings | [Refer](Testing-Instructions-for-Release-Flows#saving-autocomplete-settings) |  |
| Backend | Reordering autocomplete sections | [Refer](Testing-Instructions-for-Release-Flows#reordering-autocomplete-sections) |  |
| Backend | Changing a section's label and number of suggestions | [Refer](Testing-Instructions-for-Release-Flows#changing-a-sections-label-and-number-of-suggestions) |  |
| Backend | Turning off an autocomplete card | [Refer](Testing-Instructions-for-Release-Flows#turning-off-an-autocomplete-card) |  |
| Backend | Autocomplete debounce | [Refer](Testing-Instructions-for-Release-Flows#autocomplete-debounce) |  |
| Frontend | The Legacy dropdown works with mouse and keyboard | [Refer](Testing-Instructions-for-Release-Flows#the-legacy-dropdown-works-with-mouse-and-keyboard) |  |
| Frontend | Autocomplete handles typos | [Refer](Testing-Instructions-for-Release-Flows#autocomplete-handles-typos) |  |
| Frontend | Some search boxes don't get autocomplete | [Refer](Testing-Instructions-for-Release-Flows#some-search-boxes-dont-get-autocomplete) |  |
| Frontend | The Modern template doesn't attach without a container | [Refer](Testing-Instructions-for-Release-Flows#the-modern-template-doesnt-attach-without-a-container) |  |
| Frontend | The Modern template works with a container | [Refer](Testing-Instructions-for-Release-Flows#the-modern-template-works-with-a-container) |  |

[Back to top](#contents)

## Search

| User Type | Flow Name | Testing Instruction | Status |
|---|---|---|---|
| Frontend | Native WordPress search mode | [Refer](Testing-Instructions-for-Release-Flows#native-wordpress-search-mode) |  |
| Frontend | Algolia with the theme's search template | [Refer](Testing-Instructions-for-Release-Flows#algolia-with-the-themes-search-template) |  |
| Frontend | Searching, filtering and paging on the InstantSearch page | [Refer](Testing-Instructions-for-Release-Flows#searching-filtering-and-paging-on-the-instantsearch-page) |  |
| Frontend | Legacy and Modern InstantSearch templates | [Refer](Testing-Instructions-for-Release-Flows#legacy-and-modern-instantsearch-templates) |  |
| Frontend | A theme can override the search template | [Refer](Testing-Instructions-for-Release-Flows#a-theme-can-override-the-search-template) |  |
| Frontend | InstantSearch on a block theme | [Refer](Testing-Instructions-for-Release-Flows#instantsearch-on-a-block-theme) |  |
| Frontend | Empty searches | [Refer](Testing-Instructions-for-Release-Flows#empty-searches) |  |
| Frontend | Searches with no results | [Refer](Testing-Instructions-for-Release-Flows#searches-with-no-results) |  |

[Back to top](#contents)

## WP-CLI

| User Type | Flow Name | Testing Instruction | Status |
|---|---|---|---|
| Backend | `wp algolia reindex` with no arguments | [Refer](Testing-Instructions-for-Release-Flows#wp-algolia-reindex-with-no-arguments) |  |
| Backend | `wp algolia reindex` for one index | [Refer](Testing-Instructions-for-Release-Flows#wp-algolia-reindex-for-one-index) |  |
| Backend | `wp algolia reindex` with the prefix in the index name | [Refer](Testing-Instructions-for-Release-Flows#wp-algolia-reindex-with-the-prefix-in-the-index-name) |  |
| Backend | `wp algolia reindex` with an index name and `--all` | [Refer](Testing-Instructions-for-Release-Flows#wp-algolia-reindex-with-an-index-name-and---all) |  |
| Backend | `wp algolia reindex` with an out-of-range batch | [Refer](Testing-Instructions-for-Release-Flows#wp-algolia-reindex-with-an-out-of-range-batch) |  |
| Backend | `wp algolia reindex --all` keeps existing records | [Refer](Testing-Instructions-for-Release-Flows#wp-algolia-reindex---all-keeps-existing-records) |  |
| Backend | `wp algolia reindex --all --clear` empties indexes first | [Refer](Testing-Instructions-for-Release-Flows#wp-algolia-reindex---all---clear-empties-indexes-first) |  |
| Backend | `wp algolia reindex --all` with no enabled indexes | [Refer](Testing-Instructions-for-Release-Flows#wp-algolia-reindex---all-with-no-enabled-indexes) |  |
| Backend | `wp algolia reindex` with no API keys | [Refer](Testing-Instructions-for-Release-Flows#wp-algolia-reindex-with-no-api-keys) |  |

[Back to top](#contents)

## Admin

| User Type | Flow Name | Testing Instruction | Status |
|---|---|---|---|
| Backend | Plugin notices only show on Algolia screens | [Refer](Testing-Instructions-for-Release-Flows#plugin-notices-only-show-on-algolia-screens) |  |
| Backend | Site Health shows the plugin's status | [Refer](Testing-Instructions-for-Release-Flows#site-health-shows-the-plugins-status) |  |
| Backend | Site Health works with no keys | [Refer](Testing-Instructions-for-Release-Flows#site-health-works-with-no-keys) |  |
| Backend | Missing PHP extensions show a notice | [Refer](Testing-Instructions-for-Release-Flows#missing-php-extensions-show-a-notice) |  |
| Backend | The admin footer | [Refer](Testing-Instructions-for-Release-Flows#the-admin-footer) |  |
| Backend | The Premium Support, WooCommerce and SEO screens load | [Refer](Testing-Instructions-for-Release-Flows#the-premium-support-woocommerce-and-seo-screens-load) |  |
| Backend | The Pro requirements check is accurate | [Refer](Testing-Instructions-for-Release-Flows#the-pro-requirements-check-is-accurate) |  |

[Back to top](#contents)

## Integrations

| User Type | Flow Name | Testing Instruction | Status |
|---|---|---|---|
| Backend | WooCommerce internals aren't offered as indexes | [Refer](Testing-Instructions-for-Release-Flows#woocommerce-internals-arent-offered-as-indexes) |  |
| Backend | WooCommerce products are indexed | [Refer](Testing-Instructions-for-Release-Flows#woocommerce-products-are-indexed) |  |
| Backend | Editing a variable product | [Refer](Testing-Instructions-for-Release-Flows#editing-a-variable-product) |  |
| Backend | Yoast SEO | [Refer](Testing-Instructions-for-Release-Flows#yoast-seo) |  |
| Backend | WPML | [Refer](Testing-Instructions-for-Release-Flows#wpml) |  |
| Backend | WP All Import | [Refer](Testing-Instructions-for-Release-Flows#wp-all-import) |  |
| Backend | WPBakery | [Refer](Testing-Instructions-for-Release-Flows#wpbakery) |  |
| Backend | W3 Total Cache | [Refer](Testing-Instructions-for-Release-Flows#w3-total-cache) |  |
| Backend | ClassicPress | [Refer](Testing-Instructions-for-Release-Flows#classicpress) |  |

[Back to top](#contents)
