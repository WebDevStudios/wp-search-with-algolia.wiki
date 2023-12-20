The available filters and how to use them to customize the behavior.

## Introduction

Filters are a way to alter data during the lifecycle of a request.

## Filter Example

The plugin has an exclude mechanism to not display certain post types in the admin UI.

By default, the following post types are disabled:
- nav_menu_item
- revision
- custom_css
- customize_changeset
- oembed_cache
- user_request
- wp_block
- wp_global_styles
- wp_navigation
- wp_template
- wp_template_part
- kr_request_token
- kr_access_token
- deprecated_log
- async-scan-result
- scanresult


For example, if you have a plugin that is introducing a custom content type, but it is meant to be used internally and you don't want to expose it for indexing.

> Note, this filter is for the Autocomplete content type exclusion.

```php
<?php
function my_exclude_custom_post_type( array $exclude ) {
    $exclude[] = 'custom_post_type';

    return $exclude;
}
add_filter( 'algolia_excluded_post_types', 'my_exclude_custom_post_type' );
```

Your custom_post_type will no longer appear for indexing in the indexing screen. This will also disable tasks being generated for that content type.

> For excluding a post type from Instantsearch and "Search Page" settings, use a variation of the following hook and function. With this hook, we've already fetched all the post types that have `exclude_from_search` set to false, so we need to remove instead of add.

```php
<?php
function my_exclude_searchable_custom_post_type( array $post_types ) {
    if ( array_key_exists( 'custom_post_type', $post_types ) ) {
        unset( $post_types['custom_post_type'] );
    }

    return $post_types;
}
add_filter( 'algolia_searchable_post_types', 'my_exclude_searchable_custom_post_type' );
```

## Filters Reference

Here is the list of all available Filters.

| Filter Name                                                  | Params                                                                                                        |
|--------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|
| algolia\_autocomplete\_config                                | $config                                                                                                       |
| algolia\_autocomplete\_input\_selector                       | string $input\_selector, defaults to "input[name='s']:not('.no-autocomplete')"                                |
| algolia\_excluded\_post\_types                               | array $exclude, defaults to array( 'nav\_menu\_item', revision' )                                             |
| algolia\_excluded\_taxonomies                                | array $exclude, defaults to array( 'nav_menu', link_category', 'post\_format', 'wp_theme', wp_template_part_area )                               |
| algolia\_should\_index\_searchable\_post                     | bool $should\_index, WP\_Post $post                                                                           |
| algolia\_searchable\_post\_{$post\_type}\_shared\_attributes | array $shared\_attributes, WP\_Post $post                                                                     |
| algolia\_searchable\_posts\_index\_settings                  | array $settings                                                                                               |
| algolia\_searchable\_post\_shared\_attributes                | array $shared\_attributes, WP\_Post $post                                                                     |
| algolia\_searchable\_post\_content                           | string $content                                                                                               |
| algolia\_searchable\_posts\_index\_synonyms                  | array $synonyms                                                                                               |
| algolia\_should\_force\_settings\_update                     | bool $should\_force\_update (default: false), string $index\_id                                               |
| algolia\_should\_index\_post                                 | bool $should\_index, WP\_Post $post                                                                           |
| algolia\_should\_wait\_on\_delete\_item                      | bool $value, WP\_Post $post, array $records                                                                   |
| algolia\_post\_shared\_attributes                            | array $shared\_attributes, WP\_Post $post                                                                     |
| algolia\_post\_{$post\_type}\_shared\_attributes             | array $shared\_attributes, WP\_Post $post                                                                     |
| algolia\_post\_content                                       | string $content                                                                                               |
| algolia\_post\_records                                       | array $records, WP\_Post $post                                                                                |
| algolia\_post\_{$post\_type}\_records                        | array $records, WP\_Post                                                                                      |
| algolia\_posts\_index\_settings                              | array $settings, string $post\_type                                                                           |
| algolia\_posts\_{$post\_type}\_index\_settings               | array $settings                                                                                               |
| algolia\_posts\_index\_synonyms                              | array $synonyms, string $post\_type                                                                           |
| algolia\_posts\_{$post\_type}\_index\_synonyms               | array $synonyms                                                                                               |
| algolia\_should\_index\_term                                 | bool $should\_index, WP\_Term/object $term                                                                    |
| algolia\_term\_record                                        | array $record, WP\_Term/object$term                                                                           |
| algolia\_term\_{$taxonomy}\_record                           | array $record, WP\_Term/object $term                                                                          |
| algolia\_terms\_index\_settings                              | array $settings                                                                                               |
| algolia\_terms\_{$taxonomy}\_index\_settings                 | array $settings                                                                                               |
| algolia\_terms\_index\_synonyms                              | array $synonyms, string $taxonomy                                                                             |
| algolia\_should\_index\_user                                 | bool $should\_index, WP\_User $user                                                                           |
| algolia\_user\_record                                        | array $record, WP\_User $user                                                                                 |
| algolia\_users\_index\_settings                              | array $settings                                                                                               |
| algolia\_users\_index\_synonyms                              | array $synonyms                                                                                               |
| algolia\_index\_replicas                                     | array $replicas, Algolia\_Index $index                                                                        |
| algolia\_{$index\_id}\_index\_replicas                       | array $replicas, Algolia\_Index $index                                                                        |
| algolia\_config                                              | array $config                                                                                                 |
| algolia\_indexing\_batch\_size                               | int $batch\_size (default: 100)                                                                              |
| algolia\_{$index\_id}\_indexing\_batch\_size                 | int $batch\_size                                                                                             |
| algolia\_templates\_path                                     | string $path (default: 'algolia/')                                                                            |
| algolia\_template\_locations                                 | array $locations                                                                                              |
| algolia\_default\_template                                   | string $template, string $file                                                                                |
| algolia\_search\_params                                      | array $params                                                                                                 |
| algolia\_search\_order\_by                                   | string $attribute\_name                                                                                      |
| algolia\_search\_order                                       | string $order                                                                                                 |
| algolia\_should\_override\_search\_with\_instantsearch       | bool $bool (default: depending on configuration)                                                              |
| algolia\_should\_override\_autocomplete                      | bool $enabled (default: depending on configuration)                                                           |
| algolia\_post\_images\_sizes                                 | array $sizes (default: only the 'thumbnail' size)                                                             |
| algolia\_get\_post\_images                                   | array $images (default: only the info about the 'thumbnail' size)                                             |
| algolia\_get\_synced\_indices\_ids                           | array $ids                                                                                                    |
| algolia\_strip\_patterns                                     | array $noise\_patterns (default: regular expressions to strip comments, cdata, script, style, code, and pre) |
| algolia\_searchable\_post\_types                             | array $post\_types                                                                                           |
| algolia\_native\_search\_index\_id                           | string $index\_id                                                                                            |
| algolia\_should\_require\_search\_client                     | bool $bool, (default: true, loads the included Algolia search client library)                                 |
| algolia\_changes\_watchers                                   | array $watchers (default: Post, Term, User watchers), array $indices                                          |
| algolia\_clear\_index\_if\_existing                          | bool $bool (default: true)                                                                                    |
| algolia\_get\_post\_object\_id                               | string $value Post ID concatenated with the index of the split post record. Separated by dash                 |
| algolia\_http\_client\_options                               | array $options Array of HttpClientInterface options                                                           |
| algolia\_indices                                             | array $indices Array of available indices to load                                                             |
| algolia\_load\_scripts\_in\_footer                           | bool $value Filters whether or not to load javascript assets in the footer. (default: true)                   |
| algolia\_update\_records                                     | array $records Array of records to be reindexed, $page Current page being reindexed. $value Current ID        |
| algolia\_re\_index\_records                                  | array $records Array of records to be re-indexed                                                              |
| algolia\_search\_highlighting\_enable\_bundled\_styles       | bool $value Whether or not to output hightlight styles. (default: true)                                       |
| algolia\_search\_highlighting\_enabled                       | bool $value Whether or not highlight is enabled. (default: true)                                              |
| algolia\_searchable\_post\_records                           | array $records, WP\_Post $post                                                                                |
| algolia\_searchable\_post\_{$post\_type}\_records            | array $records, WP\_Post $post                                                                                |
| algolia\_should\_filter\_query                               | bool $should\_filter, WP\_Query $query                                                                        |
| algolia\_theme\_templates\_dirname                           | string $path Name of the folder to look for in the active theme                                               |
| algolia\_ua\_integration\_name                               | string $value Name to use for the integration user agent                                                      |
| algolia\_ua\_integration\_version                            | string $value Version use for the integration user agent                                                      |
| algolia\_watch\_post\_meta\_keys                             | array $keys, int $object\_id. Array of post meta keys to watch for changes on to trigger update               |
| algolia\_watch\_term\_meta\_keys                             | array $keys, int, $object_id, Array of term meta keys to watch for changes on to trigger update
| algolia\_watch\_user\_meta\_keys                             | array $keys, int, $object_id, Array of user meta keys to watch for changes on to trigger update
| algolia\_custom\_template\_location                          | null $value, string $file Custom server path to load a template file from. Second parameter is the template file being requested.

`algolia_custom_template_location` is available in version 2.5.0 and later.
