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
    channel.publish('any-data-you-want')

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
    }).publish('any-data-you-want')
})
...
```

in case if you want to get channel from the socket (must be subscribed before) you can use `getChannelByName` method

```js
...
const channel = socket.getChannelByName('channel-name')
channel.publish('data-to-that-channel')
...
```

***Note: You can subscribe to the channels only if socket is connected to the server (not before that). You can subscribe on `connect` event or on any other events you emit from the server.***