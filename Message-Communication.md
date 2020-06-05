Activity:
In our activities, the clientConnector Singleton usually sends messages of different types to the server via TCP. After that, in most cases a listener is registered aswell. 

Server:
On the server the corresponding message is received in a listener. The functionality that should happen afterwards is placed in the functionality-methods. When the server is done with the logic, another message is sent back to the Client. In some cases a broadcast to all clients happens aswell. 

Client:
When the server sends the message back (as an answer to the requested functionality/logic), the client receives the message in the listener that was registered, as mentioned before. In these listeners, some callbacks might be called too. 

UI:
To avoid having logic in the UI, almost everything happens on the server. New information is sent back via the answer-messages. To apply those changes, the client had to call a callback. These callbacks are registered in the activity. Basically they apply the requested changes, like user-feedback or new activities that should be shown. 