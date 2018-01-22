This documentent describes the API for version `1.1` where not otherwise stated.

SocketMessaging exposes the two main classes `TcpClient` and `TcpServer`from which all connections are started.
The `TcpServer` opens sockets in listening mode while `TcpClient` connects the tcp servers. Both classes uses `Connection` objects to wrap the Socket that handles the actual connection. The `Connection` objects in turn is responsible for polling the receive buffer and trigger events as messages are received or a connection is closed.

## namespace SocketMessaging

* [[Connection|API-1.1-Connection]]
* ConnectionEventArgs
* MessageMode
* [[TcpClient|API-1.1-TcpClient]]

## namespace SocketMessaging.Server

* TcpListenerEx
* [[TcpServer|API-1.1-TcpServer]]
