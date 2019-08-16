**URL**: `/users`  

**Method**: `POST`  

**Auth required**: NO

**Body fields**:

| Field                   | Type      | Required  | Validation                  |Note            |
|-------------------------|-----------|-----------|-----------------------------|----------------|
| `name`                  | `String`  | yes       |                             |                |
| `email`                 | `String`  | yes       | valid email form, unique    |                |
| `password`              | `String`  | yes       | 6 or more characters        |                |

### Success Response

`201 Created`

```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyIjp7ImlkIjoiNWQ1M2ViMDRmMDc4NDExYmIwNjM4OWQxIn0sImlhdCI6MTU2NTc4NzY4NSwiZXhwIjoxNTY2MTQ3Njg1fQ.3LuiLczhWN0vsd2Xx0_nP7ggsoZu5kFO4PqUkCvty7U",
}
```

Token is valid for 1 month.

Once token is obtained, it needs to be added to all requests in the header as `x-auth-token`, where auth is required.

### Example

Registering a user

`POST /users`
```json
{
  "name": "Anonymus",
  "email": "someone@something.com",
  "password": "pazzw0rd"
}
```