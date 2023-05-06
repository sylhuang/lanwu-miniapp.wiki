### User
- open_id
- phone (number)
- name (text)
- role (text/enum)
- balance (number)
- wallet (array)
  - card_id
  - card_type (text/enum)
  - active (boolean)
  - activation_date (datetime)
  - expiration_date (datetime)
  - balance (number)

### Visit
- user_id
- date (datetime)
- card_id
