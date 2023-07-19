# Send messages to Chat Box

## Summary
How messages are sent to Chat Box


## Client
### Sending message
* Client's messages are emitted to server on channel `chat-room` with following format:

|key|value type|description|
|-----------|-----------|-----------|
|codeRoom|string|The code of the room Client is currently in|
|message|string|The message being sent by a user in current room|

_Example_
```js
{
  codeRoom: 'PBM9P7O_1',
  message: 'hello!'
}
```

### Leaving room

### Joining room

## Server
* Broadcast Content (server only broadcast to user in the room with `codeRoom` contained Client's message)

|key|value type|description|
|-----------|-----------|-----------|
|user|string|username of sending user|
|content|string|the messages being sent by Client|
|type|string|font style for displaying on Chat Box|
|icon|string|key string to map to icon|

_Example_
```js
{
  user: 'user123',
  content: 'hello!',
  type: 'text-zinc-400',
  icon: 'XCircle'
}
```

