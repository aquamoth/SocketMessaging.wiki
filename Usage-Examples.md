# A simple echo server

An echo server accepts connections from any client and echos back whatever it receives from them.

    class Program
    {
        static void Main(string[] args)
        {

            //Create a new TcpServer instance
            var tcpServer = new SocketMessaging.Server.TcpServer();

            //When new clients connect we register a listener for new *raw* messages
            tcpServer.Connected += (s, e) => e.Connection.ReceivedRaw += Connection_ReceivedRaw;

            //Start the actual tcp server on a specific port
            tcpServer.Start(8778);

            //Just stall the main thread until the user quits by pressing ENTER on the keyboard
            Console.WriteLine($"Tcp server started on port {tcpServer.LocalEndpoint.Port}.");
            Console.WriteLine("Press Enter to stop server.");
            Console.ReadLine();
        }

        private static void Connection_ReceivedRaw(object sender, EventArgs e)
        {
            //The sender is the Connection that tracks the specific client
            var connection = sender as SocketMessaging.Connection;

            //Receive whatever data is in the receive buffer. 
            //Since we just got a receive event there will always be something
            var rawData = connection.Receive();

            //Just echo the received data back to the same client
            connection.Send(rawData);
        }
    }

# The worlds smallest web server

Just to show the diversity of the TcpServer, here is a miniscule implementation of a web server.

    class Program
    {
        static void Main(string[] args)
        {
            var tcpServer = new SocketMessaging.Server.TcpServer();
            tcpServer.Connected += (s,e)=> 
                e.Connection.ReceivedRaw += (s2,e2) =>             
                    (s2 as Connection).Send("HTTP/1.1 302 Found\nContent-Type: text/plain; charset=UTF-8\nContent-length:27\n\nThis is a micro web server.");
            tcpServer.Start(80);

            Console.WriteLine($"Web server started on port {tcpServer.LocalEndpoint.Port}.");
            Console.WriteLine("Press Enter to stop server.");
            Console.ReadLine();
        }
    }

# A broadcasting messaging-server

To make it a little more interesting, lets write a complete messaging server that:
1) Welcomes new clients with who are already connected.
2) Tells existing users when clients joins or leaves
3) Echos messages from one client to all others

    class Program
    {
        static void Main(string[] args)
        {
            //Start the tcp server and listen for new clients
            _tcpServer = new SocketMessaging.Server.TcpServer();
            _tcpServer.Connected += TcpServer_Connected;
            _tcpServer.Start(8778);

            //Just stall the main thread until the user quits by pressing ENTER on the keyboard
            Console.WriteLine($"Tcp server started on port {_tcpServer.LocalEndpoint.Port}.");
            Console.WriteLine("Press Enter to stop server.");
            Console.ReadLine();
        }

        private static void TcpServer_Connected(object sender, ConnectionEventArgs e)
        {
            //A new client has connected.
            //Put the connection in messaging mode and expect each message to end with an <ENTER> (default delimiter).
            e.Connection.SetMode(MessageMode.DelimiterBound);

            //Listen for client messages and disconnection
            e.Connection.ReceivedMessage += Connection_ReceivedMessage;
            e.Connection.Disconnected += Connection_Disconnected;

            //Tell the new clients who are online and existing clients who just joined.
            var tcpServer = sender as SocketMessaging.Server.TcpServer;
            var otherClients = tcpServer.Connections.Except(new[] { e.Connection });
            foreach (var client in otherClients)
            {
                e.Connection.Send($"#{client.Id} is online.");
                client.Send($"#{e.Connection.Id} has joined.");
            }
        }

        private static void Connection_Disconnected(object sender, EventArgs e)
        {
            //A client just disconnected.
            //Tell all others who has just left.
            var disconnectedClient = sender as Connection;
            var otherClients = _tcpServer.Connections.Except(new[] { disconnectedClient });
            foreach (var client in otherClients)
            {
                client.Send($"#{disconnectedClient.Id} has left.");
            }
        }

        private static void Connection_ReceivedMessage(object sender, EventArgs e)
        {
            //A client has sent a line and pressed <ENTER>.
            var connection = sender as Connection;

            //Read the message as a string.
            var message = connection.ReceiveMessageString();

            //Send the message to all other clients.
            var otherClients = _tcpServer.Connections.Except(new[] { connection });
            foreach (var client in otherClients)
            {
                client.Send($"#{connection.Id}: {message}");
            }
        }

        static SocketMessaging.Server.TcpServer _tcpServer;
    }
