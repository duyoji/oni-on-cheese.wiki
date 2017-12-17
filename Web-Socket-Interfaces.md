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

### Client

#### socket.emit

To emit payload/data, write following code.

`payload` is an object.

```javascript
socket.emit('eventType', payload)
```

- event types
  - `getRooms`
  - `createRoom`
  - `joinRoom`
  - `leaveRoom`
  - `updateLocation`
    - Note: This event has features of both `create` and `update`. 
    - payload
      - id (Required)
        - type: string
        - e.g.: '12345', 'abc238kd' or '#/ufaosdifj9'.
        - Note: socket.id, facebook_id and so on. ID should be unique.
      - name (Required)
        - type: string
        - e.g.: 'Tsuyoshi Maeda' or 'tsuyoshi_maeda'
        - Note: facebook name, socket.id and so on.
      - icon_url (Optional)
        - type: string
        - e.g.: 'https://example.com/thumbnail.png'
        - Note: This images will be used as a marker on google maps.
      - location (Required)
        - type: string 
        - e.g.: "{"latitude":1111,"longitude":-1111}"
        - Note: JSON.stringify({latitude: number, longitude: number})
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
