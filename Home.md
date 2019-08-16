## Base API url: 
`https://localhost:5000/api`

## Authentication:

Private endpoints require a valid **token** to be included in the header of the request. A token can be acquired through registration or login after.

Token is valid for 1 month.

Once token is obtained, it needs to be added to requests in the header as `x-auth-token` (in private routes).

## Routes:

| Description                              | Method  | URL                             | Authentication |
|------------------------------------------|---------|---------------------------------|----------------|
| [Register User](https://github.com/jpacsai/Dev-Connector/wiki/Register-User)| `POST`| `/users`| no |
| [Delete user & profile](#)               | `DELETE`| `/users/:user_id`               | **yes**        |
| [Login](#)                               | `POST`  | `/auth`                         | no             |
| [Me](#)                                  | `GET`   | `/auth`                         | **yes**        |
| [Create/update profile](#)               | `POST`  | `/profile`                      | **yes**        |
| [All profiles](#)                        | `GET`   | `/profile`                      | no             |
| [My profile](#)                          | `GET`   | `/profile/me`                   | **yes**        |
| [Profile by user ID](#)                  | `GET`   | `/profile/user/:user_id`        | no             |
| [Add experience](#)                      | `POST`  | `/profile/experience`           | **yes**        |
| [Update experience](#)                   | `PUT`   | `/profile/experience/:exp_id`   | **yes**        |
| [Delete experience](#)                   | `DELETE`| `/profile/experience/:exp_id`   | **yes**        |
| [Add education](#)                       | `POST`  | `/profile/education`            | **yes**        |
| [Update education](#)                    | `PUT`   | `/profile/education/:edu_id`    | **yes**        |
| [Delete education](#)                    | `DELETE`| `/profile/education/:edu_id`    | **yes**        |
| [GitHub repos](#)                        | `GET`   | `/profile/github/:username`     | no             |