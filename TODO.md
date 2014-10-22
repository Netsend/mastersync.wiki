## Research auth schemes
* whether to use symmetric or asymmetric auth:
  * consider classic bcrypt or script
  * http://ed25519.cr.yp.to/
  * check [Gryphon](https://github.com/seanmonstar/gryphon) (which uses [Ed25519](https://security.stackexchange.com/questions/50878/ecdsa-vs-ecdh-vs-ed25519-vs-curve25519)) too much about HTTP
    * about oauth2/firefox accounts and gryphon: http://seanmonstar.com/post/87709828215/firefox-accounts-oauth-explorations
    * about nacl [The security impact
of a new cryptographic library](http://cr.yp.to/highspeed/coolnacl-20120725.pdf)
  * about bcrypt rounds and scrypt in OpenBSD http://marc.info/?l=openbsd-tech&m=129249447809163&w=2

## Research wire protocols
WebSockets can not be passed over IPC (at least not the WebSocket objects created by [ws](https://www.npmjs.org/package/ws)) nor does ws support opening a WebSocket server on a AF_UNIX socket. Consider opening a standard nodejs [TCP-server](http://nodejs.org/api/net.html#net_net_createserver_options_connectionlistener) (that supports AF_UNIX sockets) with a simple wire protocol that supports JSON-like objects but extended with a "date"-type.

Research wire protocols that supports binary data as well as date types:
* JSON (no support for binary data and dates) use for auth only so no extra parsing lib is needed in the unprivileged child
  * use symmetric or asymmetric auth with [Gryphon](https://github.com/seanmonstar/gryphon) (which uses [Ed25519](https://security.stackexchange.com/questions/50878/ecdsa-vs-ecdh-vs-ed25519-vs-curve25519))
* [BSON](http://bsonspec.org/) ([js-bson](https://www.npmjs.org/package/bson), [buffalo](https://www.npmjs.org/package/buffalo), [basalt](https://www.npmjs.org/package/basalt))
  * BSON blog post http://blog.mongodb.org/post/114440717/bson
  * BSON and Data Interchange http://blog.mongodb.org/post/9333386434/bson-and-data-interchange
  * mailing list https://groups.google.com/forum/#!forum/bson
  * usage example: https://github.com/christkv/mongodb-core/blob/master/lib/topologies/server.js#L455
  * wire protocol parsers:
    * https://github.com/christkv/mongodb-core/blob/master/lib/connection/connection.js
    * https://github.com/EaterOfCode/BSONStream/blob/master/index.js
* [Procol Buffers](https://en.wikipedia.org/wiki/Protocol_Buffers), a schema can probably be used to define a Date type
* MessagePack, no [Date type](https://en.wikipedia.org/wiki/MessagePack#Data_types_and_syntax)

Research daemonizing server:
* [Advanced Programming in the UNIX environment](http://www.apuebook.com/) (ch. 13 Daemon Processes)