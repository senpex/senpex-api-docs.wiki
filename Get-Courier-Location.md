### POST: BASE_URL/get_courier_place

Gets the details of the courier service and the real time location of the courier agent for a particular order.
### Request Parameters:

Key|Datatype|Description
|:--|:--|:--|
order_id|**integer** <br> required|Unique ID of the specific order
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

### Response Parameters:

Key|Datatype|Description
|:--|:--|:--|
code|**string**|It is always 0 when the request is successful
data|**object**|Courier data
pack_status | **string** |[Order Status](https://github.com/senpex/senpex-api-docs/wiki/Dictionary-Definitions#Order-Status)
courier_name |**string**| Name of assigned courier
courier_surname |**string** |Surname of assigned courier
courier_phone_number | **string** |Phone number of assigned courier
last_lng | **string** |The longitude of the courier location
last_lat | **string** |The latitude of the courier location
last_timezone | **string** |Timezone of courier
last_location_date | **string** |The date that courier has been in this location (UTC TIME)
last_seen_date | **string** |The date of last courier APP usage (UTC TIME)


### Sample Response:
```
 {
    "code": "0",
    "data": {
        "pack_status": "40",
        "order_status": "40",
        "courier_name": "Courier",
        "courier_surname": "surname",
        "courier_phone_number": "3523288423",
        "last_lng": "-121.9993708000000000000000",
        "last_lat": "37.354507100000",
        "last_timezone": "-420",
        "last_location_date": "2020-06-04 23:45:47",
        "last_seen_date": "2020-06-04 05:29:04",
        "snpx_emails": "1",
        "snpx_nots": "1",
        "snpx_sms": "0",
        "snpx_instant_not": "1",
        "instant_not_url": ""
    }
}
```