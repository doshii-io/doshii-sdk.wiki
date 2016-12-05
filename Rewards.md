# Locations

#### Doshii.Rewards.retrieveAll
Get all available Rewards for a Member

```js
// GET /partner/v3/members/:id/rewards
Doshii.Rewards.retrieveAll({
  doshiiOrganisationId: 'YOUR_ORGANISATION_ID', // Required
  memberId: 'MEMBER_ID' // Required
}).then((result) => {
    // Do awesome stuff here
  })
  .catch((err) => {
    // Manage any errors here
  })
```

#### Doshii.Rewards.retrieveOne
Get a single Reward for a Member

```js
// GET /partner/v3/members/:id/rewards/:id
Doshii.Rewards.retrieveOne({
  doshiiOrganisationId: 'YOUR_ORGANISATION_ID', // Required
  memberId: 'MEMBER_ID', // Required
  rewardId: 'REWARD_ID' // Required
}).then((result) => {
  // Do awesome stuff here
  })
  .catch((err) => {
  // Manage any errors here
  })
```

#### Doshii.Rewards.create
Create (append) new Member Rewards

```js
// POST /partner/v3/members/:id/rewards
Doshii.Rewards.create({
  doshiiOrganisationId: 'YOUR_ORGANISATION_ID', // Required
  memberId: 'MEMBER_ID', // Required
  rewards: [{ // Note that this is an array of objects
    ref: '123', // Required
    name: '10% off your order', // Required
    description: 'Any suitable description if any',
    surcountType: 'percentage', // Required
    surcountAmount: '-10' // Required
  }]
}).then((result) => {
  // Do awesome stuff here
  })
  .catch((err) => {
  // Manage any errors here
  })
```

#### Doshii.Rewards.update
Update a given member's reward.

```js
// PUT /partner/v3/members/:id/rewards/:id
Doshii.Rewards.update({
  doshiiOrganisationId: 'YOUR_ORGANISATION_ID', // Required
  rewardId: 'REWARD_ID', // Required
  memberId: 'MEMBER_ID', // Required
  // Followed by the fields you'd like to update
}).then((result) => {
  // Do awesome stuff here
  })
  .catch((err) => {
  // Manage any errors here
  })
```

#### Doshii.Rewards.updateAll
Update all Rewards for a Member. Removes old Rewards and creates any provided new Rewards.

```js
// PUT /partner/v3/members/:id/rewards/:id
Doshii.Rewards.updateAll({
  doshiiOrganisationId: 'YOUR_ORGANISATION_ID', // Required
  rewardId: 'REWARD_ID', // Required
  memberId: 'MEMBER_ID', // Required
  rewards: [{ // Note that this is an array of objects
    ref: '123', // Required
    name: '10% off your order', // Required
    description: 'Any suitable description if any',
    surcountType: 'percentage', // Required
    surcountAmount: '-10' // Required
  }] // This will replace all rewards
}).then((result) => {
  // Do awesome stuff here
  })
  .catch((err) => {
  // Manage any errors here
  })
```

#### Doshii.Rewards.remove
Remove a Reward from a Member

```js
// DELETE /partner/v3/members/:id/rewards/:id
Doshii.Rewards.remove({
  doshiiOrganisationId: 'YOUR_ORGANISATION_ID', // Required
  rewardId: 'REWARD_ID', // Required
  memberId: 'MEMBER_ID' // Required
}).then((result) => {
  // Do awesome stuff here
  })
  .catch((err) => {
  // Manage any errors here
  })
```

#### Doshii.Rewards.accept
Accept the request for the member to redeem the reward. This request is held open until the POS confirms the Reward has been consumed or until a timeout of 30 seconds has passed.

```js
// PUT /partner/v3/members/:id/rewards/:id/accept
Doshii.Rewards.accept({
  doshiiOrganisationId: 'YOUR_ORGANISATION_ID', // Required
  rewardId: 'REWARD_ID', // Required
  memberId: 'MEMBER_ID', // Required
  consume: true // Optional
  // Followed by the fields you'd like to update
}).then((result) => {
  // Do awesome stuff here
  })
  .catch((err) => {
  // Manage any errors here
  })
```

#### Doshii.Rewards.reject
Reject the request for the member to redeem the reward

```js
// PUT /partner/v3/members/:id/rewards/:id/reject
Doshii.Rewards.reject({
  doshiiOrganisationId: 'YOUR_ORGANISATION_ID', // Required
  rewardId: 'REWARD_ID', // Required
  memberId: 'MEMBER_ID', // Required
  consume: true, // Optional
  reason: 'Will redeem next time'
  // Followed by the fields you'd like to update
}).then((result) => {
  // Do awesome stuff here
  })
  .catch((err) => {
  // Manage any errors here
  })
```

#### Doshii.Rewards.acceptPoints
Accept the request for the member to redeem points. This request is held open until the POS confirms the Points have been consumed or until a timeout of 30 seconds has passed.

```js
// PUT /partner/v3/members/:id/points/accept
Doshii.Rewards.acceptPoints({
  doshiiOrganisationId: 'YOUR_ORGANISATION_ID', // Required
  rewardId: 'REWARD_ID', // Required
  memberId: 'MEMBER_ID', // Required
  remainingPoints: 5 // Optional
  // Followed by the fields you'd like to update
}).then((result) => {
  // Do awesome stuff here
  })
  .catch((err) => {
  // Manage any errors here
  })
```

#### Doshii.Rewards.rejectPoints
Reject the request for the member to redeem points

```js
// PUT /partner/v3/members/:id/points/reject
Doshii.Rewards.rejectPoints({
  doshiiOrganisationId: 'YOUR_ORGANISATION_ID', // Required
  rewardId: 'REWARD_ID', // Required
  memberId: 'MEMBER_ID', // Required
  remainingPoints: 5, // Optional
  reason: 'Will redeem next time'
  // Followed by the fields you'd like to update
}).then((result) => {
  // Do awesome stuff here
  })
  .catch((err) => {
  // Manage any errors here
  })
```
