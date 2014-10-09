WebSockets can not be passed over IPC (at least not the WebSocket objects created by [ws](https://www.npmjs.org/package/ws)). Furthermore a more complete JSON-like structure, that supports dates and regexes would be a nice to have.

Consider opening a standard nodejs tcp-server with a simple wire protocol.

Research wire protocols that supports binary data as well as date types:
* JSON (no support for binary data and dates)
* BSON
* MessagePack, Procol Buffers, etc..

Research daemonizing server:
* [Advanced Programming in the UNIX environment](http://www.apuebook.com/) (ch. 13 Daemon Processes)