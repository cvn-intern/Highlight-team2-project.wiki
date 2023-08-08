# Send messages to Chat Box

## Summary
How messages are sent to Chat Box


## Client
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

## Server
* Broadcast Content (server only broadcast to user in the room with `codeRoom` contained Client's message)

|key|value type|description|
|-----------|-----------|-----------|
|user|string|username of sending user|
|content|string|the content to be shown in Chat Box|
|type|number|the type of the action on going|

### Sending message

_Example_
```js
{
  user: 'user123',
  content: 'hello!',
  type: 2,
}
```
### Leaving room
_Example_
```js
{
  user: 'user123',
  content: 'left',
  type: 1,
}
```

### Joining room
_Example_
```js
{
  user: 'user123',
  content: 'joined',
  type: 0,
}
```
