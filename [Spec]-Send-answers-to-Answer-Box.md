# Send answers to Answer Box

## Summary
How answers are sent to Answer Box


## Client
* Client's answers are emitted to server on channel `answer-room` with following format:

|key|value type|description|
|-----------|-----------|-----------|
|codeRoom|string|The code of the room Client is currently in|
|message|string|The answer being submitted by Client|

_Example_
```js
{
  codeRoom: 'PBM9P7O_1',
  message: 'animal'
}
```

## Server
* Broadcast Content (server only broadcast to user in the room with `codeRoom` contained Client's message)

|key|value type|description|
|-----------|-----------|-----------|
|user|string|username of sending user|
|message|string|the message to be displayed on answer box|
|type|number|a number to represent the answer status|

_Example_
```js
{
  user: 'user123',
  content: 'hit!',
  type: 3,
}
```

