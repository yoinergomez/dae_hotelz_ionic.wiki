# Service Reservations

### Show all reservations
> GET /v1/reservations
>
> Header { "Authorization": "Bearer" + token }

#### Response
Los estados a manejar son: 
A -> Reserva activa
C -> Reserva cancelada
D -> Reserva ya caducada, ya pasó la fecha

```json

{
  "reservations": [
    {
      "hotel_id": "5a1064fdab4b14d8c09f5300",
      "hotel_name": "Sede Bogotá",
      "hotel_thumbnail": "http://www.hotelarielsoaxtepec.com/hotel3.jpg",
      "hotel_location": {
        "address": "556 Williams Avenue, Evergreen, Federated States Of Micronesia, 6771",
        "lat": -41.475662,
        "long": 121.884053
      },
      "check_in": "11:39",
      "check_out": "09:01",
      "hotel_website": "http://www.RODEOLOGY.com",
      "reservation": [
        {
          "state": "A-C-D",
          "reserve_id": "1234235",
          "arrive_date": "",
          "leave_date": "",
          "room": {
            "room_type": "lujosa",
            "capacity": 3,
            "price": "$53,908",
            "currency": "COP",
            "room_thumbnail": "http://www.hotelarielsoaxtepec.com/hotel3.jpg",
            "description": "Officia consectetur deserunt laborum elit velit velit excepteur laboris pariatur labore labore nisi ipsum. Et esse eiusmod nulla ad elit et fugiat nostrud aute ut. Officia ullamco et Lorem pariatur laboris. Elit non id laboris aliquip proident reprehenderit veniam in cupidatat aute in sunt eu. Consectetur anim qui aliquip consequat. Consequat veniam ipsum Lorem consectetur ad enim pariatur magna magna excepteur fugiat officia exercitation veniam. Esse sit irure cillum sunt consequat ipsum dolor ex magna occaecat aute non occaecat culpa.\r\n",
            "beds": {
              "simple": 2,
              "double": 2
            }
          }
        }
      ]
    },
    {
      "hotel_id": "5a1064fdab4b14d8c09f5300",
      "hotel_name": "Sede Medellin",
      "hotel_thumbnail": "http://www.hotelarielsoaxtepec.com/hotel3.jpg",
      "hotel_location": {
        "address": "556 Williams Avenue, Evergreen, Federated States Of Micronesia, 6771",
        "lat": -41.475662,
        "long": 121.884053
      },
      "check_in": "11:39",
      "check_out": "09:01",
      "hotel_website": "http://www.RODEOLOGY.com",
      "reservation": [
        {
          "state": "A-C-D",
          "reserve_id": "1234235",
          "arrive_date": "",
          "leave_date": "",
          "room": {
            "room_type": "lujosa",
            "capacity": 3,
            "price": "$53,908",
            "currency": "COP",
            "room_thumbnail": "http://www.hotelarielsoaxtepec.com/hotel3.jpg",
            "description": "Officia consectetur deserunt laborum elit velit velit excepteur laboris pariatur labore labore nisi ipsum. Et esse eiusmod nulla ad elit et fugiat nostrud aute ut. Officia ullamco et Lorem pariatur laboris. Elit non id laboris aliquip proident reprehenderit veniam in cupidatat aute in sunt eu. Consectetur anim qui aliquip consequat. Consequat veniam ipsum Lorem consectetur ad enim pariatur magna magna excepteur fugiat officia exercitation veniam. Esse sit irure cillum sunt consequat ipsum dolor ex magna occaecat aute non occaecat culpa.\r\n",
            "beds": {
              "simple": 2,
              "double": 2
            }
          }
        }
      ]
    }
  ]
}
```

### Cancel reservation
> DELETE /v1/reservations?reserve_id=123456
>
> Header { "Authorization": "Bearer" + token }

#### Response
##### status: 200
```json
{
   "message": "Su reserva fue cancelada exitosamente!!"
}
```