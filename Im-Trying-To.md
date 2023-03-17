- [Customize Autocomplete](#customize-autocomplete)
- [Customize InstantSearch](#customize-instantsearch)
- [Customize content being indexed](#customize-content-being-indexed)
  * [Control whether content should be indexed on a per-item basis](#control-whether-content-should-be-indexed-on-a-per-item-basis)
    + [Posts](#posts)
    + [Terms](#terms)
    + [Users](#users)
  * [Add custom meta data to my indexed post objects.](#add-custom-meta-data-to-my-indexed-post-objects)
  * [Restricting post types from being indexed](#restricting-post-types-from-being-indexed)
    + [Autocomplete](#autocomplete)
    + [Instantsearch](#instantsearch)

## Customize Autocomplete

## Customize InstantSearch

## Customize content being indexed

### Control whether content should be indexed on a per-item basis

If you need to control whether or not content is indexed, on a per-item basis, you can use the following filters. Each filter includes a boolean value for whether or not to index, as well as the current item object being considered. If a post, it'll be a `WP_Post` object, terms will receive a `WP_Term` object, and users will receive a `WP_User` object. You will want to return true if the item should still be indexed, or false if it should not be indexed.

#### Posts

Searchable/Instantsearch:
`algolia_should_index_searchable_post`

Autocomplete:
`algolia_should_index_post`

#### Terms

`algolia_should_index_term`

#### Users

`algolia_should_index_user`

### Add custom meta data to my indexed post objects.

Even though [Advanced Custom Fields](Advanced-Custom-Fields) is specific to Advanced Custom Fields, the code is largely the same even if you're not using ACF. You would need to change the examples from using `get_field()` to `get_post_meta()`.

### Restricting specific post types from being indexed

#### Autocomplete

Make use of `algolia_excluded_post_types` filter to exclude specific post types. See example filter callback at [Filter Hooks](Filter-Hooks#filter-example)

#### Instantsearch

You will need to intercept the found searchable post types and remove them from an array, instead of pushing the post type into an array. This is reverse from the available filter for Autocomplete.

```
function wds_algolia_exclude_searchable_post_types( $searchable_post_types ) {
	$remove = [ 'movie', 'tv_show' ];
	foreach( $searchable_post_types as $key => $type ) {
		if ( in_array( $key, $remove ) ) {
			unset( $searchable_post_types[ $key ] );
		}
	}
	return $searchable_post_types;
}
add_filter( 'algolia_searchable_post_types', 'wds_algolia_exclude_searchable_post_types' );
```
