# Transactions

#### Doshii.Transactions.retrieveOne

Get a single Transaction.

```js
// GET /partner/v3/transactions/:id
Doshii.Transactions.retrieveOne({
  transactionId: 'YOUR_TRANSACTION_ID' // Required
}).then((result) => {
    // Do awesome stuff here
  })
  .catch((err) => {
    // Manage any errors here
  })
```

#### Doshii.Transactions.create
Create a Transaction.

Transactions can only be created (in this way) for "accepted" Orders.

```js
// POST /partner/v3/transactions
Doshii.Transactions.create({
  amount: '1000', // In cents. Required
  orderId: 'YOUR_ACCEPTED_TRANSACTION_ID' // Required
}).then((result) => {
  // Do awesome stuff here
  })
  .catch((err) => {
  // Manage any errors here
  })
```

#### Doshii.Transactions.update
Update a Transaction.

```js
// PUT /partner/v3/transactions/:id
Doshii.Transactions.update({
  transactionId: 'TRANSACTION_ID', // Required
  status: 'STATUS_CODE', // 'complete', 'cancelled' or 'pending' accepted (depending on the state). Required
  version: 'VERSION_HASH' // Required
  // Followed by the fields you'd like to update
}).then((result) => {
  // Do awesome stuff here
  })
  .catch((err) => {
  // Manage any errors here
  })
```
