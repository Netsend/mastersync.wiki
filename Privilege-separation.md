Split privileges between reading the oplog and writing to a local database DAG and collection. This way the privileged process can read the oplog and create readable streams per database. Another unprivileged process can write to the local database and DAG only. This prevents escalation of the unprivileged process reading or writing to databases that it has no valid credentials for.

### privileged
* access to full oplog (all write operations on all databases)
* create ns bound oplog reader / readable stream (if successfully authenticated for requested database)

### unprivileged
* access to one database only
