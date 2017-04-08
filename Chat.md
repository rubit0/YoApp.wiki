# Chat Service

The Chat Service uses SignalR for one-way real-time communication towards the clients.
This means that a client only receives messages from SignalR hubs but does not send back messages via the same channel.
To send messages, the client must call to an API endpoint which is more reliable then SignalR which can drop messages.

### Framework limitation
Due to using SignalR, this ASP.NET Core service must target the full .NET framework.

## Hubs
**Main**

This is currently the only Hub on which all clients must listen to in order to receive messages.

## API
There is only one endpoint which simply sends a message to a target receiver.

| URL               | Method | Params              | Success | Error       |
|-------------------|--------|---------------------|---------|-------------|
| /messages/set/    | POST   | receiver, message   | OK      | Bad Request |