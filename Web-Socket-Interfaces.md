## Document of Socket.io

This application uses socket.io to get user location in real time.

- https://socket.io/docs/
- sample code(I just played around with.)
  - https://gist.github.com/duyoji/2ea80b5485112dd8cdcf3ab04ed77a1b

## Endpoint

**`/game`**

To connect to the server, write following code.
```javascript
const socket = io('localhost:8888/game');
```

## Event Type

### For client

#### socket.emit

To emit payload/data, write following code.
```javascript
socket.emit('eventType', payload)
```

- event types
  - `getRooms`
  - `createRoom`
  - `joinRoom`
  - `leaveRoom`
  - `updateLocation`
  - `closeGame`
  - `disconnect`

---

#### socket.on

To listen to an event, write following code. (It looks like [addEventListener](https://developer.mozilla.org/ja/docs/Web/API/EventTarget/addEventListener).)
```javascript
socket.on('eventType', callback)
```

- event types
  - `resultGetRooms`
  - `resultCreateRoom`
  - `resultJoinRoom`
  - `resultLeaveRoom`
  - `resultUpdateLocation`
