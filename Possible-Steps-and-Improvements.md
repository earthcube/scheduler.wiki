# How we might view the present structure of the summoning.
This has implications on how we structure the dagster system

## Logic:
* each organization is like a schema in a database. Fully independent, but in same database
* each source is like a table in the database
* each jsonld-url is like a row in a source database table (there can be multiple jsonlds on a page)

# Rethink data loading
Goal is to allow for one set of tasks to 'summon' and second to be customized for a community. In EarhtCube use case, this would be load to graph, summary, and build a Tennant for  multiple communities.
In others, this workflow would be customize for a different set of tasks.

* [x] one harvester to summon, and create release files.
   * [x] a set of realize files would be pushed to create a community/Tennant. 
   * [x] Generate reports on summon, and graph information from 'release' file.
* then define a list of sources for a 'Tennant' that would load a list of sources into a graph store(s) and build a UI
  * [x] this would mean a **sensor** to watch for release files, and execute steps: 
     * (EC) generate summary
     * [x] prune
     * [x] load to graph

     * (EC) we may need a prune for _summary graph, too.

     * generate reports on what loaded to graph.

## Priorities:
* Steps
  * [x] Weekly report
  * [x] dagster metadata for runtime of gleaner and nabu steps
  * re-summon count from missing
  * duplicate report.. if it looks like it can be done quickly.
* [x] configuration
  * [x] context and resource configuration

## Duplicate

### single source
for inside a source, we can just check the URL's. But there can be more than one for a page.

### between sources
If files are duplicated between sources, we might want duplicate detection. Ideas

* we realize that there will be duplicate records. We have bucket url report with sha's and csv's
  * first pass: are the sha's the same 
  * second pass: x-meta-url's the same 
     * if the same url exists in two different sources, then this is different the the same url in a single source. Most likely a match.
  * third pass: titles. are titles similar.. can we do this with release files and AI?


# Improvements:
* capture how long they ran as meta of gleaner and nabu
* (dagster metatadata) some things are really "assets" where we might attach metadata about things like, Sitemap Counts, Summoned Counts.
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

# Steps:
* [x] (long term) start with a list of sources, create partition for each source.
* sitemap count, and store sitemap files. Do this with a dagster_aws resource so that it will be kept locally, then stored in s3 during a run
* [x] gleaner logs: parse the tar file, and extract repository report, put information in metadata.
* [x] Missing report:
  * [x] summon count. From missing report(s), Put the summon count, and other stats in metadata in an asset. ( assetname: {SOURCE}_missing )
  * create an asset of the url's that did not get harvested/loaded. Future. Create a sensor to analyze/rerun those url's . I think if list is same, then sensor does not run. If it differs, then it should run.

* weekly report
  * create an asset, and add asset metadata. That way it can be plotted in the dagster UI, also.
* duplicate report
  * grab bucket_url.csv, from sources, and see if there are duplicates of sha's and url's between sources
    *  We expect that within a source, we need to dedupe url's since a page can (and examples exist) have more than one jsonld.

