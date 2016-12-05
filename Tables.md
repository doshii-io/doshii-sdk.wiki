# Locations

#### Doshii.Tables.retrieveAll

Get Tables for a Location.

```js
// GET /partner/v3/tables
Doshii.Tables.retrieveAll({
  doshiiLocationId: 'YOUR_LOCATION_ID' // Required
}).then((result) => {
    // Do awesome stuff here
  })
  .catch((err) => {
    // Manage any errors here
  })
```

#### Doshii.Tables.retrieveOne
Get table details and associated checkins if any, by name

```js
// GET /partner/v3/tables/:name
Doshii.Tables.retrieveOne({
  doshiiLocationId: 'YOUR_LOCATION_ID', // Required
  name: 'TABLE_NAME' // Required
}).then((result) => {
    // Do awesome stuff here
  })
  .catch((err) => {
    // Manage any errors here
  })
```

#### Doshii.Tables.retrieveBookings
Get pending table bookings

```js
// GET /partner/v3/tables/:name/bookings
Doshii.Tables.retrieveBookings({
  doshiiLocationId: 'YOUR_LOCATION_ID', // Required
  name: 'TABLE_NAME', // Required
  from: // From epoch (Optional)
  to: // From epoch (Optional)
  offset: // (Optional)
  limit: // (Optional)
}).then((result) => {
    // Do awesome stuff here
  })
  .catch((err) => {
    // Manage any errors here
  })
```

#### Doshii.Tables.retrieveCheckins
Get active checkins for a table.

```js
// GET /partner/v3/tables/:name/bookings
Doshii.Tables.retrieveCheckins({
  doshiiLocationId: 'YOUR_LOCATION_ID', // Required
  name: 'TABLE_NAME', // Required
}).then((result) => {
    // Do awesome stuff here
  })
  .catch((err) => {
    // Manage any errors here
  })
```

#### Doshii.Tables.retrieveOrders
Get active orders for a table.

```js
// GET /partner/v3/tables/:name/bookings
Doshii.Tables.retrieveOrders({
  doshiiLocationId: 'YOUR_LOCATION_ID', // Required
  name: 'TABLE_NAME', // Required
}).then((result) => {
    // Do awesome stuff here
  })
  .catch((err) => {
    // Manage any errors here
  })
```
