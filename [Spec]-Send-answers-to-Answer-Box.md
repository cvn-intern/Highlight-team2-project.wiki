# Send answers to Answer Box

## Summary
How answers are sent to Answer Box


## Client
* Client's answers are emitted to server on channel `answer-room` with following format:

|key|value type|description|
|-----------|-----------|-----------|
|codeRoom|string|The code of the room Client is currently in|
|message|string|The answer being submitted by a user in current room|

_Example_
```js
{
  codeRoom: 'PBM9P7O_1',
  message: 'animal'
}
```

## Server
* Broadcast Content (server only broadcast to user in the room with `codeRoom` in Client's message)

|key|value type|description|
|-----------|-----------|-----------|
|user|string|username of sending user|
|content|string|the contentto be displayed on Answer Box|
|type|string|font style for displaying answer status|
|icon|string|key string to map to icon|

_Example_
```js
{
  user: 'user123',
  content: 'hit!',
  type: 'text-zinc-400',
  icon: 'XCircle'
}
```

