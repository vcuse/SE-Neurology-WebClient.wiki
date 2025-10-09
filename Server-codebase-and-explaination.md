In this section, we will talk about the server's codebase and try and give a starting point for development!

# Introduction/File Structure

In order to explain how our server works, we will start with the folder structure and index.ts file and instance.ts file

<img width="312" height="430" alt="image" src="https://github.com/user-attachments/assets/6eb2feb3-44e2-4c05-a367-cf33ce2d95aa" />

If we look at this image, all of our code is contained in the src folder. Let's focus on the index.ts file below. 

<img width="312" height="364" alt="image" src="https://github.com/user-attachments/assets/b631e8d9-9e5a-46af-b8bd-8446693e510f" />

When the server is instantiated (when you start it), the function PeerServer is called, which determines what port the server should use, and whether or not it should use https or http. This function then calls function ExpressPeerServer with the prior options mentioned. This function is shown below. Notice at the end the server calls createInstance() with a list of options. The next section will discuss createInstance()

<img width="312" height="294" alt="image" src="https://github.com/user-attachments/assets/d24e75d1-3814-4059-8d4a-1341cdb4a28c" />


# CreateInstance() aka instance.ts

CreateInstance() is located inside of instance.ts, this is where our server is created and starts to listen for client connections. We do this by creating a SocketIOServer. You can think of SocketIOServer as an object that the server uses for listening to, and sending messages to each client. You can see the creation of the SocketIO on line 61. 

<img width="350" height="321" alt="image" src="https://github.com/user-attachments/assets/89b10b75-8e8f-4989-8ce8-a4db1cdb5053" />


