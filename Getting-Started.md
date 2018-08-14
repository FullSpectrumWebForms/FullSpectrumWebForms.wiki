To learn how to create a project from scratch, head to this section: [Starting a new project](https://github.com/FullSpectrumWebForms/FullSpectrumWebForms/wiki/Starting-a-new-project)

To learn about the different concepts of FSW, head to the [Basic Concepts](https://github.com/FullSpectrumWebForms/FullSpectrumWebForms/wiki/Basic-Concepts) section of the wiki

***

I know that the following definition is a little "rude", there are a lot of tutorials on the web if you want to know how it really works. I wrote this so you can more easily understand what FSW does and how it differ from a typical web framework or web server.  


As with most web application, there are client code and server code.
What this means is that some of the logic is executed on the client PC in the browser, Chrome by example.
The rest of the logic is executed on the server hosting the web application, often a server somewhere else in the world. 
In general, the client side code handle the UI and some basic logic, like changing the color of a button based on some other inputs.  
The server side code on the other hand, will handle the DB requests, the secure code, transactions, etc.

The client and the server will often exchange data to keep the UI up to date or to inform the server of changes made by the user. By example, if you click on a "Like" button, the client will send a request to the server, informing the server you clicked the button.  
With probably all the web site and web applications you used as of now, the server doesn't store the information of all the pages for all the connected clients. What this means is when the client tell the server you clicked on the "Like" button, the server have no idea what the context is. Did you "liked" a comment ? A page ? A post ? The client will need to send all this information to the server so it can understand what is happening. Web servers works like this because it is a lot less CPU and memory intensive than having to "know everything about everyone connected" all the time. They receive request, answer the request and forget about it.

This can often lead to complicated logic and complex interactions between clients and servers. We often need to double check everything, write code client side to check if the data provided are correct and inform the user if not, and double check them server side to ensure someone isn't trying to "cheat". We often have to receive a lot of datas from the server and write boring code to send that same data to the UI : 
1. Client requests some datas to the server
2. Server get datas X, Y, Z in DB
3. Server send datas X, Y, Z to client
4. Client receive datas X, Y, Z from server. Parse them if needed
5. Client set the datas X, Y, Z on the correct controls in the UI

With FSW, you won't need to care about client side code. We essentially remove the step 4 and 5 of the equation and let FSW handle them. The only client side code being executed are controls, which almost all the time are already included in FSW.  
Note that controls aren't necessarily binded to some UI element, they can be abstract like "Timers". For more informations about how to create your own controls, head [here](https://github.com/FullSpectrumWebForms/FullSpectrumWebForms/wiki/Writing-Custom-Controls)  
To keep learning about FSW, head to the [Basic Concepts](https://github.com/FullSpectrumWebForms/FullSpectrumWebForms/wiki/Basic-Concepts) section of the wiki
