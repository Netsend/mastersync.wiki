**Network bound privilege separated IPC workflow**

Privileges per process:
* privileged
  * read password database
  * read oplog
* unprivileged
  * handle incoming connections (over TCP of Unix domain socket)
  * parse incoming data as a line-separated JSON stream that should contain exactly one Auth request
* VC privilege (Versioned Collection)
  * write to local database
  * send BSON objects over authenticated incoming connections

The privileged process is started as root, spawns VCs and a connection handler and chroots itself right after that. An IPC channel is keept open during the whole lifetime of the process to each spawned process. Each spawned process chroots and drops privileges right after all needed modules are included.

The privileged process uses it's IPC channel with the unprivileged connection handler to get new auth requests and connections. It uses the IPC channel with each VC privileged process to pass authenticated connections and oplog BSON objects that are for the given VC.

This prevents:
* escalation of the unprivileged process reading or writing to any database
* VC privileged process reading anything from the oplog that is about another database

### privileged
* access to full oplog (all write operations on all databases)
* create ns bound oplog reader / readable stream (if successfully authenticated for requested database) and pass messages over ipc to Versioned Collection children

### unprivileged
* access to one database only, get's oplog via ipc and incoming remote pull requests via incoming connections. furthermore it opens pull requests to other remotes by itself.

![flow chart](https://www.netsend.nl/mastersync_flow_chart.svg)