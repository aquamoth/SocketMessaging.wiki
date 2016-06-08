**TcpClient extends [[Connection|API-1.1-Connection]]**

The TcpClient is used establish a connection with a tcp server. It is not confined to talking to [[TcpServer|API-1.1-TcpServer]]'s but can connect and exchange messages with any tcp server.

After the connection is established `TcpClient`'s main responsibility is to driver the `Connection`'s protected `Poll()` method that receives messages and identifies closed connections.

### Static Methods

* [[Connect(IPAddress, int)|API-1.1-TcpClient-Connect()]]

## Usage

    var serverAddress = Server.Net.Dns.GetHostAddresses("chatbot.example.com").First();
    var serverPort = 80;
    var client = TcpClient.Connect(serverAddress, serverPort);
    var data = client.Receive();
    client.Send(data);
    client.Close();

## Remarks
See [[Connection|API-1.1-Connection]] for more information about `TcpClient`.