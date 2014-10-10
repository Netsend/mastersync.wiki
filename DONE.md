## Research IPC and privilege separation
Find out how to build a network bound privilege separated IPC workflow that can be optimized for local host traffic.

### Result
[[Mastersync privilege separation]]

### Sources
IPC:
* [Advanced Programming in the UNIX environment](http://www.apuebook.com/) (ch. 15, 16 and 17 on IPC and Unix domain sockets)
* [Interprocess Communication in the Ninth Edition Unix System](http://cm.bell-labs.com/cm/cs/who/dmr/spe.pdf)
* https://nikhilm.github.io/uvbook/processes.html#pipes

Privilege separation:
* [Preventing Privilege Escalation](http://www.citi.umich.edu/u/provos/papers/privsep.pdf)
* [Automating Isolation and Least Privilege in Web Services](https://www.princeton.edu/~ablankst/stuff/passe-sp14-final.pdf)
* [Privman: A Library for Partitioning Applications](https://privman.googlecode.com/files/Privman-20030408.pdf)

And checkout the imsg messaging framework:
* ftp://ftp.irisa.fr/pub/OpenBSD/src/lib/libutil/imsg.h
* ftp://ftp.irisa.fr/pub/OpenBSD/src/lib/libutil/imsg.c

Maybe use websockets:
* https://www.npmjs.org/package/ws
* https://www.npmjs.org/package/faye-websocket

Check gryphon and other auth methods (preferably pubkey):
* http://seanmonstar.com/post/87709828215/firefox-accounts-oauth-explorations
* https://github.com/seanmonstar/gryphon
* http://passportjs.org/

Plan
* let a privileged process read the oplog and spawn Versioned Collection processes with only read access on the oplog to their own collection and write access to their own DAG, all based on MongoDB database auth.