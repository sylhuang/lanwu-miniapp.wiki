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
  "roles": [
    "user"
  ],
  "balance": 0,
  "wallet": [
    {
      "id": 1683641095812,
      "type": "guest",
      "activation": "2023-05-09T14:04:55.812Z",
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
    "id": "000010",
    "balance": 10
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


