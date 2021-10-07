The search functionality is provided by algolia and is known as [algolia DocSearch](https://docsearch.algolia.com/)

## Documentation

### Hosted search
We are using the hosted search option where Algolia runs the docsearch-scraper.

* [docsearch v2 (legacy) docs](https://docsearch.algolia.com/docs/legacy/dropdown) — we are still using v2 but they are [migrating v2 to v3](https://docsearch.algolia.com/docs/migrating-from-legacy)
  * [FAQ v2](https://docsearch.algolia.com/docs/legacy/faq)
* [docsearch v3 docs](https://docsearch.algolia.com/docs/what-is-docsearch)
  * [FAQ v3](https://docsearch.algolia.com/docs/faq)
* [docsearch Discourse forum](https://discourse.algolia.com/tag/docsearch)

### specific issues

* [Experience and advice for dealing with indexing of code in software documentation?](https://discourse.algolia.com/t/experience-and-advice-for-dealing-with-indexing-of-code-in-software-documentation/8307): indexing `pre` and `code` tags? [faq Advice: don't](https://docsearch.algolia.com/docs/faq#can-you-index-code-samples) but you could add selectors for valuable occurrences (but we cannot easily do it in sphinx-generated docs).

### docsearch-scraper
One can run the scraper by oneself and then serve that index. That's also recommended for debugging. If we do this, here are links to get started:
* repo https://github.com/algolia/docsearch-scraper


## Relevant issues
For details, look through the issue comments

- add search box [#73](https://github.com/MDAnalysis/MDAnalysis.github.io/issues/73)
- restrict DocSearch to relevant parts of the site [#77](https://github.com/MDAnalysis/MDAnalysis.github.io/issues/77)
- sitemapindex [#79](https://github.com/MDAnalysis/MDAnalysis.github.io/issues/79)

## Configuration

To change the configuration, make a PR against https://github.com/algolia/docsearch-configs/blob/master/configs/mdanalysis.json

The syntax is explained at https://docsearch.algolia.com/docs/config-file/

In order for anything to be indexed it must match one of the **selectors**
- levels are mapped to heading tags
- text is mapped to p, li, and similar tags
- examine the produced documentation with the Firefox Web Developer Tool or similar to see which CSS elements apply to the content that should be indexed

Example selectors
```xml
selectors": {
    "lvl0": "[itemprop='articleBody'] > .section h1, .page h1, .post h1, .body > .section h1",
    "lvl1": "[itemprop='articleBody'] > .section h2, .page h2, .post h2, .body > .section h2",
    "lvl2": "[itemprop='articleBody'] > .section h3, .page h3, .post h3, .body > .section h3",
    "lvl3": "[itemprop='articleBody'] > .section h4, .page h4, .post h4, .body > .section h4",
    "lvl4": "[itemprop='articleBody'] > .section h5, .page h5, .post h5, .body > .section h5",
    "text": "[itemprop='articleBody'] > .section p, .page p, .post p, .body > .section p, [itemprop='articleBody'] > .section li, .page li, .post li, .body > .section li"
  },
```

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