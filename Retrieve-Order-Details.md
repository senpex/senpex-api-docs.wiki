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

Key|Datatype|Description
|:--|:--|:--|
code| **string**|It is always 0 for successful retrieve response
data|object|Order data
id | **string**| The order id
order_name | **string**| The name of order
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
conn_client_name |**string**| [Order Creation Source](https://github.com/senpex/senpex-api-docs/wiki/Dictionary-Definitions#Order-Creation-Source)
pack_status | **string**|[Order Status](https://github.com/senpex/senpex-api-docs/wiki/Dictionary-Definitions#Order-Status)
order_status_text |**string**| The Order Status text
courier_name |**string**| The name of courier if already assigned
courier_surname |**string**| The surname of courier if already assigned
courier_cell |**string**| The phone number of courier if already assigned
sender_surname |**string**| The surname of order owner
sender_cell |**string**| The phone number of order owner
sender_email |**string**| The email of order owner
sender_user_id |**string**| The ID of order owner
status_sender|**string**| The Order Status text
order_images|**array**| List of order images
order_images.pack_img |**string**| The link to original image uploaded by sender / courier
order_images.inserted_date |**string**| The datetime when image was uploaded
order_images.img_type | **string**|1 = uploaded by sender , 2 uploaded by courier
order_images.pack_img_status |**string**| The status of order on which image has been uploaded
history|**array**|List of operations on that order
history.operation_name |**string**| The name of operation
history.operation_date |**string**| The datetime of operation
history.pack_status |**string**|[Order Status](https://github.com/senpex/senpex-api-docs/wiki/Dictionary-Definitions#Order-Status)
routes|**array**| List of routes 
routes.route_to_text |**string**| The address of drop-off address
routes.route_to_lat | **string**| The Latitude of drop-off address
routes.route_to_lng |**string**| The Longitude of drop-off address
routes.route_status |**string**|[Route Status](https://github.com/senpex/senpex-api-docs/wiki/Dictionary-Definitions#Route-Status)
routes.route_delivery_date | **string**| Datetime when the order was delivered
rec_phone| **string**| Receivers phone number
rec_name| **string**|Receivers name
route_delivery_date|**string**|Receivers order receipt date
route_distance|**string**|Route distance
route_distance_time|**string**|Route time to reach from pick-up to this drop-off  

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
            "order_images": [  
                   {  
                    "id": "64994",  
                    "pack_id": "36232",  
                    "user_id": "5405",  
                    "pack_img": "89C0B14C-FE13-48F0-9610-0BBB8AE2CCB32020052801430.png",  
                    "inserted_date": "2020-05-28 01:43:25",  
                    "img_type": "1",  
                    "is_default": "0",  
                    "pack_img_status": "0",  
                    "route_id": null  
                    }   
                   ],  
            "history": [
                {
                    "operation_name": "Package paid",
                    "operation_date": "2020-05-23 00:42:39",
                    "pack_status": "10"
                }
            ],
            "pack_bidders": [
                        {
                           "pack_id": "36232",  
                           "bidder_id": "5333",  
                           "bid_date": "2020-05-28 01:41:37",  
                           "accept_status": "10",  
                           "accepted_date": "2020-05-28 01:41:37",  
                           "bid_text": "",  
                           "reason_type": null,  
                           "reason_id": null,  
                           "reason_text": null,  
                           "courier_name": "Jacky",
                           "courier_surname": "Spence",
                           "courier_cell": "1234567896",
                           "courier_email": "couriermail@gmail.com",
                           "accept_status_text": "Accepted",
                           "reason_template_text": null
                        }
                      ],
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