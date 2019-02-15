The database is a *MongoDB* database.

## Collection list

### Organization (`organizations`)

```JSON
{
  "_id": "",
  "name": "",
  "description": "",
  "locations": [
    
  ],
  "localisations": [
    {
      "street": "",
      "city": "",
      "zipCode": "",
      "country": "",
      "longitude": 0,
      "latitude": 0
    }
  ],
  "tags": [
    {
      "id": "",
      "name": ""
    }
  ]
}
```

### User (`users`)

```JSON
{
  "_id": "",
  "username": "",
  "password": "",
  "roles": [
      "role",
      "role"
  ]
}
```

## Previous architecture guess

### Location 

| Field name    | Type     |
| :------------ |:---------|
| id            | String   |
| street        | String   | 
| city          | String   |
| zip_code      | String   |
| country       | String   |
| longitude     | Double   |
| latitude      | Double   |

### Tag 

| Field name    | Type     |
| :------------ |:---------|
| id            | String   | 
| name          | String   |

### User 

| Field name    | Type                  |
| :------------ |:----------------------|
| id            | String                | 
| username      | String                |
| password      | String `(encrypted)`  | 
| roles         | String[]              |

The `roles` field may be an array of raw String (not based on an Enum).

### Organization

| Field name    | Type     |
| :------------ |:---------|
| id            | String   | 
| name          | String   |
| description   | String   |
| locations     | String[] |
| tags          | String[] |

The `locations` and `tags` fields might be array of `Location`'s `id` and `Tag`'s `id`.

