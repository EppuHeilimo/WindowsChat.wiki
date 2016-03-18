**Team:** Eppu Heilimo

**The purpose of the application:**   
The application is a client - server chat which allows users to chat with each other with a user interface. The data is sent from client to server which will send it to the corresponding client. All users are capable of creating their server by default. The connection is done by knowing the IP address of the server. 

**Use case - interaction from user / admin perspective** 
![](http://student.labranet.jamk.fi/~H8566/usecasechat.png)

**initial technologies**
These technologies are planned to be used, they might change as the project advances.   
* C#     
* UDP or TCP sockets (most likely TCP as UDP is unreliable for text-chatting)
* WPF  

**Data**
Initially, no databases will be used since the idea is that a normal user can create a server as easy as possible.
SQL database could be used if the user wants to create a bigger server. For now, the chat will be designed for small groups. Chat logs server sided text files. 

**Mockup**
![](http://student.labranet.jamk.fi/~H8566/mychat.png)

**Anything else**
The application will need port forwarding on the server side, but the connection from the client to server should be safe. Application will be using more than one thread.

**How the project will progress**
* Create simple UI
* Create basic client-server connection
* Update the UI
* Create functionality to the client side
* Create functionality to the server side

