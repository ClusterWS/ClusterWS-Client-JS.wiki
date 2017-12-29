ClusterWS Pub/Sub system is the only way to communicate between different clients `client` <-> `client` communication.

```js
...
const channel

socket.on('connect', () => {
    // Subscribe to the channel (can be any channels you want)
    channel = socket.subscribe('any-channel-name')
    
    // Listen on messages in that channel
    channel.watch((message) => {
        // Execute code when receive any messages on the channel 
    })

    // Publish any message you want
    channel.publish('any-message-you-want')

    // Unsubscribe from the channel
    channel.unsubscribe()
})
...
```

also you can chain everything if you want
```js
...
socket.on('connect', () => {
    socket.subscribe('any-channel-name').watch((message) => {
        // Execute code when receive any messages on the channel 
    }).publish('any-message-you-want')
})
...
```

in case if you want to get channel form the socket (must be subscribed before) you can use `getChannelByName` method

```js
...
const channel = socket.getChannelByName('channel-name')
channel.publish('message-to-that-channel')
...
```

***Please note that you can subscribe to the channels only if socket is connected to the server (not before that). You can subscription on `connect` event or on any other events you emit from the server.***