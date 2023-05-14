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
* Charge a card given card id based on today's date.

_Parameters_ 
```
{
  "action": "chargeCardById",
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

### getValidCards
_Description_
* Get a list of valid cards for a user, including ones activate-able.

_Parameters_ 
```
{
  "action": "getValidCards",
  "data": {
    "id": "000000"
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
* Get user's checkin status today.

_Parameters_ 
```
{
  "action": "getCheckInStatus",
  "data": {
    "id": "000000"
  }
}
```

_Return_
```
{
  "isCheckedIn": Boolean,
  "cardId": String,
}
```

### checkin
_Description_
* Check in a user today with given card. This will automatically create a new visit record for this user and charge the card or user depending on card and date.

_Parameters_ 
```
{
  "action": "checkin",
  "data": {
    "id": String,
    "cardId": String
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
