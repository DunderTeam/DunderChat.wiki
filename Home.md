# controller.networking:
This package contains client/server structure to support messages sent and received
## controller.networking.client:
Contains code handling client actions
### controller.networking.client public class Connection
Data structure to store information about a connection
* String ip {getIp, setIp}
* int port {getPort, setPort}
* String nick {getNick, setNick} // Nickname for connection, like a username
### controller.networking.client public class ConnectionManager
Manages connections and provides an interface for sending messages to connections.
#### public void addConnection(Connection)
Adds connection to list
