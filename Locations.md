# Locations

#### Doshii.Locations.retrieveAll
Get all Locations

```js
// GET /locations
Doshii.Locations.retrieveAll()
  .then((result) => {
    // Do awesome stuff here
  }).catch((err) => {
    // Manage any errors here
  })
```

#### Doshii.Locations.retrieveMenu
Get Menu for Location

```js
// GET /partner/v3/locations/:locationId/menu
Doshii.Locations.retrieveMenu({
  locationId: 'HASHED_LOCATION_ID' // Required
}).then((result) => {
  // Do awesome stuff here
}).catch((err) => {
  // Manage any errors here
})
```
