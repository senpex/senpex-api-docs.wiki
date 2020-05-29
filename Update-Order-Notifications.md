### POST: BASE_URL/update_order_nots

From the moment of order creation and until the delivery is done, clients receive the real-time notifications about the delivery status of their orders. Currently our system supports four options for sending notifications:

**Email** - messages delivered to the client’s email box;  
**Push** - a quick pop-up messages received from the client’s app;  
**Sms** - text messages delivered to the client’s cell phone;  
**Delivery Tracking Status** - delivery tracking notifications that can be accessed from the user’s personal account dashboard. Learn more about [Order Status](https://github.com/senpex/senpex-api-docs/wiki/Dictionary-Definitions#Order-Status).     
By default each user receives email and push notifications, but our API allows you to modify notification preferences.   

### Request Parameters:
Key|Datatype|Description
|:--|:--|:--
order_id|**string** required|Unique ID of the specific order
client_id|**string** required|Your client ID
secret_id|**string** required|Your secret ID
snpx_instant_not|**integer** optional|Enables notifications if value="1"<br> Disables notifications if value="0" <br>By default notifications are enabled
snpx_emails|**integer** optional|Emails for orders will be sent if value="1" <br>Emails won't be sent if value="0" <br>By default email notifications are enabled
snpx_nots|**integer** optional|Enables push notifications if value="1" and "device_id" is provided <br> Disables push notifications="0" <br>By default push notifications are enabled
snpx_sms|**integer** optional|Enables sms notifications if value="1" <br>Disables sms notifications if value="0" <br>By default response sms notifications are disabled

### Sample Request:
```
 {    
    "order_id":12343,  
    "client_id":"YOUR_CLIENT_ID",  
    "secret_id":"YOUR_SECRET_ID",  
    "snpx_instant_not":"1",  
    "snpx_emails":"1",  
    "snpx_nots":"1",  
    "snpx_sms":"1"  
 }  
```

### Response Parameters:
Key|Datatype|Description
|:--|:--|:--
code|	**string**|It is always 0 for successful cancellation requests.
inserted_id|**string**| Inserted Id
details|**object**|Notification object
snpx_emails|**integer**|1 =enabled , 0 = disabled
snpx_nots|**integer**|1 =enabled , 0 = disabled
snpx_sms|**integer**|1 =enabled , 0 = disabled
snpx_instant_not|**integer**|1 =enabled , 0 = disabled

### Sample Response:
```
 {  
     "code": "0",  
     "inserted_id": "12343",  
     "details": {  
         "snpx_emails": 1,  
         "snpx_nots": 1,  
         "snpx_sms": 1,  
         "snpx_instant_not": 1  
     }  
 }  
```
