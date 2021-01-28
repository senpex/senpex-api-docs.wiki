### POST: BASE_URL/get_price

This service allows you to obtain a delivery price estimate depending on the size of your package, type of transport you chose and the drop-off address. If taken_asap and schedule_date parameters are provided in request, it returns scheduled delivery price, otherwise it returns urgent delivery price.  
A full list of the parameters and their descriptions is shown below.

### Request Parameters:

Key|Datatype|Description
|:--|:--|:--
client_id|**string**<br>required|Your client ID
secret_id|**string**<br>required|Your secret ID
order_name|**string**<br>required|Order name
pack_from_text|**string**<br>required| Address of pick-up location
transport_id|**integer**<br>required|See all available [Transport types](https://github.com/senpex/senpex-api-docs/wiki/Dictionary-Definitions#Available-Transport-Types)
item_value|**integer**<br>required|Estimated cost of your package
pack_size_id|**integer**<br>required|See all available [Package size types](https://github.com/senpex/senpex-api-docs/wiki/Dictionary-Definitions#Package-size-types)
taken_asap	|**integer**<br>optional|If package has to be delivered urgently, value should be 1 else it is considered as a scheduled delivery and "schedule_date" parameter should also be provided 
schedule_date	|**string**<br>optional|Should be provided in UTC format, if "taken_asap" = 0
email	|**string**<br>optional	|Email which is used at registration in Senpex API Dashboard.
show_one_price	|**integer**<br>optional|1 or 0 (1 = only one price , 0 = both prices), Will show only Scheduled delivery price if schedule_date is provided , otherwise it will show Urgent Delivery price
promo_code|**string** <br> optional| Promo code if available
route_desc|**string**<br>required|Usually this field used to pass "apartment number", but also additional notes from customer  
rec_name"|**string**<br>required|Harvey Epshtein  
rec_phone"|**integer**<br>required|6501231234 
routes	|**array**<br>required	|
routes.route_to_text|**string**<br>required|Address of drop-off location
routes.route_desc|**string**<br>optional|Description of drop-off location
routes.rec_name|**string**<br>optional|The name of Receiver at the drop-off address (can be empty, but in Order Creation process it is required.)
routes.rec_phone	|**string**<br>optional	|Receiver phone number(can be empty but in Order Creation process it is required.)

### Sample Request:  
```
{  
      "client_id":"YOUR_CLIENT_ID",
      "secret_id":"YOUR_SECRET_ID",
      "order_name":"My Order",  
      "pack_from_text": "Santa Clara, CA, USA",  
      "transport_id":1,  
      "item_value":200,  
      "pack_size_id":1,     
      "taken_asap":0,    
      "schedule_date":"06/01/2020 11:55",       
      "email":"user@gmail.com",  
      "show_one_price":1,  
      "routes":[  
         {      
                "route_to_text": "San Jose, CA, USA",  
                "route_desc":"Description of drop off location",  
                "rec_name": "John Albert",  
                "rec_phone":"1650000000"  
           }  
      ]  

   }                

```
### Response Parameters:

Key|Datatype|Description
|:--|:--|:--
code|**string**|It is 0 for successful request execution
is_user_registered|**boolean**| Returns true for a registered user
diff_in_minutes|**integer**| Difference in minutes
api_token |**string**| This token will be used for making payment in create_quick_order service
order_price |**float**| Calculated order amount for given parameters
original_order_price | **string**|Calculated order amount without discount
tariff_name |**string**| The name of Tariff plan
order_discount | **float**|Discount amount that has been used for promo code
tariff_id|**string**|Id of the tariff plan
promo_code_info|**string**|Promotion code if applied
company_id|**string**| Id of company
tariff_duration_mins |**string**| The maximum time (in minutes) for using this tariff plan .
distance_miles|**float**| The distance in mile from the pick-up to drop-off
distance_time_seconds|**float**| Time in seconds for covering the distance
schedule_date|**string**| Date of the scheduled delivery
item_value|**string**|Estimated cost of your package  
pack_size_id|**string**|See all available [Package size types](https://github.com/senpex/senpex-api-docs/wiki/Dictionary-Definitions#Package-size-types)
transport_id|**string**|See all available [Transport types](https://github.com/senpex/senpex-api-docs/wiki/Dictionary-Definitions#Available-Transport-Types)
pack_from_lat|**float**|The latitude of the pick-up location
pack_from_lng|**float**|The longitude of the pick-up location
routes|**string**| Route details in string format
routes_json|**string**|Route details in json format
routes.route_to_text |**string**| The address of drop-off address
routes.route_desc|**string**| The route description, if it was passed in the request
routes.route_rec_name|**string**| The receiver name, if it was passed in the request
routes.route_rec_phone	|**string**| The receiver phone, if it was passed in the request
routes.route_to_lat | **float**| The Latitude of drop-off address
routes.route_to_lng |**float**| The Longitude of drop-off address
route_distance|**float**| The distance of that route from pick-up to drop-off location
route_distance_time|**float**| The time to cover the distance of the route from pick-up to drop-off location
tariff_duration_hours|**float**|Total hours for the delivery 
tariff_duration_days|**integer**| Total days for the delivery
expire_mins |**integer**|The expiry time of the api token (in minutes) .


### Sample Response
```
{
    "code": "0",
    "inserted_id": -1,
    "is_user_registered": false,
    "diff_in_minutes": 6808.7,
    "details": [
        {
            "api_token": "7b57052f7d1e022978cc5fec43deb922",
            "order_price": 21.71,
            "original_order_price": "21.71",
            "tariff_name": "Scheduled delivery",
            "tariff_desc": "Scheduled delivery",
            "order_discount": null,
            "tariff_id": "2",
            "promo_code_info": null,
            "company_id": "50015",
            "tariff_duration_mins": "50000000",
            "distance_miles": 7.49,
            "distance_time_seconds": 1021,
            "schedule_date": "2020-06-01 11:55:00",
            "item_value": "200",
            "pack_size_id": "1",
            "transport_id": "1",
            "pack_from_lat": 37.3541079,
            "pack_from_lng": -121.9552356,
            "pack_from_text": "Santa Clara, CA, USA",
            "order_name": "My Order",
            "order_desc": "",
            "routes": "[{\"route_to_text\":\"San Jose, CA, USA\",\"routes.route_desc\":\"Description of drop off location\",\"routes.route_rec_name\":\"John Albert\",\"routes.route_rec_phone\":\"1650000000\",\"route_to_lat\":37.3382082,\"route_to_lng\":-121.8863286,\"route_distance\":7.49,\"route_distance_time\":1021}]",
            "token_hash": "bcef25eefe1a3636ba3fc544c937dfd4",
            "routes_json": [
                {
                    "route_to_text": "San Jose, CA, USA",
                    "route_desc": "Description of drop off location",
                    "route_rec_name": "John Albert",
                    "route_rec_phone": "1650000000",
                    "route_to_lat": 37.3382082,
                    "route_to_lng": -121.8863286,
                    "route_distance": 7.49,
                    "route_distance_time": 1021
                }
            ],
            "tariff_duration_hours": 833333,
            "tariff_duration_days": 34722,
            "expire_mins": 60
        }
    ]
}
```


