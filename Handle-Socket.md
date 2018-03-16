#### JavaScript | [TypeScript]()

**Page Content:** 
- [Listen on events from the client ](#listen-on-events-from-the-server)
- [Send events to the client](#send-events-to-the-server)
- [ClusterWS JavaScript Client reserved events](#clusterws-javascript-client-reserved-events)

***Note:** that `send` method allows only direct  `server <-> client` communication, don't use `send` method to communicate between different clients as it will not scale, for communication between different clients use `Pub/Sub` system.*

### Listen on events from the server
To listen on events which are send from the server use `on` method provided by `socket`:
```js
// Listen on method from client
socket.on('myeventname', (data) => {
  // your code to execute on event
})
```

### Send events to the server
To send message to the server use `send` method provided by `socket`:
```js
// you can send any 'data'
socket.send('nameoftheevent', data)
```
***Note:** do not to send events which starts with `#` or reserved events such as `disconnect`, `connection`, `error`.*

### ClusterWS JavaScript Client reserved events:
```js
// executed when client is connected to the server
socket.on('connect', () => {
  // your code to execute on connect event
})

// executed when error has happened
socket.on('error', (err) => {
  // your code to execute on error event
})

// executed when client is disconnected from the server
socket.on('disconnect', (code, reason) => {
  // your code to execute on disconnect event
})
```
