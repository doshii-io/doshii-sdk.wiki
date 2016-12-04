# Locations

#### Doshii.Members.retrieveAll
Get all the members for an organisation including app's members if exists.

```js
// GET /partner/v3/members
Doshii.Members.retrieveAll({
  doshiiOrganisationId: 'YOUR_ORGANISATION_ID' // Required
}).then((result) => {
    // Do awesome stuff here
  })
  .catch((err) => {
    // Manage any errors here
  })
```

#### Doshii.Members.retrieveOne
Get a single organisation member including the app's member if exists.

```js
// GET /partner/v3/members/:id
Doshii.Members.retrieveOne({
  doshiiOrganisationId: 'YOUR_ORGANISATION_ID', // Required
  memberId: 'MEMBER_ID' // Required
}).then((result) => {
  // Do awesome stuff here
  })
  .catch((err) => {
  // Manage any errors here
  })
```

#### Doshii.Members.create
Create a member for an Organisation. The member will be available in each Location owned by the Organisation.

```js
// POST /partner/v3/members
Doshii.Members.create({
  doshiiOrganisationId: 'YOUR_ORGANISATION_ID', // Required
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

#### Doshii.Members.update
Update a member for an app.

```js
// PUT /partner/v3/members/:id
Doshii.Members.update({
  doshiiOrganisationId: 'YOUR_ORGANISATION_ID', // Required
  memberId: 'MEMBER_ID', // Required
  // Followed by the fields you'd like to update
}).then((result) => {
  // Do awesome stuff here
  })
  .catch((err) => {
  // Manage any errors here
  })
```

#### Doshii.Members.remove
Deletes a member for an app.

```js
// DELETE /partner/v3/members/:id
Doshii.Members.remove({
  doshiiOrganisationId: 'YOUR_ORGANISATION_ID', // Required
  memberId: 'MEMBER_ID', // Required
}).then((result) => {
  // Do awesome stuff here
  })
  .catch((err) => {
  // Manage any errors here
  })
```
