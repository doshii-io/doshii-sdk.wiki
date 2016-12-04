# Locations

#### Doshii.Orders.retrieveAll

Get Orders for a Location.

This endpoint accepts several query parameters to filter the data returned. Data will be returned chronologically.

```js
// GET /partner/v3/orders
Doshii.Orders.retrieveAll({
  doshiiLocationId: 'YOUR_LOCATION_ID' // Required
}).then((result) => {
    // Do awesome stuff here
  })
  .catch((err) => {
    // Manage any errors here
  })
```

#### Doshii.Orders.retrieveOne
Get an Order by id

```js
// GET /partner/v3/orders/:id
Doshii.Orders.retrieveOne({
  doshiiLocationId: 'YOUR_LOCATION_ID', // Required
  orderId: 'ORDER_ID'
}).then((result) => {
  // Do awesome stuff here
  })
  .catch((err) => {
  // Manage any errors here
  })
```

#### Doshii.Orders.create
Create an Order at a Location. Orders can be for a future time and/or paid.

```js
// POST /partner/v3/orders
Doshii.Orders.create({
  doshiiLocationId: 'YOUR_LOCATION_ID', // Required
  name: 'Tony Tester', // Required
  ref: 'INTERNAL_REFERENCE',
  email: 'tony@mail.com', // Required
  phone: '0123456789',
  address: {
    line1: '616 St Kilda Road',
    line2: 'Level 8',
    city: 'Melbourne',
    state: 'VIC',
    postalCode: '3004',
    country: 'AU'
  },
  points: 100
}).then((result) => {
  // Do awesome stuff here
  })
  .catch((err) => {
  // Manage any errors here
  })
```

#### Doshii.Orders.update
Update an Order at a Location.

```js
// PUT /partner/v3/orders/:id
Doshii.Orders.update({
  doshiiLocationId: 'YOUR_LOCATION_ID', // Required
  orderId: 'ORDER_ID', // Required
  // Followed by the fields you'd like to update
}).then((result) => {
  // Do awesome stuff here
  })
  .catch((err) => {
  // Manage any errors here
  })
```

#### Doshii.Orders.retrieveTransactions
Get all Transactions for an Order

```js
// GET /partner/v3/orders/:id/transactions
Doshii.Orders.retrieveTransactions({
  doshiiLocationId: 'YOUR_LOCATION_ID', // Required
  orderId: 'ORDER_ID'
}).then((result) => {
  // Do awesome stuff here
  })
  .catch((err) => {
  // Manage any errors here
  })
```

#### Doshii.Orders.createTransaction
Create an Order at a Location. Orders can be for a future time and/or paid.

```js
// POST /partner/v3/orders/:id/transactions
Doshii.Orders.createTransaction({
  doshiiLocationId: 'YOUR_LOCATION_ID', // Required
  orderId: 'ORDER_ID', // Required
  amount: 1000, // Required
  status: 'pending',
}).then((result) => {
  // Do awesome stuff here
  })
  .catch((err) => {
  // Manage any errors here
  })
```
