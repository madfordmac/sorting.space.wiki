# Basics
The protocol over the Websocket will be JSON. The client is expected to send the first message, which must be of type `hello`.

Each payload must have `type` key indicating the kind of message being transmitted. Other keys will vary based on the message type.

## Client ➡️ Server Types
### hello
First payload sent over the socket.

The `data` node contains the list of strings to sort.
```json
{
    "type": "hello",
    "data": [
        "string 1",
        "string 2",
        "[...]"
    ]
}
```

### answer
The answer to a `compare` message from the server.

The `answer` node is either "a" or "b" indicating which is the lower-ranked value.
```json
{
    "type": "answer",
    "answer": "a" or "b"
}
```

## Server ➡️ Client Types
### compare
A pair of values for the client to choose the lesser value from.

The `a` and `b` nodes are the two values to compare.
```json
{
    "type": "compare",
    "a": "First item",
    "b": "Second item"
}
```

### error
Indicates an error was encountered on the server. This will be the last message received on this socket.

The `message` node contains an error message to display to the user.
```json
{
    "type": "error",
    "message": "Display this to the user."
}
```

### result
The sorted list.

The `data` node is the list of sorted items, greatest to least.
```json
{
    "type": "result",
    "data": [
        "highest ranked item",
        "[...]",
        "least ranked item"
    ]
}
```