### POST: BASE_URL/get_order_details

Allows to get the details about specific, previously created order by providing order_id

### Request Parameters:

Key|Datatype|Description
|:--|:--|:--|
order_id|**integer** required|Unique ID of the specific order
client_id|**string** required|Your client ID
secret_id|**string** required|Your secret ID
include_images|**integer** optional|Return images if value="1" Do not return images if value="0" By default response doesn't contain images|
include_history|**integer** optional|Return history if value="1" Do not return history if value="0" By default response doesn't contain history
include_routes|**integer** optional|Include routes if value="1" Do not return routes if value="0" By default response doesn't 


### Sample Request:  
```                                                   
{    
    "client_id":"YOUR_CLIENT_ID",  
    "secret_id":"YOUR_SECRET_ID",  
    "order_id":12343,  
    "include_images":"1",  
    "include_history":"1",  
    "include_routes":"1"  
}  
```

### Response Parameters: 

Key|Description
|:--|:--|
code| It is always 0 for successful retrieve response
data|Order data
id |The order id
order_name| The name of order
pack_size_id | Size of package
pack_transport_id | Selected transport id
pack_from_lat |Latitude of pick-up address
pack_from_lng |Longitude of pick-up address
pack_from_text | The pick-up address
taken_asap |1 is for Urgent deliver, 0 for Scheduled delivery
schedule_date |  Scheduled date of Order
distance_miles |Distance between pick-up and drop_off address
distance_time_seconds | Time in seconds between pick-up and drop_off address
pack_map_img |The link to google map image
pack_price | The price of the order
rest_api_vers | Version of API that created order
route_count | The count of drop-off addresses
last_pack_to_lat | Latitude of last drop-off address
last_pack_to_lng | Longitude of last drop-off address
last_pack_to_text | The address of last drop_off location
last_receiver_name | The name of receiver on last last drop-off address
last_receiver_phone_number | The phone number of receiver on last drop-off address
conn_client_name | The [Order Creation Source](https://github.com/senpex/senpex-api-docs/wiki/Dictionary-Definitions)
pack_status | The [Order Status](https://github.com/senpex/senpex-api-docs/wiki/Dictionary-Definitions) ID 
order_status_text | The Order Status text
courier_name | The name of courier if already assigned
courier_surname | The surname of courier if already assigned
courier_cell | The phone number of courier if already assigned
sender_surname | The surname of order owner
sender_cell | The phone number of order owner
sender_email | The email of order owner
sender_user_id | The ID of order owner
status_sender| The Order Status text
order_images| List of order images
order_images.pack_img | The link to original image uploaded by sender / courier
order_images.inserted_date | The datetime when image was uploaded
order_images.img_type | 1 = uploaded by sender , 2 uploaded by courier
order_images.pack_img_status | The status of order on which image has been uploaded
history|List of operations on that order
history.operation_name | The name of operation
history.operation_date | The datetime of operation
history.pack_status | The status of order
routes| List of routes 
routes.route_to_text | The address of drop-off address
routes.route_to_lat | The Latitude of drop-off address
routes.route_to_lng | The Longitude of drop-off address
routes.route_status | The [Route Status](https://github.com/senpex/senpex-api-docs/wiki/Dictionary-Definitions)
routes.route_delivery_date | Datetime when the order was delivered
rec_phone| Receivers phone number
rec_name| Receivers name
route_delivery_date|Receivers order receipt date
route_distance|Route distance
route_distance_time|Route time to reach from pick-up to this drop-off  

If "include_images", "include_history" and "include_routes" are not provided in the request, the response will not have "order_images", "history" and "routes"


### Sample Response:
```
{
    "code": "0",
    "data": [
        {
            "id": "36199",
            "order_name": "Laptop",
            "pack_size_id": "1",
            "pack_transport_id": "0",
            "pack_from_lat": "37.7749295000000000000000",
            "pack_from_lng": "-122.4194155000000000000000",
            "pack_from_text": "San Francisco, CA, USA",
            "taken_asap": "1",
            "schedule_date": "2020-05-23 00:39:49",
            "distance_miles": "46.05",
            "distance_time_seconds": "3071.00",
            "pack_map_img": null,
            "pack_price": "90.00",
            "rest_api_vers": "1",
            "route_count": "1",
            "last_pack_to_lat": "37.3291315000000000000000",
            "last_pack_to_lng": "-121.9667184000000000000000",
            "last_pack_to_text": "000 Saratoga Ave, Santa Clara, CA 90000, USA",
            "last_receiver_name": "Andreas John",
            "last_receiver_phone_number": "12324243",
            "conn_client_name": "REST API",
            "pack_status": "10",
            "order_status_text": "Paid order",
            "courier_name": null,
            "courier_surname": null,
            "courier_cell": null,
            "sender_name": "Jacky",
            "sender_surname": "Chan",
            "sender_cell": "1111111111",
            "sender_email": "jacky@gmail.com",
            "sender_user_id": "5434",
            "status_sender": "Paid order",
            "item_value": "200.00",
            "pack_mailing_status": "1",
            "snpx_emails": "1",
            "snpx_nots": "1",
            "snpx_sms": "0",
            "snpx_instant_not": "1",
            "instant_not_url": "",
            "company_metadata": null,
            "order_images": [],
            "history": [
                {
                    "operation_name": "Package paid",
                    "operation_date": "2020-05-23 00:42:39",
                    "pack_status": "10"
                }
            ],
            "pack_bidders": [],
            "routes": [
                {
                    "route_to_text": "000 Saratoga Ave, Santa Clara, CA 90000, USA",
                    "route_to_lat": "37.3291315000000000000000",
                    "route_to_lng": "-121.9667184000000000000000",
                    "route_status": "0",
                    "rec_phone": "12324243",
                    "rec_name": "Andreas John",
                    "route_delivery_date": null,
                    "route_distance": "46.05",
                    "route_distance_time": "3071.00"
                }
            ]
        }
    ]
}  
```