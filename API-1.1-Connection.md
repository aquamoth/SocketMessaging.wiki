The `Connection` wraps a `Socket`. It is responsible for maintaining the connection and handle the polling logic for the receive buffer. Especially important is to trigger events as messages are received or the connection is closed.

The `Connection` is not meant to be instanced manually but is base class to [[TcpClient|API-1.1-TcpClient]] and is contained in the [[TcpServer|Api-1.1-TcpServer]]'s `Connections` enumeration. 

### Public Events

* ReceivedRaw
* ReceivedMessage
* Disconnected

### Public Properties

* Delimiter [readonly]
* Escapecode [readonly]
* Id [readonly]
* IsConnected [readonly]
* MaxMessageSize [read/write]
* MessageEncoding [read/write]
* Mode [readonly]
* Socket [readonly]

### Public Methods

* Close()
* SetDelimiter(byte)
* SetDelimiter(byte[])
* SetDelimiter(char)
* SetDelimiter(string)
* SetEscapecode(byte)
* SetMode(MessageMode)
* Send(byte[])
* Send(string)
* Receive(int, SocketFlags)
* ReceiveMessage()
* ReceiveMessageString()

### Protected Methods

* OnDisconnected(EventArgs)
* OnReceivedMessage(EventArgs)
* OnReceivedRaw(EventArgs)

## Remarks

While it contains the polling logic in its protected `Poll()` method `Connection` is not driving the polling with its own thread. That functionality is delegated to the classes that uses it.
