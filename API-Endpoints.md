# List of callable API Endpoints

## Important Notes

All HTTP requests of POST and PUT methods should be send as JSON requests. As such, the following is needed:

In HTTP request's headers:
Content-Type: application/json



## Dashboard / Overview

| Endpoint | Method | Description | Permissions* | Progress | Notes |
| -------- | ------ | ----------- | ----------- | -------- | ----- |
| /restaurants | GET | Get all restaurants. Possible to filter based on criteria | All Users | 70% | Filters undone |
| /restaurants | POST | Create a new restaurant. Required fields listed below | Admin & Owners | 100% | - |
| /restaurants/**&lt;id&gt;** | GET | Get details of restaurant (of supplied id) | All Users |  0% | - |
| /restaurants/**&lt;id&gt;** | PUT | Update details of restaurant (of id), including menus | Admin & Owners | 0% | To add / update / delete menus to this restaurant, use this method |
| /restaurants/**&lt;id&gt;** | DELETE | Delete this restaurant (of id) | Admin | 0% | Owners wishing to delete their restaurant should probably send requests to Admin | 
| /restaurants/**&lt;id&gt;**/menus | GET | Get all menus of restaurant (of id) | All Users | 0% | - |


### GET /restaurants

Get all restaurants.

Example: retrieving all restaurants named KFC

Request:

```
GET /restaurants?name=KFC
```

Response:

```
{

}
```

### POST /restaurants

Create a new restaurant with menus (optional, encouraged). If success, returns the saved details.

Example: creating a new Yoshinoya Restaurant with 2 menus

Request:

``` 
POST / restaurants
{
  "name": "Yoshinoya", 
  "address": "5-2-1 Tsukiji, Chuo-ku, Tokyo", 
  "geolocation": "35.663968,139.770473",  // optional for now
  "email": "steaks@gmail.com", 
  "tags": "beef, franchise, japanese",  // optional
  "menus": [
    {"name": "Gyudon", 
     "price": 300.00,
     "currency": "JPY",
     "images": ["http://yoshi.no/ya.jpg"]
    },
    {"name": "Curry Rice Set", 
     "price": 500.00,
     "currency": "JPY",
     "images": ["http://yoshi.no/ya.jpg"]
    }
  ]
}
```

Response:

```
{
  "_id": "27342859401923012401",  // notice the returned ID
  "name": "Yoshinoya", 
  "address": "5-2-1 Tsukiji, Chuo-ku, Tokyo", 
  "geolocation": "35.663968,139.770473",
  "email": "steaks@gmail.com", 
  "tags": "beef, franchise, japanese",
  "menus": [
    {"name": "Gyudon", 
     "price": 300.00,
     "currency": "JPY",
     "images": ["http://yoshi.no/ya.jpg"]
    },
    {"name": "Curry Rice Set", 
     "price": 500.00,
     "currency": "JPY",
     "images": ["http://yoshi.no/ya.jpg"]
    }
  ]
}
```