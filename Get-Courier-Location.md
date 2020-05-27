### POST: BASE_URL/get_courier_place

Gets the details of the courier service and the real time location of the courier agent for a particular order.
### Request Parameters:

Key|Datatype|Description
|:--|:--|:--|
order_id|**string** <br> required|Unique ID of the specific order
client_id|**string** <br> required|Your client ID
secret_id|**string** <br> required|Your secret ID


### Sample Request:
```  
 {    
    "order_id":12343,  
    "client_id":"YOUR_CLIENT_ID",  
    "secret_id":"YOUR_SECRET_ID"  
 }  
```


### Sample Response:
```
 {  
     "code": "0",  
     "data": {  
        "pack_status": "10",  
        "order_status": "10",  
        "courier_name": null,  
        "courier_surname": null,  
        "courier_phone_number": null,  
        "last_lng": null,  
        "last_lat": null,  
        "last_timezone": null,  
        "last_location_date": null,  
        "last_seen_date": null,  
        "snpx_emails": "0",  
        "snpx_nots": "0",  
        "snpx_sms": "0",  
        "snpx_instant_not": "0",  
        "instant_not_url": ""  
     }  
}
```