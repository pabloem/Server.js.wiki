The `LiveHdtDatasource` is one of the datasources included with the Linked Data Fragments server. It is able to provide live updates for its underlying HDT file. It does this by periodically downloading changesets from the DBPedia live updates provides in http://live.dbpedia.org/changesets/. These updates are then added to temporary stores, and every few periods, the updates are then consolidated into a new HDT file - the old HDT files are erased.

Live updates to data are no simple thing, and the LiveHdtDatasource is a fairly complex piece of software. Here we present a detailed description of its parts, and its working.

* [Classes](https://github.com/pabloem/Server.js/wiki/LiveHdtDatasource#classes)

### Classes
The **`LiveHdtDatasource`** relies on several classes to work. These classes are:
* **`LiveHdtDatasource`**/ file: `lib/datasources/LiveHdtDatasource.js` - This class is in charge of the tasks of answering queries, applying updates, and managing parallel instances of itself.
* **`OffsetCache`**/ file: `lib/datasources/live/OffsetCache.js` - This class helps the `LiveHdtDatasource` class serve queries. The offset cache keeps a cache of real offsets over the HDT file, and virtual offsets over the 'virtual' dataset that includes added and removed triples.
* **`ChangesetManager`**/ file: `lib/datasources/live/ChangesetManager.js` - This class, along with its helper classes, is in charge of downloading, decompressing, and preparing updates to be applied and used by the `LiveHdtDatasource`.
* **`ChangesetCounter`**/ file: `lib/datasources/live/ChangesetCounter.js` - This class helps the `ChangesetManager` class keep track of which changesets have been downloaded. It also helps generate URLs of changeset lists to download (e.g. 'http://live.dbpedia.org/changesets/2014/01/01/00/').
* **`ChangesetDownloader`**/ file: `lib/datasources/live/ChangesetDownloader.js` - This is a small class that downlaods and unzips the changeset files. It's used by `ChangesetManager`.
* **`OperationList`** / file: `lib/datasources/live/OperationList.js` - This class takes a long list of changesets and generates lists of triples to remove and triples to add. It looks at the list of changesets as a state machine. More on this later.
* **`PollingAgent`** / file: `lib/datasources/live/PollingAgent.js` - This class is in charge of periodically triggering the `ChangesetManager` class to download new changesets, and the `LiveHdtDatasource` class to generate a new HDT file that contains the updates that have been added so far.
