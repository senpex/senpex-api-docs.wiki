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
pack_size_id|integer<br>required	|See all available Package size status list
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
      "taken_asap":1  
      "schedule_date":"06/01/2020 11:55",  
      "promo_code":"",  
      "order_name":"Some box",  
      "email":"user@gmail.com",  
      "show_one_price":1,  
      "routes":[  
         {      
                "route_to_text": "Address of drop off location",  
                "routes.route_desc":"Description of drop off location",  
                "routes.route_rec_name": "Mr. User",  
                "routes.route_rec_phone":"123456789"  
           }  
      ]  

   }                

```
