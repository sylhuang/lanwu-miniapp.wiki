# users 用户
### getOrCreateCurrentUser
_Description_
* Get and return one user based on current user openid. Create and return the user if it does not exist.

_Parameters_ 
* None

_Return_
* User Object - e.g. `{"_id":"000000","_openid":"aaaaaaaaaaaaG4MVhYVcSGc7aaaa","name":"","role":"user","balance":0,"wallet":[{"card_id":1683559837672,"card_type":"guest","active":true,"activation_date":1683559837672,"expiration_date":null,"balance":null}]}`

### getUsers
_Description_
* Get and return all users match filter condition.

_Parameters_ 
* filter - e.g. `filter: { _id: '000010' }`

_Return_
* User Object Array - e.g. `[]`


