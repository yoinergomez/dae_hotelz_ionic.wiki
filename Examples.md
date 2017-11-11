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