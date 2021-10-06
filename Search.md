The search functionality is provided by algolia and is known as [algolia DocSearch](https://docsearch.algolia.com/)
## Relevant issues
For details, look through the issue comments

- add search box [#73](https://github.com/MDAnalysis/MDAnalysis.github.io/issues/73)
- restrict DocSearch to relevant parts of the site [#77](https://github.com/MDAnalysis/MDAnalysis.github.io/issues/77)
- sitemapindex [#79](https://github.com/MDAnalysis/MDAnalysis.github.io/issues/79)

## Configuration

To change the configuration, make a PR against https://github.com/algolia/docsearch-configs/blob/master/configs/mdanalysis.json

The syntax is explained at https://docsearch.algolia.com/docs/config-file/

## Working with sitemaps

* [sitemap.org protocol definition](https://www.sitemaps.org/protocol.html) (defines sitemap)
* validators
  * https://www.xml-sitemaps.com/validate-xml-sitemap.html 




## When making a PR

Please:
- provide enough information so that others can review your pull request.
- double check [the dedicated documentation available here](https://community.algolia.com/docsearch/documentation/)
- try [to implement the recommendations](https://community.algolia.com/docsearch/documentation/docsearch/recommendations/)
- please feature [a sitemap](https://www.sitemaps.org/), it will be the most complete source of truth for our crawling.
- [Allow edits from maintainer](https://help.github.com/en/articles/allowing-changes-to-a-pull-request-branch-created-from-a-fork)