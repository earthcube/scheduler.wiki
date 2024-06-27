Just some ideas.

Rework the ops and jobs so that they are not generated, but instead take a list of soruces, and run a schedule.

Begin with assets.
* step 0: ~~all that environment  stuff is moved into a configuration object.~~
* Step 1: ~~sources. Store in s3, when it changes, then run to generate a set of source assets.~~ almost. config is in s3
What would happen if we redid so that the 'pygen' tool generated 'source' assets.

Step 2. ~~A scheduler, runs the list of source assets.
The ops take a configuration that has the source, ~~

Do we grab a sitemap and store as an asset?

Step 2.1 ~~an op generates a relasee file~~

step 3. ~~sensor picks up that an updated release file was generated, and runs the load steps, and report steps.~~
Here some multi-asset approach is needed. If nothing is updated, we just need a report that we ran, we conquered. nothing changed. 

Step 4. ui is created? tested in ui.