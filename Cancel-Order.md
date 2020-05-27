### POST: BASE_URL/cancel_order

Order cancellation is possible anytime before the driver has arrived at the pick-up location. After a client has provided a payment for the order the cancellation will lead to cancellation fee.

### Request Parameters:

Key|Datatype|Description
|:--|:--|:--
order_id|**string** <br> required|Unique ID of the specific order
client_id|**string** <br> required|Your client ID
secret_id|**string**<br> required|Your secret ID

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
     "inserted_id": -1,  
     "details": []  
}
```