The `LiveHdtDatasource` is one of the datasources included with the Linked Data Fragments server. It is able to provide live updates for its underlying HDT file. It does this by periodically downloading changesets from the DBPedia live updates provides in http://live.dbpedia.org/changesets/. These updates are then added to temporary stores, and every few periods, the updates are then consolidated into an HDT file

Live updates to data are no simple thing, and the LiveHdtDatasource is a fairly complex piece of software. Here we present a detailed description of its parts, and its working.

### Classes
The `LiveHdtDatasource` relies on several classes to work. These classes are:
* `LiveHdtDatasource`/ file: `lib/datasources/LiveHdtDatasource.js` - This class is in charge of the tasks of answering queries, applying updates, and managing parallel instances of itself.
* `ChangesetManager`/ file: `lib/datasources/live/ChangesetManager.js` - This class, along with its helper classes, is in charge of downloading, decompressing, and preparing updates to be applied and used by the `LiveHdtDatasource`.
* `PollingAgent` / file: `lib/datasources/live/PollingAgent.js` - This class is in charge of periodically triggering the `ChangesetManager` class to download new changesets, and the `LiveHdtDatasource` class to generate a new HDT file that contains the updates that have been added so far.