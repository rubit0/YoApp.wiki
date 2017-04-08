# Chat Service

The Chat Service uses SignalR for one-way real-time communication towards the clients.
This means that a client only receives messages from SignalR hubs but does not send back messages via the same channel.
To send messages, the client must call to an API endpoint which is more reliable then SignalR which can drop messages.

