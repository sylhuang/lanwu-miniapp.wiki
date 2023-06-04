# login 登录
_Description_
* Get and return one user based on current user openid. Create and return the user if it does not exist.

_Parameters_ 

`None`

_Return_
```
{
  "id": "000000",
  "name": "meeple000000",
  "alias": null,
  "roles": [
    "user"
  ],
  "balance": 0,
  "wallet": [
    {
      "id": "1683692161422",
      "type": "guest",
      "activation": "2023-05-10T04:16:01.422Z",
      "expiration": null,
      "balance": null
    }
  ]
}
```

# user 用户
### getUserById
_Description_
* Get and one user based on user id

_Parameters_ 
```
{
  "action": "getUserById",
  "data": {
    "id": "000000",
  }
}
```

_Return_
```
{
  "id": String,
  "name": String,
  "alias": String,
  "roles": Array[String],
  "balance": Number,
  "visits": Number,
  "wallet": Array[Card {
    "id": String,
    "type": String,
    "activation": Date,
    "expiration": Date,
    "balance": Number
  }]
}
```

### updateUserInfo
_Description_
* Update a user's basic info given id.

_Parameters_ 
```
{
  "action": "updateUserInfo",
  "data": {
    "id": "000000",
    "balance": -10
  }
}
```

_Return_
```
{
  "id": "000000",
  "name": "meeple000000",
  "balance": -10
}
```

### grantAdminById
_Description_
* Grant or revoke admin right of a user

_Parameters_ 
```
{
  "action": "grantAdminById",
  "data": {
    "id": "000000",
    "grant": true # [optional] default: true
  }
}
```

_Return_
```
{
  "id": "000000"
}
```

# card 卡
### addCardByType
_Description_
* Add a card to a user's wallet.

_Parameters_ 
```
{
  "action": "addCardByType",
  "data": {
    "id": "000000",
    "cardType": "seasonal" #"annual", "times"
  }
}
```

_Return_
```
{
  "id": String,
  "wallet": Array[Card {
    "id": String,
    "type": String,
    "activation": Date,
    "expiration": Date,
    "balance": Number
  }]
}
```

### removeCardById
_Description_
* Remove a card from a user's wallet.

_Parameters_ 
```
{
  "action": "removeCardById",
  "data": {
    "id": "000000",
    "cardId": "1683641095812"
  }
}
```

_Return_
```
{
  "id": String,
  "wallet": Array[Card {
    "id": String,
    "type": String,
    "activation": Date,
    "expiration": Date,
    "balance": Number
  }]
}
```

### activateCardById
_Description_
* Activate a card from a user's wallet. Note: only seasonal card can be activated at this time.

_Parameters_ 
```
{
  "action": "activateCardById",
  "data": {
    "id": "000000",
    "cardId": "1683641095812"
  }
}
```

_Return_
```
{
   "id": String,
   "type": String,
   "activation": Date,
   "expiration": Date,
   "balance": Number
}
```

### chargeCardById
_Description_
* Charge a card given card id based on date. (Or give back credit if `revoke` is true)

_Parameters_ 
```
{
  "action": "chargeCardById",
  "data": {
    "id": "000000",
    "cardId": "1683641095812",
    "date": "2023-05-01" # [optional] default: today
    "revoke": false # [optional] default: false
  }
}
```

_Return_
```
{
   "id": String,
   "type": String,
   "activation": Date,
   "expiration": Date,
   "balance": Number
}
```

### getValidCards
_Description_
* Get a list of valid cards for a user, including ones activate-able.

_Parameters_ 
```
{
  "action": "getValidCards",
  "data": {
    "id": "000000",
    "date": "2023-05-01" # [optional] default: today
  }
}
```

_Return_
```
Array[Card {
   "id": String,
   "type": String,
   "activation": Date,
   "expiration": Date,
   "balance": Number
}]
```

# checkin 签到
### getCheckInStatus
_Description_
* Get user's checkin status.

_Parameters_ 
```
{
  "action": "getCheckInStatus",
  "data": {
    "id": "000000",
    "date": "2023-05-01" # [optional] default: today
  }
}
```

_Return_
```
{
  "isCheckedIn": Boolean,
  "cardId": String,
  "date": Date
}
```

### checkin
_Description_
* Check in a user with given card. This will automatically create a new visit record for this user and charge the card or user depending on card and date.

_Parameters_ 
```
{
  "action": "checkin",
  "data": {
    "id": String,
    "cardId": String,
    "date": "2023-05-01" # [optional] default: today
  }
}
```

_Return_
```
{
  "id": String,
  "cardId": String,
  "userId": String,
  "date": Date
}
```

### revokeCheckIn
_Description_
* Revoke a user's checkin on specified date. This will automatically delete the visit record and revoke the charge on card or user depending on card type and date.

_Parameters_ 
```
{
  "action": "revokeCheckIn",
  "data": {
    "id": String,
    "date": "2023-05-01" # [optional] default: today
  }
}
```

_Return_
```
{
  "revoked": Boolean
}
```

