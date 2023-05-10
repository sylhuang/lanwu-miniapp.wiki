# users 用户
### getOrCreateCurrentUser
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
      "id": 1683692161422,
      "type": "guest",
      "activation": "2023-05-10T04:16:01.422Z",
      "expiration": null,
      "balance": null
    }
  ]
}
```

### getUsers
_Description_
* Get and return all users match filter condition.

_Parameters_ 
```
{
  "filter": {
    "id": "000010",
  }
}
```

_Return_
* User Object Array - e.g. `[]`

### updateUserInfo
_Description_
* Update a user's basic info given id.

_Parameters_ 
```
{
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

### addCardByType
_Description_
* Add a card to a user's wallet.

_Parameters_ 
```
{
  "data": {
    "id": "000000",
    "cardType": "seasonal", #"annual", "times"
  }
}
```

_Return_
```
{
  "id": "000000",
  "wallet": [
    {
      "id": 1683642443842,
      "type": "times",
      "activation": "2023-04-20T00:00:00.000Z",
      "expiration": "2024-04-19T00:00:00.000Z",
      "balance": 10
    },
    {
      "id": 1683645636884,
      "type": "seasonal",
      "activation": null,
      "expiration": null,
      "balance": null
    }
  ]
}
```

### removeCardById
_Description_
* Remove a card from a user's wallet.

_Parameters_ 
```
{
  "data": {
    "id": "000010",
    "cardId": 1683641095812
  }
}
```

_Return_
```
{
  "id": "000000",
  "wallet": [
    {
      "id": 1683642443842,
      "type": "times",
      "activation": "2023-04-20T00:00:00.000Z",
      "expiration": "2024-04-19T00:00:00.000Z",
      "balance": 10
    }
  ]
}
```

### activateCardById
_Description_
* Activate a card from a user's wallet. Note: only seasonal card can be activated at this time.

_Parameters_ 
```
{
  "data": {
    "id": "000010",
    "cardId": 1683641095812
  }
}
```

_Return_
```
{
  "id": "000000",
  "wallet": [
    {
      "id": 1683642443842,
      "type": "times",
      "activation": "2023-05-20T00:00:00.000Z",
      "expiration": "2024-05-19T00:00:00.000Z",
      "balance": 10
    },
    {
      "id": 1683645636884,
      "type": "seasonal",
      "activation": "2023-05-01T00:00:00.000Z",
      "expiration": "2023-07-31T23:59:59.000Z",
      "balance": null
    }
  ]
}
```
