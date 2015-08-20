The `LiveHdtDatasource` is one of the datasources included with the Linked Data Fragments server. It is able to provide live updates for its underlying HDT file. It does this by periodically downloading changesets from the DBPedia live updates provides in http://live.dbpedia.org/changesets/. These updates are then added to temporary stores, and every few periods, the updates are then consolidated into a new HDT file - the old HDT files are erased.

Live updates to data are no simple thing, and the LiveHdtDatasource is a fairly complex piece of software. Here we present a detailed description of its parts, and its working.

* [Classes](https://github.com/pabloem/Server.js/wiki/LiveHdtDatasource#classes)
* [Message passing between `cluster` processes](https://github.com/pabloem/Server.js/wiki/LiveHdtDatasource#message-passing-between-cluster-processes)
    * [The `'auxiliaries-updated'` message](https://github.com/pabloem/Server.js/wiki/LiveHdtDatasource#the-auxiliaries-updated-message)
    * [The `'hdt-rebuilt'` message](https://github.com/pabloem/Server.js/wiki/LiveHdtDatasource#the-hdt-rebuilt-message)
    * [The `'startPolling'` message](https://github.com/pabloem/Server.js/wiki/LiveHdtDatasource#the-startpolling-message)
* [Contents of the workspace directory](https://github.com/pabloem/Server.js/wiki/LiveHdtDatasource#contents-of-the-workspace-directory)
* [How the `LiveHdtDatasource` stores added and removed triples](https://github.com/pabloem/Server.js/wiki/LiveHdtDatasource#how-the-livehdtdatasource-stores-addedremoved-triples)
* [The `LiveHdtDatasource` class and serving queries](https://github.com/pabloem/Server.js/wiki/LiveHdtDatasource#the-livehdtdatasource-class-and-serving-queries)
* [The `ChangesetManager` class and downloading updates](https://github.com/pabloem/Server.js/wiki/LiveHdtDatasource#the-changesetmanager-class-and-downloading-updates)
* [How the `OperationList` class calculates the list of added/removed triples](https://github.com/pabloem/Server.js/wiki/LiveHdtDatasource#how-the-operationlist-class-calculates-the-list-of-addedremoved-triples)
* [Weak points, and diagnosing](https://github.com/pabloem/Server.js/wiki/LiveHdtDatasource#weak-points-and-diagnosing)
    * [Worker dies while applying changes]()
    * [Slowness](https://github.com/pabloem/Server.js/wiki/LiveHdtDatasource#slowness)
    * [Timezone issues when downloading changesets] (https://github.com/pabloem/Server.js/wiki/LiveHdtDatasource#timezone-issues-when-downloading-changesets)
    * [Inconsistencies during querying](https://github.com/pabloem/Server.js/wiki/LiveHdtDatasource#inconsistencies-during-querying)

***

### Classes
The **`LiveHdtDatasource`** relies on several classes to work. These classes are:
* **`LiveHdtDatasource`**/ file: `lib/datasources/LiveHdtDatasource.js` - This class is in charge of the tasks of answering queries, applying updates, and managing parallel instances of itself.
* **`OffsetCache`**/ file: `lib/datasources/live/OffsetCache.js` - This class helps the `LiveHdtDatasource` class serve queries. The offset cache keeps a cache of real offsets over the HDT file, and virtual offsets over the 'virtual' dataset that includes added and removed triples.
* **`ChangesetManager`**/ file: `lib/datasources/live/ChangesetManager.js` - This class, along with its helper classes, is in charge of downloading, decompressing, and preparing updates to be applied and used by the `LiveHdtDatasource`.
* **`ChangesetCounter`**/ file: `lib/datasources/live/ChangesetCounter.js` - This class helps the `ChangesetManager` class keep track of which changesets have been downloaded. It also helps generate URLs of changeset lists to download (e.g. 'http://live.dbpedia.org/changesets/2014/01/01/00/').
* **`ChangesetDownloader`**/ file: `lib/datasources/live/ChangesetDownloader.js` - This is a small class that downlaods and unzips the changeset files. It's used by `ChangesetManager`.
* **`OperationList`** / file: `lib/datasources/live/OperationList.js` - This class takes a long list of changesets and generates lists of triples to remove and triples to add. It looks at the list of changesets as a state machine. More on this later.
* **`PollingAgent`** / file: `lib/datasources/live/PollingAgent.js` - This class is in charge of periodically triggering the `ChangesetManager` class to download new changesets, and the `LiveHdtDatasource` class to generate a new HDT file that contains the updates that have been added so far.

### Message passing between cluster processes
> Note: We assume knowledge of cluster, and the `ldf-server` script in writing this section.

The `LiveHdtDatasource` utilizes some message passing to manage the concurrent access of the databases by several processes. The `LiveHdtDatasource` works by having _one worker process_ in charge of downloading, applying changes to the database and informing other processes; while the other worker processes only attend for messages from the main worker process.

The messages that are exchanged between processes are in the form of dictionaries. Each message has a `type` property, which define what kind of message is being passed. The kind of messages that can be passed, along with the actions that the processes take upon receiving them are the following:

* Auxiliares updated message (`type = 'auxiliaries-updated'`) - This message is sent by a process to indicate that the auxiliary databases have been updated.
* HDT Rebuilt message (`type = 'hdt-rebuilt'`) - This message is sent by a process to indicate that the HDT file has been regenerated.
* Done message (`type = 'done'`) - This message is sent by a process to indicate that it's done with a certain task (swapping from the old HDT file to the new one).
* Start polling message (`type = 'startPolling'`) - This message is sent by the master process to a worker process to indicate it that it should become the polling worker.

#### The `'auxiliaries-updated'` message
Once the polling process has finished updating its auxiliary datasources, it must notify the other worker process. It does this as follows:
* Polling worker finishes updating auxiliary data sources.
* Polling worker sends the following message to master process: 

`{type:'auxiliaries-updated', added: '/path/to/new/added/datastore', removed: 'path/to/new/removed/datastore'}`
* The master process notifies every worker process
* When a worker process receives a message of type `'auxiliaries-updated'`, it copies the polling workers' databases into its own, and deletes its previous datasource.
* No more messages are passed.

#### The `'hdt-rebuilt'` message
Once the polling process has regenerated the main HDT datasource, it notifies the other worker processes as follows:
* Polling worker finishes regenerating main HDT datasource.
* Polling worker sends the following message to master process:

`{type:'hdt-rebuilt', hdt: '/path/to/new/hdt/datastore', removed: 'path/to/new/removed/datastore', added:...}`
* The master process notifies every worker process
* When a worker process receives a message of type `'hdt-rebuilt'`, it generates new empty auxiliary databases, deletes its previous databases, and opens the new HDT file
* Then, each worker notifies the master that it's done transitioning to the new HDT file, by sending it a `'done'` message.
* When all workers have notified the master process that they have transitioned, the master sends a single `'done'` message to the polling worker
* The polling worker deletes the old HDT file.
* No more messages are passed.

#### The `'startPolling'` message
* When a worker dies, the master process checks if it's the polling worker.
* If it is the polling worker, it sends the following message to it:

`{type:'startPolling'}`
* A worker process that receives this message creates a `PollingAgent`, which creates a `ChangesetManager`. They obtain status information from file `latestChangeset.txt` (see issue #18), and starts counting a new cycle to download updates.
* No more messages are passed. 


### Contents of the Workspace directory
As part of its configuration, a `LiveHdtDatasource` requires a `workspace`, which is a directory that the datasource uses to store several files:
* **File: `latestChangeset.txt`** - This file stores the date and number of the latest changeset that has been downloaded - When a server is started, the `ChangesetManager` uses this file to know from what point it should start downloading new changesets.
* **File: `addedDbLocation.txt`/`removedDbLocation.txt`** - These files contain the location of the current main auxiliary databases with added and removed triples.
* **Directories: `added*` / `removed*`** - The added and removed triples datastores are directories within workspace. After 'added' or 'removed' is an unformatted timestamp of when they were last generated. When we have several workers, each worker has its own copy of removed/added triples, and these copies are marked with '_id' at the end of the filename - where 'id' is the worker id of the process.
* **File: `hdtbuild*`** - These files are the regenerations of HDT files. They also contain a timestamp. When we have many worker processes, they all share the same HDT file, unlike the auxiliary databases.

### How the `LiveHdtDatasource` stores added/removed triples
The `LiveHdtDatasource` class uses Matteo Collina's [Levelgraph](https://github.com/mcollina/levelgraph) database to store both added and removed triples. It keeps two levelgraph databases - one for added and one for removed triples. These databases are contained in the `LiveHdtDatasource._auxiliary` dictionary. We keep their filenames in the `LiveHdtDatasource._auxiliaryPaths` dictionary.

Also, since at query time we do repeated lookup of individual triples in the set of removed triples, we use an in-memory [Bloom Filter](https://en.wikipedia.org/wiki/Bloom_filter), which helps us speed up these lookups. The size of the Bloom filter and the number of hash functions it applies is hardcoded; but these might be adjusted later on, to improve performance. The bloom filter implementation is the [Bloem](https://github.com/wiedi/node-bloem) node package.

The location of these auxiliary stores is kept updated in two files in the workspace directory: `addedDbLocation.txt`, and `removedDbLocation.txt`. When the `LiveHdtDatasource` is created, the content of these files is used as the location for the auxiliary databases.

These auxiliary datastores are initialized by the `LiveHdtDatasource.prototype._initializeAuxiliaryStores` function. This is a good function to start with, if there are any issues regarding these data stores, or the bloom filter.

### The `LiveHdtDatasource` class and serving queries
The `LiveHdtDatasource` class contains the logic to process and serve a query. In our design, triples from the HDT file that have not been removed are served first, and then triples in the auxiliary data store that contains newly added triples.

When talking about serving queries, we need to define the concepts of **virtual offset** and **real offset**. A real offset is a normal offset over the base HDT file; while a virtual offset is an offset over the virtual dataset formed by the base HDT file _minus_ the triples that have been removed. The offset requested by a query is always a virtual offset - the `OffsetCache` class provides translations between real and virtual offsets. 

As an example of real to virtual offset translation, if we have an HDT file with 10 triples, and triple number 3 has been removed, then real offset 4 corresponds to triple number 4 in the HDT file; while virtual offset 4 corresponds to triple number 5 in the HDT file (because the first 4 triples that _have not been removed_ are triple 1,2,3, and 5).

The process of executing a query starts in `LiveHdtDatasource.prototype._executeQuery`, which calls `_getHdtTriples`. This function runs the logic of serving triples in the HDT file that have not been removed. The function `_getHdtTriples` works as follows:

* statusDic contains information of the status of the query - particularly, the number of served triples.
* Get the cached virtual-real offset translation that is closest to the query offset (`offDic = this._offsetCache.getClosestLowerOffset(query,pendingOffset)`)
* Calculate a limit that hast at least 99.9% probability of containing all the necessary triples (`limit = this._probabilisticGetLimit(query.limit,query.offset - offDic.virtual)`).
* Query the HDT file with offset and limit `offDic.real` and `limit`
* Compute which triples have been removed from the results (`_this._computeHdtRemoved(countDic,triples,remStore...`).
* For each triple, if it hasn't been removed, it has not been served, it's between virtualOffset, and virtualOffset+virtualLimit, then serve it. (This is better documented in the code of function `_getHdtTriples` in `LiveHdtDatasource.js`.
* Once we check each triple, we call `LiveHdtDatasource.prototype._afterHdtTriples`.

The `LiveHdtDatasource.prototype._afterHdtTriples` function is also well documented in the code. It evaluates 4 possible states in which a query can be:
* Case 1. No triples have been served, and we reached the end of the HDT file - This means we must serve the query only with added triples, and the offset into the added datastore might not be zero.
* Case 2. Some triples have been served, and we reached the end of the HDT file - This means that we must serve the rest of the query with the added triples. The offset into the added datastore _will_ be zero.
* Case 3. We have served all triples - In this case, we should just finish the query, and return estimated count.
* And Special case 0. We have not served all triples, and have not reached the end of the HDT file. This happens because the limit calculated in `offsetCache.getClosestLowerOffset` was not enough, and therefore we should query the HDT file again.

For cases 1,2, and 3, we safely go and run the `LiveHdtDatasource.prototype._getAddedTriples` function, which serves added triples - if necessary; and then finalizes serving the query.

### The `ChangesetManager` class, and downloading updates
The `ChangesetManager` class downloads updates periodically. The download of changesets requires a series of asynchronous operations. The order in which functions are executed is the following:
* `ChangesetManager.prototype.checkForChangesets` - This function is called by `PollingAgent` when it's time to run.
* `ChangesetManager.prototype.retrieveChangesetList` - This function prepares the downloads of lists of changesets from the live dbpedia. It looks at hourly pages (e.g. 'http://live.dbpedia.org/changesets/2014/01/01/00/'). For each hour page, it adds one dictionary to the `_changesetLists` list.
* `ChangesetManager.prototype._getHourlyChangesets` - This function simply calls `ChangesetManager.prototype._getChangesetListAsync`.
* `ChangesetManager.prototype._getChangesetListAsync` - This function takes the URL of each hourly page, downloads and parses it. Once parsed, we'll have a list of changeset file names, which are then filtered, and added to the list within the dictionary within `_changesetLists`. Once ALL pages have been downloaded, `ChangesetManager.prototype.downloadChangesets` is called.
* `ChangesetManager.prototype.downloadChangesets` - This function takes all the changeset files in the `_changesetLists` structure, and passes them to the `ChangesetDownloader` class for downloading, decompressing, and parsing. Once all changesets are downloaded, `ChangesetManager.prototype.computeOperationList` is called.
* `ChangesetManager.prototype.computeOperationList` - This function simply lets [`OperationList` class calculate the list of added/removed triples](https://github.com/pabloem/Server.js/wiki/LiveHdtDatasource#how-the-operationlist-class-calculates-the-list-of-addedremoved-triples). After the operations are calculated, they are applied by `ChangesetManager.prototype.applyChangesets`.
* `ChangesetManager.prototype.applyChangesets` - This function passes the operations to `LiveHdtDatasource` to apply on its own. After applying changesets, `ChangesetManager.prototype.postApplyCleanup` is called.
* `ChangesetManager.prototype.postApplyCleanup` - This function is critical for continuing to apply changesets appropriately. It removes all changesets that have been applied from the `_changesetLists` data structure - and if all have been applied, then it removes the whole structure. At the end it calls `ChangesetManager.prototype.finalizeOrStart`.
* `ChangesetManager.prototype.finalizeOrStart` - This function does one of two things: If the `_changesetLists` structure is empty, it finishes. Otherwise, it goes back and downloads remaining changesets by calling `ChangesetManager.prototype.downloadChangesets`.

### How the `OperationList` class calculates the list of added/removed triples
The `OperationList` class contains logic to calculate the list of operations using the `cList` argument. This `cList` is the `_changesetLists` attribute of the `ChangesetManager`. This attribute is a list of dictionaries; where each dictionary corresponds to one hour in the DBPedia live updates server (e.g. 'http://live.dbpedia.org/changesets/2014/01/01/00/'). Each one of these dictionaries contains a list of dictionaries that represent the changesets that were uploaded in that hour (e.g. 'http://live.dbpedia.org/changesets/2014/01/01/00/000000.added.nt.gz'). Finally, each one of these changeset dictionaries contains a list of triples that were added or removed by it.

The data structure is quite complex - this is why parsing it requires also a class of its own: `OperationList`. The parsing of the data structure is well described in the comments of `lib/datasources/live/OperationList.js`. Its functioning is like a state machine. It is rather costly, so we separate it in several subroutines using `setImmediate`.

The following is a sketch of what a cList argument normally looks like.

    cList = 
    [{ url:'http://live.dbpedia.org/changesets/2014/01/01/00/',
       csets: [ { url: 'http://live.dbpedia.org/changesets/2014/01/01/00/000000.added.nt.gz',
                  operation: 'removed',
                  triples: [{subject:'Pablo',predicate:'writes',object:'Documentation'},
                            {subject:'Ruben',predicate:'approves',object:'Changes'},...] 
                 }, 
                 ....
              ] },
    { url:'http://live.dbpedia.org/changesets/2014/01/01/01/', 
      csets: [...] },
    { url: '...',
      csets: [...]
    }]

### Weak points and diagnosing
There are some points in the code of the system of the Live HDT datasource that could, at some point, be more problematic than others. Here we mention a couple:

#### Worker dies while applying changes
This is a problem that could lead to inconsistencies in the database. When we download and apply updates, we store the latest _downloaded_ changeset in file `latestChangeset.txt` in the workspace directory. Since the changeset in the file is the last that has been **downloaded**, if the polling worker dies while it's applying changesets, the database may remain inconsistent. This is a potential problem - and one that could be fixed by writing the latest **applied** changeset in the file, rather than the latest downloaded file. (See Issue #17).

#### Slowness
There can be many causes of slowness in the server. 
* Insufficient Caching - The `OffsetCache` class has default cache sizes of 150 queries, and 500 offset translations per query. If our queries are being answered slowly, it might be because our caching is not enough.
* Changes are done too often - Whenever we apply new changes, or regenerate the HDT file, the `OffsetCache` is flushed empty. If updates are done too often, the speed gains provided by the `OffsetCache` might suffer.
* Updates consume too much processing power - Applying updates, and rebuilding the HDT file requires a lot of processing power, and uses a lot IO too. Particularly, when applying updates, we copy the databases several times, thus flooding the IO of the server . If this is a problem, optimizing the amount of IO and processing required by the updates could help. (See issue #12).
* Updates applied while datasource is being queried - If an update is applied while a client is 'scanning' the datasource, the `OffsetCache` will be flushed, and queries with high offsets will become slow - and potentially unresponsive - for a few moments.

#### Timezone issues when downloading changesets
The `ChangesetCounter` class uses UTC times to generate URLs to download changes from http://live.dbpedia.org/changesets/. If the changesets in http://live.dbpedia.org/changesets/ have timestamps that are after UTC (GMT+1,+2,...), inconsistencies may arise in the database.

#### Inconsistencies during querying
If an update is applied while a client is 'scanning' the datasource, the datasource will change, and inconsistencies might show. Some of the pitfalls of this issue were coincidentally addressed by commit 296abb95, but the issue remains feasible. Particularly, triples that change are removed from the beginning of the virtual dataset (the HDT file), and added at the end of it - making it possible to see a triple, and its resulting change on a single scan of a query.