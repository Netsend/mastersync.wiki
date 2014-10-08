**A network bound privilege separated IPC workflow that can be optimized for local host traffic.**

Split privileges between reading the oplog and writing to a local database DAG and collection. This way the privileged process can read the oplog and create readable streams per database. Another unprivileged process can write to the local database and DAG only. This prevents escalation of the unprivileged process reading or writing to databases that it has no valid credentials for.

Furthermore run pre-auth websockets unprivileged and chrooted and do auth via a simple IPC scheme.

### privileged
* access to full oplog (all write operations on all databases)
* create ns bound oplog reader / readable stream (if successfully authenticated for requested database) and pass messages over ipc to Versioned Collection children

### unprivileged
* access to one database only, get's oplog via ipc and incoming remote pull requests via incoming connections. furthermore it opens pull requests to other remotes by itself.

![flow chart](https://www.netsend.nl/mastersync_flow_chart.svg)