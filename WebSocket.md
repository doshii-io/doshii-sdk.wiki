# WebSocket

Initialize the library and the socket connection
```js
const Doshii = require('doshii-sdk')({
  clientId: 'YOUR_DOSHII_CLIENT_ID',
  clientSecret: 'YOUR_DOSHII_CLIENT_SECRET',
  env: 'sandbox',
  version: 'v3'
})
const DoshiiSocket = Doshii.WebSocket()
```

After establishing a connection, this library will automatically ping the server every 15 seconds in order to keep the connection alive.

Listen for general messages, this is where the server pong's your ping.
```js
DoshiiSocket.on('message', (data) => {
  console.log('message', data)
})
```
It's important to also listen for errors, you could `throw` here or handle in your own custom way
```js
DoshiiSocket.on('error', (error) => {
  console.log(error)
})
```
The rest of the events are pretty self explanatory
```js
DoshiiSocket.on('order_updated', (data) => {
  console.log('order_updated', data)
})

DoshiiSocket.on('transaction_created', (data) => {
  console.log('transaction_created', data)
})

DoshiiSocket.on('transaction_updated', (data) => {
  console.log('transaction_updated', data)
})

DoshiiSocket.on('menu_updated', (data) => {
  console.log('menu_updated', data)
})

DoshiiSocket.on('member_created', (data) => {
  console.log('member_created', data)
})

DoshiiSocket.on('member_updated', (data) => {
  console.log('member_created', data)
})

DoshiiSocket.on('checkin_created', (data) => {
  console.log('checkin_created', data)
})

DoshiiSocket.on('checkin_updated', (data) => {
  console.log('checkin_updated', data)
})

DoshiiSocket.on('checkin_deleted', (data) => {
  console.log('checkin_deleted', data)
})

DoshiiSocket.on('table_created', (data) => {
  console.log('table_created', data)
})

DoshiiSocket.on('table_updated', (data) => {
  console.log('table_updated', data)
})

DoshiiSocket.on('table_bulk_updated', (data) => {
  console.log('table_bulk_updated', data)
})

DoshiiSocket.on('table_deleted', (data) => {
  console.log('table_deleted', data)
})

DoshiiSocket.on('reward_redemption', (data) => {
  console.log('reward_redemption', data)
})

DoshiiSocket.on('points_redemption', (data) => {
  console.log('points_redemption', data)
})
```
