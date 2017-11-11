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
| /reserve | Create a new reserve of a room | POST | [view more...](https://github.com/yoinergomez/dae_hotelz_ionic/wiki/Examples#body-for-reserve)
 |
| . | . | . | . |
