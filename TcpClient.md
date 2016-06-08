The TcpClient is a specialization of [[Connection|API-1.1-Connection]]. It is used establish a connection and communicate with a tcp server. The `TcpClient` is not confined to talking to [[API-1.1-TcpServer|TcpServer]]

The Connection is not meant to be instanced manually but is base class to TcpClient and is contained in the TcpServer's Connections enumeration.