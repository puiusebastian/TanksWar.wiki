TanksWar is based on three main components:
* MySQL Server
* Web Services Server
* Web Server

The web server creates HTTP requests and sends them to the web services server which will interrogate the MySQL server to insert, change, delete or retrieve data from the database.

Game mechanics are also implemented on the web server. The connection between the server and the players is created using WebSockets, which provide full-duplex communication channels over a single TCP connection. Unlike HTTP, WebSocket is a TCP protocol which enables interaction between a web client and a web server with lower overheads, facilitating real-time data transfer from and to the server. This is made possible by providing a standardized way for the server to send content to the client without being first requested by the client, and allowing messages to be passed back and forth while keeping the connection open. In this way, a two-way ongoing conversation can take place between the client and the server. These features allow the game's refresh rate to be high enough so that it won't be delayed by the data transfer between the server and the client.

## UML diagrams

### Sequence diagrams
![](http://i64.tinypic.com/2ponqc3.png)
![](http://i66.tinypic.com/2qsbi2o.png)
### Activity diagram
![](http://i66.tinypic.com/16m57ig.png)
### State machine diagram
![](http://i65.tinypic.com/8z4k1v.png)
### Information flow diagram
![](http://i65.tinypic.com/6zahaw.jpg)
### Use case diagram
![](http://i68.tinypic.com/2zsqkwh.jpg)
## ER diagram
![](http://i68.tinypic.com/2wrgho6.png)