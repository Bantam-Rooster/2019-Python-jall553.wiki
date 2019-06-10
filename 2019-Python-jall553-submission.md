* Authenticates against Login Server
* Can view who is currently online
* Public/Private KeyPair is generated
* User can report connection info
* User can send and receive broadcast to/from login server and other clients
* User can send and receive ping checks to/from other users
* Supports Emojis
* Uses sqlite3 databases to store and update information
* Defends against sql injection

# **Index**
In this day and age we put a lot of trust into certain parties to manage our data online, e.g. Social networks like Facebook, Twitter have central servers that are responsible for keeping our information secure. If these central servers were compromised and the wrong people had access to all the information stored within them, the consequences could be disastrous. Our objective is to design a peer to peer social network that circumvents this potential disaster of storing all our information in one place and having a rogue hacker gain access to it. We allow the client to chose precisely who he shares his data with and the added bonus of being able to sensor any content he does not want to see.
# **System features**
The developed system fits customer requirements in a multitude of ways. Firstly, the login server ensures that people can only access accounts if they have that particular account's credentials. Also the peer to peer communication without the necessity of a login server means that private information send across the platform is much more secure. I am using sqlite3 databases to store all necessary information and structuring it in a way so that sql injection is avoided. 
# **System implementation and architecture**
The system requires the user to enter a username and password to have access to the client web page.
# **Protocol discussion**

# **Security of the network discussion**
# **General discussion**
