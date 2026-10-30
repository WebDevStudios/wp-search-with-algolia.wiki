Which flows to run depends on the kind of release. Set up the site with [Test Setup](Test-Setup) first.

| Release | Run |
|---|---|
| **Patch** (e.g. 3.0.1 → 3.0.2) | [Critical Flows](Critical-Flows) only |
| **Minor** (e.g. 3.1.0) | [Critical Flows](Critical-Flows), then every [regression check](Release-Flows#regression-checks), then every [Release Flows](Release-Flows#contents) area the release changed |
| **Major** (e.g. 4.0.0), or a new WordPress major | [Critical Flows](Critical-Flows), then all of the [Release Flows](Release-Flows) |

**Picking the changed areas:** read the release's changelog and pull requests, and run every flow in each area they touch (see the [Release Flows contents](Release-Flows#contents)). If you're not sure whether an area changed, include it.

For a minor or major release, also run the Pro wiki's [Free Plugin with Pro Active](https://github.com/WebDevStudios/wp-search-with-algolia-pro/wiki/Release-Flows#free-plugin-with-pro-active) flows.

Copy the tables you're running into the release's QA ticket and fill in **Status**.
