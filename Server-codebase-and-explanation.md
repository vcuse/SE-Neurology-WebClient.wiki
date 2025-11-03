In this section, we will talk about the server's codebase and try and give a starting point for development!

**Note:** the branch used for the server is 'beta' and the webclient should also be on the 'beta' branch. 

# Introduction/File Structure

In order to explain how our server works, we will start with the folder structure and index.ts file and instance.ts file

<img width="312" height="430" alt="image" src="https://github.com/user-attachments/assets/6eb2feb3-44e2-4c05-a367-cf33ce2d95aa" />

If we look at this image, all of our code is contained in the src folder. Let's focus on the index.ts file below. 

<img width="128" height="126" alt="image" src="https://github.com/user-attachments/assets/52aa8e37-98d2-4997-a05b-fab86d6a1f03" />

When the server is instantiated (when you start it), the function PeerServer is called, which determines what port the server should use, and whether or not it should use https or http. This function then calls function ExpressPeerServer with the prior options mentioned. This function is shown below. Notice at the end the server calls createInstance() with a list of options. The next section will discuss createInstance()

<img width="312" height="364" alt="image" src="https://github.com/user-attachments/assets/b631e8d9-9e5a-46af-b8bd-8446693e510f" />

<img width="312" height="294" alt="image" src="https://github.com/user-attachments/assets/d24e75d1-3814-4059-8d4a-1341cdb4a28c" />


# CreateInstance() aka instance.ts

CreateInstance() is located inside of instance.ts, this is where our server is created and starts to listen for client connections. We do this by creating a SocketIOServer. You can think of SocketIOServer as an object that the server uses for listening to, and sending messages to each client. You can see the creation of the SocketIO on line 61. 

<img width="350" height="321" alt="image" src="https://github.com/user-attachments/assets/89b10b75-8e8f-4989-8ce8-a4db1cdb5053" />

Now, the server needs to set up a few more pieces to enable the clients to videochat. These pieces are:
- workers, roomList, and socketEvents.
- workers: are used to create Routers (think of routers as stoplights, determining which clients can send and receive video and when they can do that)
- roomList: A map <string, Room> holding a list of rooms. Note that the string key is the socket.room_id associated with that room. That is, each room gets a socket that all clients will connect to.
- SocketEvents: These are specific request messages that the server is waiting to receive from each client. For example, in the below screenshot, a client uses the socket.io to send a messsage to the server asking to create a room: 

<img width="816" height="349" alt="image" src="https://github.com/user-attachments/assets/be619611-50e3-4a55-836d-28ccb05fdbe8" />

As you can see, if the server receives this message, it will create a new room and add it to the roomList (to keep track of which rooms are made).
You can see that there is a callback(room_id), this callback means that we send the room_id back to the client when completed.

# Socket Events/messages and Why They Matter
As you can see, there are many socket.on() listeners. Why is this the case you may ask? The reason is because in order for videoChat to be completed, we must structurally complete certain tasks on both client side and server side. 



