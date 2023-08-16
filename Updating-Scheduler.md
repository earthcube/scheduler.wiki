We are getting ready to land a big set of changes, but at the same time this might be how we test for 'DeCoder' Production

Dagster pulls code into a grpc server for each workspace on the deamon. 
The hope that was if we separated the GRPC server from the daemon, that this would let us restart the GRPC container and not
lose connections (docker wait) calls.

It looks like that it not the case. Restarting the GRCP server restarts the code. Running processes get lost

Now, we can change the code under the GRPC server, and that will not effect the running code (I hope). Might try the docker per graph/op approach.

This is different from the first approach which use a volume containing 'config' mounts.
* need to add container that populates a volume
  * pull from github, build generated code, move workflows to volume
* use volumes_from to mount changed files in the dagster deamon.

# **older notes**
## test code locally
* pull dagster142 branch, see that it can run
  * dagster dev from pycharm
  * dagster_localrun.sh
* create a compose for the eco override file for production.
* delete present dev_eco branch.
* create dev_eco branch from dagster_142 branch
   * commit, this should trigger the github action to build the containers, now a dagster-gleanio, and dagster-gleanerio-PROJECTS

## configure portainer and redeploy
ssh to server

* in UI are configs for gleaner, and nabu correct
   * if not, can we create a new one, and put into the production.env
* add workflow config
* create a production.env file... so we can paste to portainer (use dev_eco tag)
* stop old stack
* create new stack from github repo
  * add additional file 
  * add env variables
* start stack
* see if it starts.

## test on server
* go to [sched](https://sched.geocodes-aws-dev.earthcube.org/)
*  run geocodes_demo_datasets
* test to see if changes to code containers do not effect runs
  * start a longer running process
  * restart the dagster- code container
  * see if run keeps on running after code container restart


At some point, create a production_eco branch to stabilize the server container generation.

