The `TcpServer` is used to create a `TcpListener`, establish connections with new clients and maintain all connections by driving all [[Connection|API-1.1-Connection]]'s `Poll()` methods that receives messages and identifies closed connections.

### Public Events

* Connected

### Public Properties

* IsStarted [readonly]
* LocalEndpoint [readonly]
* Connections [readonly]

### Public Methods

* Start(int)
* Stop()

## Usage

See [[usage examples|Usage-Examples]].