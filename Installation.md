# WP Search with Algolia plugin Installation

WP Search with Algolia system requirements and plugin installation.

## About pricing

This plugin relies on the [Algolia service](https://www.algolia.com/), which requires you to create an account at https://www.algolia.com/users/sign_up.

Algolia offers its Search as a service provider on a incremental payment program, including a free Community Plan which includes 10,000 records & 100,000 operations per month. Beyond that, plans start at $35/month.

<div class="alert alert-warning">
Note that there isn’t a direct correlation between the number of posts in WordPress and the number of records in Algolia.
Also note that Algolia only offers support to paying plans.
On average, you can expect to have about 10 times more records in Algolia than you have posts, though this is not a golden rule and you could end up with more records.
</div>

## Server requirements

The WP Search with Algolia plugin for WordPress has a few system requirements to be able to work properly.

You will need to make sure your server meets the following requirements:

- WordPress 5.0+
- PHP 7.2 or greater
- MySQL 5.6 or greater
- cURL PHP extension
- JSON PHP extension
- mbstring PHP extension
- OpenSSL greater than 1.0.1

<div class="alert alert-info">
It is possible that the plugin might work on lower versions of the listed requirements. However, we recommend you use up to date versions for PHP and WordPress as breaking changes may be introduced in the future.
</div>

## Plugin Installation

**If you have the _Search by Algolia – Instant & Relevant results_ plugin installed, please deactivate it first.**

From your WordPress dashboard:

1. Visit Plugins > Add New
2. Search for “WP Search with Algolia”
3. Activate WP Search with Algolia from your Plugins page
4. Click on the new menu item “Algolia Search” and enter your API keys
5. [Read the step by step configuration guide](https://github.com/WebDevStudios/wp-search-with-algolia/wiki/Getting-Started)

