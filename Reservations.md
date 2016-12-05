# Reservations

#### Doshii.Reservations.retrieveAll

Get booking all bookings within the query parameters

```js
// GET /partner/v3/bookings
Doshii.Reservations.retrieveAll({
  doshiiLocationId: 'YOUR_LOCATION_ID', // Required
  from: // From epoch (Optional)
  to: // From epoch (Optional)
  offset: // (Optional)
  limit: // (Optional)
  seated: // (Optional)
}).then((result) => {
    // Do awesome stuff here
  })
  .catch((err) => {
    // Manage any errors here
  })
```

#### Doshii.Reservations.retrieveOne
Get booking details

```js
// GET /partner/v3/bookings/:id
Doshii.Reservations.retrieveOne({
  doshiiLocationId: 'YOUR_LOCATION_ID', // Required
  reservationId: 'RESERVATION_ID'
}).then((result) => {
  // Do awesome stuff here
  })
  .catch((err) => {
  // Manage any errors here
  })
```

#### Doshii.Reservations.create
Create a Reservation at a Location.

```js
// POST /partner/v3/bookings
Doshii.Reservations.create({
  doshiiLocationId: 'YOUR_LOCATION_ID', // Required
  tableNames: ['Table 1'], // Required
  date: '2016-04-12T20:54:25.289Z', // Required
  covers: '4', // Required
  ref: '813889491',
  consumer: {
    name: '4', // Required
    email: 'user@test.com', // Required
    phone: '0415 123 456', // Required
    address: {
      line1: '616 St Kilda Road',
      line2: 'Level 8',
      city: 'Melbourne',
      state: 'VIC',
      postalCode: '3004',
      country: 'AU'
    }
  },
}).then((result) => {
  // Do awesome stuff here
  })
  .catch((err) => {
  // Manage any errors here
  })
```

#### Doshii.Reservations.update
Update a Reservation at a Location.

```js
// PUT /partner/v3/bookings/:id
Doshii.Reservations.update({
  doshiiLocationId: 'YOUR_LOCATION_ID', // Required
  reservationId: 'RESERVATION_ID', // Required
  // Followed by the fields you'd like to update
}).then((result) => {
  // Do awesome stuff here
  })
  .catch((err) => {
  // Manage any errors here
  })
```

#### Doshii.Reservations.remove
Deletes a Reservation for a Location.

```js
// DELETE /partner/v3/bookings/:id
Doshii.Reservations.remove({
  doshiiLocationId: 'YOUR_LOCATION_ID', // Required
  reservationId: 'RESERVATION_ID', // Required
}).then((result) => {
  // Do awesome stuff here
  })
  .catch((err) => {
  // Manage any errors here
  })
```

#### Doshii.Reservations.create
Creates a checkin based on the booking info which can be overridden

```js
// POST /partner/v3/bookings/:id/checkin
Doshii.Reservations.createCheckin({
  doshiiLocationId: 'YOUR_LOCATION_ID', // Required
  reservationId: 'RESERVATION_ID', // Required
  tableNames: ['Table 1'],
  covers: '4'
}).then((result) => {
  // Do awesome stuff here
  })
  .catch((err) => {
  // Manage any errors here
  })
```
