### Users
- _id (6-digit number string padded with 0)
- _openid
- name (String)
- role (String)
- balance (Number)
- wallet (Array)
  - card_id
  - card_type (String)
  - active (Bool)
  - activation_date (Date)
  - expiration_date (Date)
  - balance (Number)

### Visits
- user_id
- date (Date)
- card_id
- location (String/GeoPoint)