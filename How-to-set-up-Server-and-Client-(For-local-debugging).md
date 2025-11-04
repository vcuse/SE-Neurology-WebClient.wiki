This guide will show you how to set up the server and client, starting with the client.

**NOTE: Try and debug the client in Chrome/edge/Chromium always!!**

The branch we use for this tutorial is beta-authentication for the server: 
<img width="538" height="35" alt="image" src="https://github.com/user-attachments/assets/4a3e7eac-8f72-48c1-99a6-4596ab3805fa" />

The branch we use for the web-client (website) is Room-Creation-+-Leaving:
<img width="498" height="35" alt="image" src="https://github.com/user-attachments/assets/483771ba-8ed5-4286-9fff-3019e88c790a" />


# Step 1 Start server

1. Clone the server repository from the beta-authentication branch

2. In the terminal, type these commands:

   > `npm run build && npm start `

3. Complete! You should see this:

<img width="648" height="244" alt="image" src="https://github.com/user-attachments/assets/43d4e114-178a-401e-8ad6-082814b341ba" />

# Step 2 Start WebClient

1. Clone the web client repository and go to the Room-Creation-+-Leaving branch

2. In a new terminal window (do not close the original), type these commands: 

    > `npm run build && npm start` 

3. The server will launch and run, however we are not done! If you try and login now, you will get an error

# Step 3 

1. Click the link given to you in the terminal and it will take you to the login page

2. Attempt 1 login to get an error message (this step is required). You will get an error message.
<img width="453" height="475" alt="image" src="https://github.com/user-attachments/assets/f9bde90e-4c9a-4789-8b34-e664949ea3c8" />


3. Open the console by right clicking -> inspect 

<img width="455" height="478" alt="image" src="https://github.com/user-attachments/assets/eb37441e-76e8-47d4-846a-4c5263df7dc4" />



4. Now go to the console on the right of the web page and click the fetch url (to navigate your browser to it)

<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/3bedca71-0730-4077-9edb-8f36a8fad5f3" />

5. You will get to a page saying the connection is not private, click advanced and then click proceed to 127.0.0.1 (unsafe) and should then arrive at a page that says Cannot GET /key=peerjs/post (This is good) 

<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/912ebdc3-a96e-4736-9e25-f22d33b51a4e" />
<img width="512" height="280" alt="image" src="https://github.com/user-attachments/assets/5c2a6ffa-ec08-44cc-809a-43c1f3878897" />

6. Attempt to log in again (this time it will work)
<img width="479" height="481" alt="image" src="https://github.com/user-attachments/assets/51bebef8-ed14-4d0e-b630-406d64adccbe" />
<img width="634" height="355" alt="image" src="https://github.com/user-attachments/assets/a306a4e0-ebd7-49c7-b8a2-fd1117d621c9" />


