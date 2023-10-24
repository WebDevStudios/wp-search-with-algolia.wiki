The available actions and how to use them.

## Introduction

Actions are a way to execute code at a given point in time throughout the lifecyle of your WordPress website.

## Action Example

Let's say we want to log every post indexing task.

```php
<?php

function mb_log_posts_index_updated( $post ) {
    $log = print_r( $post->to_array(), true );
    file_put_contents( '../mb_logs.txt', $log, FILE_APPEND );
}

add_action( 'algolia_posts_index_post_updated', 'mb_log_post_index_updated' );
```

Note that an action does not need to return anything.

In this example, an array representation of the post that has been re-indexed would be logged.

## Actions Reference

Here is the list of all available Actions.

| Action Name                                                     | Params                        |
|-----------------------------------------------------------------|-------------------------------|
| algolia\_re\_indexed\_items                                     | string $index_id              |
| algolia\_de\_indexed\_items                                     | string $index_id              |
| algolia\_autocomplete\_scripts                                  | *none*                        |
| algolia\_instantsearch\_scripts                                 | *none*                        |
| algolia\_before\_get\_records                                   | mixed $item                   |
| algolia\_after\_get\_records                                    | mixed $item                   |
| algolia\_posts\_index\_post\_updated                            | WP_Post $post, array $records |
| algolia\_posts\_index\_post\_{$post\_type}\_updated             | WP_Post $post, array $records |
| algolia\_searchable\_posts\_index\_post\_updated                | WP_Post $post, array $records |
| algolia\_searchable\_posts\_index\_post\_{$post\_type}\_updated | WP_Post $post, array $records |
| algolia\_instantsearch\_after\_hit                              | none                          |
| algolia\_autocomplete\_after\_hit                               | none                          |
