### POST: BASE_URL/create_quick_order

This service used to create a new single order.
To create a quick order, first send a [POST/get_price](https://github.com/senpex/senpex-api-docs/wiki/Calculate-Price) request. This will return ​"api_token" ​in the response​.​Then, make a POST to the create_quick_order endpoint with ​api_token ​and the following parameters.  

Note: api_token expires in 30 minutes after creating and it can be used for creating one order only.

### Request Parameters:
Key|Datatype|Description
|:-|:--|:-------------------------------------------------------------------------------------------------------|
client_id |**string** required|Your client ID
secret_id|**string** required|Your secret ID
api_token|**string** required|Token received from get_price request
email|**string** required|Email of user (will require for name,surname and phone number if user will not found on system)
name|**string** optional|Name of user (should be provided if user never scheduled a delivery with this system)
surname|**string** optional|Surname of user (should be provided if user never scheduled a delivery with this system)
phone_number|**string** optional|Phone number of user (should be provided if user never scheduled a delivery with this system
routes|**array**|List of routes
routes.route_rec_name|**string** optional|The name of receiver (should be provided if not provided on "get_price" service)
routes.route_rec_phone|**string** optional|The phone number of receiver (should be provided if not provided on "get_price" service)
snpx_user_email|**integer** optional|1 = will send an email with password to user if this email does not exist in the system, 0 = will not send email|
snpx_order_email|**integer** optional|1 = will send email about orders, 0 = will not send email|
snpx_order_not|**integer** optional|1 = will send push notifications to a user if "device_id" will be provided, 0 = will not send notifications|
search_courier|**integer** optional|1 = start searching for a courier just after creating a package, 0 = will not search for courier until "update_order_nots" will not be requested|
tip_amount|**integer** optional|By default it is 0

### Sample Request:  
```
 {  
    "api_token":"h789d5e9b8521a21d0963147a34f9503",  
    "email":"contact@snpx.com",  
     "client_id":"YOUR_CLIENT_ID",  
     "secret_id":"YOUR_SECRET_ID",  
     "routes":[  
        {            
           "rec_name":"Andreas John",
           "rec_phone":"12324243"         
        }
     ]
 }
```
### Sample Request with Optional parameters
```
 { 
    "client_id":"YOUR_CLIENT_ID",   
    "secret_id":"YOUR_SECRET_ID",  
    "api_token":"h789d5e9b8521a21d0963147a34f9503",  
    "email":"contact@snpx.com",  
    "name":"Jack",  
    "surname":"Brown",  
    "phone_number":"1231231234",  
     "routes":[  
        {            
           "rec_name":"Andreas John",
           "rec_phone":"12324243"         
        }
     ],
     "snpx_user_email":1,  
     "snpx_order_email":1,    
     "snpx_order_not":1,   
     "search_courier":1  
 }
```

### Response Parameters:
Key|Datatype|Description
|:-|:--|:-------------------------------------------------------------------------------------------------------|
inserted_id |**integer**| The newly created order id
details | **object**|The details of order

### Sample Response:
```
{  
"code": "0",  
"inserted_id": 12343,  
"details": {  
    "distance": "7.54",  
    "distance_time": "830.00",  
    "send_cat_id": 2,  
    "pack_owner_id": "5405",  
    "inserted_by": "5405",  
    "inserted_date": "2020-05-22 21:04:25",  
    "pack_status": "0",  
    "last_operation_time": "2020-05-22 21:04:25",  
    "send_name": "Laptop",  
    "pack_size_id": "1",  
    "pack_options_id": 1,  
    "pack_weight": 0,  
    "item_value": "200.00",  
    "desc_text": "",  
    "receiver_name": "Peter",  
    "receiver_phone_number": "123983276",  
    "pack_from_lat": "37.378687200000000000",  
    "pack_from_lng": "-121.987255000000000000",  
    "pack_from_text": "1000 Kiely Boulevard, Santa Clara, CA 95051, USA",  
    "pack_to_lat": 37.3872,  
    "pack_to_lng": -122.087406,  
    "pack_to_text": "1101 W El Camino Real, Mountain View, CA 94040, USA",  
    "taken_asap": 1,  
    "taken_time": "2020-05-22 21:04:14",  
    "delivery_type": 0,  
    "delivery_asap": 1,  
    "pack_price_with_ins": "28.95",  
    "pack_price_without_ins": "28.95",  
    "pack_price": 28.95,  
    "insurance_price": "0.00",  
    "is_insurance_payed": "1",  
    "courier_profit": "19.25",  
    "owner_profit": "9.40",  
    "insurance_mode": "1",  
    "insurance_owner_price": "0.00",  
    "bank_fee": "0.30",  
    "tax_fee": "0.00",  
    "stripe_payout_fee": "0.30",  
    "sender_paid": "1",  
    "stripe_id": "ch_STRIPE_TOKEN",  
    "sender_name": "Parker",  
    "sender_cell": "1234567"  
    }  
}
```
