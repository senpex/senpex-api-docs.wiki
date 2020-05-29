### POST: BASE_URL/get_order_list

This request returns list of all previously created orders.

### Request Parameters:
Key|Datatype|Description
|:--|:--|:--|
client_id|**string** required|Your client ID
secret_id|**string** required|Your secret ID
search_array|**array** optional| Filter order list based on order_id(p.id),order_name(send_name) or pickup address (pack_from_text)
start|**integer** optional|Returns the first 50 list of Orders from the number mentioned here

### Sample Request:                                                    
```
 {  
 "client_id":"YOUR_CLIENT_ID",  
 "secret_id":"YOUR_SECRET_ID",    
 "start":2,  
 "search_array":  
           [
             {"name":"p.id","type":"equal","value":"12343"},  
             {"name":"send_name","type":"equal","value":"Some box"},    
             {"name":"pack_from_text","type":"equal","value":"Mountain View, CA 94040, USA"} 
           ]  
 }  
```


### Response Parameters:
Key|Datatype|Description
|:--|:--|:--|
code|**string**| It is always 0 for successful retrieve response
data|**array**|List of all orders
id |**string**| The order id
order_name| **string**|The name of order
sender_name |**string**| The name of order owner
pack_size_id |**string**| Size of package
pack_transport_id |**string**| Selected transport id
pack_from_lat |**string**|Latitude of pick-up address
pack_from_lng |**string**|Longitude of pick-up address
pack_from_text |**string**| The pick-up address
taken_asap |**string**|1 is for Urgent deliver, 0 for Scheduled delivery
schedule_date |**string**|  Scheduled date of Order
distance_miles |**string**|Distance between pick-up and drop_off address
distance_time_seconds |**string**| Time in seconds between pick-up and drop_off address
pack_map_img |**string**|The link to google map image
pack_price |**string**| The price of the order
rest_api_vers |**string**| Version of API that created order
route_count |**string**| The count of drop-off addresses
last_pack_to_lat |**string**| Latitude of last drop-off address
last_pack_to_lng |**string**| Longitude of last drop-off address
last_pack_to_text |**string**| The address of last drop_off location
last_receiver_name |**string**| The name of receiver on last last drop-off address
last_receiver_phone_number |**string**| The phone number of receiver on last drop-off address
conn_client_name |**string**|[Order Creation Source](https://github.com/senpex/senpex-api-docs/wiki/Dictionary-Definitions#Order-Creation-Source)
pack_status |**string**|[Order Status](https://github.com/senpex/senpex-api-docs/wiki/Dictionary-Definitions#Order-Status)
order_status_text |**string**| The Order Status text
courier_name |**string**| The name of courier if already assigned
courier_surname |**string**| The surname of courier if already assigned
courier_cell |**string**| The phone number of courier if already assigned
sender_surname |**string**| The surname of order owner
sender_cell |**string**| The phone number of order owner
sender_email |**string**| The email of order owner
sender_user_id |**string**| The ID of order owner
status_sender|**string**| The Order Status text

### Sample Response:
```
 {  
     "code": "0",  
     "data": [  
         {  
             "id": "12343",  
             "order_name": "Laptop Delivery",  
             "send_name": "Laptop Delivery",  
             "pack_size_id": "1",  
             "pack_transport_id": "0",  
             "pack_from_lat": "37.3786872000000000000000",  
             "pack_from_lng": "-121.9872550000000000000000",  
             "pack_from_text": "1000 Kiely Boulevard, Santa Clara, CA 95051, USA",  
             "taken_asap": "1",  
             "schedule_date": "2020-05-22 21:04:14",  
             "distance_miles": "7.54",  
             "distance_time_seconds": "830.00",  
             "pack_map_img": null,  
             "pack_price": "28.95",  
             "rest_api_vers": "1",  
             "route_count": "1",  
             "last_pack_to_lat": "37.3872000000000000000000",  
             "last_pack_to_lng": "-122.0874060000000000000000",  
             "last_pack_to_text": "1101 W El Camino Real, Mountain View, CA 94040, USA",  
             "last_receiver_name": "Parker",  
             "last_receiver_phone_number": "123983276",  
             "conn_client_name": "REST API",  
             "pack_status": "10",  
             "order_status_text": "Paid order",  
             "courier_name": “Patrick”,  
             "courier_surname": “Lowers”, 
             "courier_cell": “123452”,  
             "pack_owner_name": "Harry",  
             "pack_owner_surname": "Potter",  
             "pack_owner_cell": "1234557",  
             "pack_owner_email": "contact@snpx.com",  
             "sender_user_id": "5405",  
             "status_sender": "Paid order",  
             "item_value": "200.00",  
             "pack_size_text": "Small (1-25 Lbs)",  
             "shedule_type": "1",  
             "pack_mailing_status": "1",  
             "snpx_emails": "1",  
             "snpx_nots": "1",  
             "snpx_sms": "0",  
             "snpx_instant_not": "1",  
             "company_metadata": null,  
             "accepted_courier_id": null,  
             "desc_text": "",  
             "distance": "7.54",  
             "distance_time": "830.00"  
         },  
         {  
             "id": "12342",  
             "order_name": "Some box",  
             "send_name": "Some box",    
             "pack_size_id": "1",  
             "pack_transport_id": "0",  
             "pack_from_lat": "37.3786872000000000000000",  
             "pack_from_lng": "-121.9872550000000000000000",  
             "pack_from_text": "400 Oakmead Pkwy, Sunnyvale, CA 94085, USA",  
             "taken_asap": "1",  
             "schedule_date": "2020-05-21 23:48:16",  
             "distance_miles": "7.54",  
             "distance_time_seconds": "830.00",  
             "pack_map_img": null,  
             "pack_price": "28.95",  
             "rest_api_vers": "1",  
             "route_count": "1",  
             "last_pack_to_lat": "37.3872000000000000000000",  
             "last_pack_to_lng": "-122.0874060000000000000000",  
             "last_pack_to_text": "1101 W El Camino Real, Mountain View, CA 94040, USA",  
             "last_receiver_name": "Mark",  
             "last_receiver_phone_number": "123983638",  
             "conn_client_name": "REST API",  
             "pack_status": "10",  
             "order_status_text": "Paid order",  
             "courier_name": “Jeremy”,  
             "courier_surname": “Shone”,  
             "courier_cell": null,  
             "pack_owner_name": "Layla",  
             "pack_owner_surname": "Morison",  
             "pack_owner_cell": "1234567",  
             "pack_owner_email": "contact@snpx.com",  
             "sender_user_id": "5405",  
             "status_sender": "Paid order",  
             "item_value": "200.00",  
             "pack_size_text": "Small (1-25 Lbs)",  
             "shedule_type": "1",  
             "pack_mailing_status": "1",  
             "snpx_emails": "0",-  
             "snpx_nots": "0",  
             "snpx_sms": "0",  
             "snpx_instant_not": "0",  
             "company_metadata": null,  
             "accepted_courier_id": null,  
             "desc_text": "",  
             "distance": "7.54",  
             "distance_time": "830+.00"  
         }  
     ]  
 }  
```