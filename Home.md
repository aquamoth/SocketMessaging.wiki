#SocketMessaging wiki

The SocketMessaging package simplifies the usage of `System.Net.Sockets` by solving two problems:

1. It hides the need for polling constantly polling the connection to ensure it is still up and receive data.

2. It optionally sends and receives data as formatted messages, making it much easier to know when you have received a complete message and tell different messages apart.

## Install instructions
The easiest way to install SocketMessaging is by NuGet. 
Run the following command in the Visual Studio Package Manager Console:

    Install-Package SocketMessaging

## Where to go next
* Please read the [README file](https://github.com/aquamoth/SocketMessaging/blob/master/README.md).
* See the [API section](https://github.com/aquamoth/SocketMessaging/wiki/API-documentation) for a complete API description.
* Check out the [Usage examples](https://github.com/aquamoth/SocketMessaging/wiki/Usage-Examples) for working code examples of how to use the package.