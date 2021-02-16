Updating OpenGrok from one version to another is usually easy:
  1. extract the distribution archive
  1. deploy the new web application

When updating OpenGrok, it is usually prudent to update Universal ctags as well. That said, it is recommended to update them one at a time to avoid surprises. I.e. update OpenGrok first, wait for couple of reindex period, then update Universal ctags.

In general, the update should happen only if reindex is not in progress.

If you are using the Python tools for managing OpenGrok, this is another thing to update.

Sometimes, there is a case where certain part of configuration changes. Such cases are treated separately and do not usually require reindex from scratch.

# Reindexing from scratch

However, in case the index format changed, it is necessary to reindex from scratch, i.e. delete all files under data root and indexing anew. How do you tell that index format changed ? The release notes will contain such information. Since reindexing from scratch is usually costly procedure (both time and resource wise), for most production deployments it should be done in the background, to a dedicated data root (to avoid overwriting existing data), using a snapshot of the source root (to avoid indexing data in flux). Once it is over, the data root can be switched (e.g. by renaming the directories) and the new web application deployed. Since the web application has a dependency on concrete format of the index, it is necessary to switch it only in the last step.

There is a way how to make this step easier, if you are using a file system that supports snapshots and data sets, such as ZFS.

## Example

Here is a basic outline of steps to perform reindex from scratch:

1. make the latest configuration persistent (using the `opengrok-projadm` Python tool or getting it via the RESTful API)
1. create temporary data root
1. create Java logging configuration file that logs everything to a distinct file
1. extract the distribution from the tar ball into temporary location
1. if using the Python tools, update them in the temporary location
1. create stable image of source code
1. if using read-only configuration, change it to reflect any OpenGrok configuration changes between currently running OpenGrok version and the version we are upgrading to (e.g. new/changed configuration options)
1. reindex. make sure that:
   - the configuration is not sent to the web application (do not use the -U option)
   - Java has bigger heap (`-Xmx`)
   - specific logging configuration is used (the one created above)
   - configuration file is written (-W)
   - less worker threads (-T) to impose less load on the system (half the CPUs in the system)
   - set source root to the temporary/stable location of the input data (-s)
   - set the data root to the new location of the data root (-d)
1. check indexer logs
1. rewire the source and data root directories
1. change the values of `sourceRoot` and `dataRoot` properties in the configuration written by the indexer
1. extract the distribution to the original location
1. upgrade the Python tools in the original location
1. deploy the new web app

It might be good idea to stop Tomcat for the last couple of steps, starting where the source/data directories are changed.