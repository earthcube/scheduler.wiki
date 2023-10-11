Priorities:
* Steps
  * Weekly report
  * meta for runtime of gleaner and nabu steps
  * summon count from missing
  * duplicate report.. if it looks like it can be done quickly.
* configuration
  * context and resource configuration

Logic:
* each organization is like a schema in a database. Fully independent, but in same database
* each source is like a table in the database
* each jsonld-url is like a row in a source database table (there can be multiple jsonlds on a page)

* we realize that there will be duplicate records.
  * first pass: are the sha's the same
  * second pass: x-meta-url's the same
  * third pass: titles. are titles similar.. can we do this with release files and AI?


Improvements:
* capture how long they ran as meta of gleaner and nabu
* some things are really "assets" where we might attach metadata about things like, Sitemap Counts, Summoned Counts.
  * so change to asset, and associate 'metadata' with the former 'op'
* use a context object that it passed around, put metadata into object. at end of successful run we can add metadata for all stats.
* use resourceConfigurations that can be configured per run
* backfill/add missing harvests
* production and development configuration
  * use configuration and resource configurations so we can change
* dynamic/static partitions.
  * start with 
* change missing to a single report name... still collect twice, but let's only keep the one report for simplicity.
* asset checks
  * figure out how to add some asset checks

Steps:
* (long term) start with a list of sources, create partition for each source.
* sitemap count, and store sitemap files. Do this with a dagster_aws resource so that it will be kept locally, then stored in s3 during a run
* gleaner logs: parse the tar file, and extract repository report, put information in metadata.
* Missing report:
  * summon count. From missing report(s), Put the summon count, and other stats in metadata in an asset. ( assetname: {SOURCE}_missing )
  * create an asset of the url's that did not get harvested/loaded. Future. Create a sensor to analyze/rerun those url's . I think if list is same, then sensor does not run. If it differs, then it should run.

* weekly report
  * create an asset, and add asset metadata. That way it can be plotted in the dagster UI, also.
* duplicate report
  * grab bucket_url.csv, from sources, and see if there are duplicates of sha's and url's between sources
    *  We expect that within a source, we need to dedupe url's since a page can (and examples exist) have more than one jsonld.

