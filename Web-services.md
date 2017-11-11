## Endpoints
- API_PYTHON  
  https://hotelz-python-api.herokuapp.com/V1/

- API_GO  
  https://udeain.herokuapp.com/api/v1/  

- API_SCALA  
  https://dezameron-api-dae.herokuapp.com/v1/  

- API_NODE  
  https://api-hotelz-node.herokuapp.com/v1/  

| Resource | Description | Type | Example |
|-------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------|------|-----------------------------------------------------------------------------------|
| /rooms?arrive_date={arrive_date}& leave_date={info.leave_date}& city={city}& hosts={hosts}& room_type={room_type} | Get all availables room of a hotel. <br/> Format date: YYYY-MM-dd <br/> city: DANE code. <br/>  room_type: 'l' (luxury) or 's' (simple)  | GET | rooms?arrive_date=2017-11-10&leave_date=2017-11-11&city=05001&hosts=2&room_type=l |
| /reserve | Create a new reserve of a room | POST | [view more...](https://github.com/yoinergomez/dae_hotelz_ionic/wiki/Web-services#parameters-description-for-get-rooms) |
| . | . | . | . |

## Parameters description for get rooms
- Format date: YYYY-MM-dd  
- city: DANE city code 
- room_type: 'l' (luxury) or 's' (simple) 

## Body for reserve
```json
{
  "arrive_date": "2017-11-10",
  "leave_date": "2017-11-11",
  "room_type": "s",
  "capacity": 1,
  "beds": {
      "simple": 1,
      "double": 0
   },
  "hotel_id": "hotel_id",
  "user": {
    "doc_type": "cc",
    "doc_id": "123456789",
    "email": "example@email.com",
    "phone_number": "3211234567"
  }
}
```
