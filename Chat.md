# Chat Service

The Chat Service uses SignalR for one-way real-time communication towards the clients.
This means that a client can only receives messages from SignalR hubs but not vice versa.
Clients can send messages via an reliable API endpoint.

## Hubs
**Main**

This is currently the only Hub on which all clients can listen for incoming messages.

| Hub Name      | Payload           | Intent                   |
|---------------|-------------------|--------------------------|
| Main          | string:Message    | Receive Messages         |

## API


| URL               | Method | Params              | Success | Error       |
|-------------------|--------|---------------------|---------|-------------|
| /messages/send/   | POST   | receiver, message   | OK      | Bad Request |