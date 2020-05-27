### POST: BASE_URL/get_price

This service allows you to obtain a delivery price estimate depending on the size of your package, type of transport you chose and the drop-off address. If taken_asap and schedule_date parameters are provided in request, it returns scheduled delivery price, otherwise it returns urgent delivery price.  
A full list of the parameters and their descriptions is shown below.

### Request Parameters:

Key|Datatype|Description
|:--|:--|:--
client_id|string<br>required|Your client ID
secret_id|string<br>required|Your secret ID
transport_id|integer<br>required|See all available Transport types list 
item_value|integer<br>required|Estimated cost of your package
pack_size_id|integer<br>required	|See all aviilable Package size status list
taken_asap	|integer<br>optional	|If 1 is provided then schedule_date should be provided 
schedule_date	|string<br>optional|	Should be provided on if "taken_asap" = 1
email	|string<br>optional	|Email of user. Will give information about is user registered or not
show_one_price	|integer<br>required|	1 or 0 (1 = only one price , 0 = both prices) : Will show only Scheduled delivery price if schedule_date is provided , otherwise it will show Urgent Delivery price
routes	|array<br>required	|
routes.route_to_text	|string<br>required	|Address of drop-off location
routes.route_desc	|string<br>optional	|Description of drop-off location
routes.route_rec_name|string<br>optional|	The name of receiver on drop off address (can be empty but in Order Creation process should be provided)
routes.route_rec_phone	|string<br>optional	|Lat of current drop off location (can be empty but in Order Creation process should be provided)

### Sample Request:  
```
{  
      "client_id":"YOUR_CLIENT_ID",  
      "secret_id":"YOUR_SECRET_ID",  
      "transport_id":1,  
      "item_value":200,
      "pack_size_id":1,     
      "promo_code":"",
      "order_name":"Some box",
      "schedule_date":"03/18/2019 11:55",
      
      

      "pack_from_text": "Santa Clara, CA, USA",
      "distance": "5.34",
            "distance_time": "625.00",
      "pack_from_lng": -122.4194155,
        "pack_from_lat": 37.7749295,
      

      "routes":[  
         {      
                "route_distance": 6.23,
                "route_distance_time": 853,
                "route_to_text": "2315 Canoas Garden Ave, San Jose, CA 95125, USA",
                "route_to_lat": 37.3291964,
                "route_to_lng": -121.9664467,
                "route_rec_name": "",
                "route_rec_phone": "",
                "route_rec_address": ""
      
         }
      ]
      
   }                

```
