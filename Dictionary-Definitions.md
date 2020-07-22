Different types of Dictionaries used in the API are as follows
* [Transport Types](#Available-Transport-Types)
* [Package size types](#Package-size-types)
* [Order Status](#Order-Status)
* [Route Status](#Route-Status)
* [Courier package cancellation reasons](#Courier-package-cancellation-reasons)
* [Order Sender report status](#Order-Sender-report-status)
* [Order schedule status](#Order-schedule-status)
* [Order creation source](#Order-creation-source)
* [Courier work status](#Courier-work-status)
* [INSTANT SNPX notification status](#INSTANT-SNPX-notification-status)

### Available Transport Types
API supports five different types of transportation vehicle for delivering orders depending on the size of the order.

|ID| Transport Type |	Definition    |                                                                                    
|:--| :-------------  |:--------------------------------------------------------------------------------------------    |
|0 |	Any vehicles|	Set type as Any Vehicle, for Medium to Extra Large transports.
|1 |	Car	    |Set type as Car, if the estimated total weight of the order is small to Extra large that can be accommodated easily.|
|3 |	Pickup Truck|	Set type as Pickup Truck, for light duty transports.|
|8 |	Mini Van    |	Set type as Mini Van, for Medium to Extra Large transports.|
|9 |	Large Van   | 	Set type as Large Van, for Extra Large weight.|

For example, the vehicle can be chosen based on the weight of the order. 

|Weight|   Vehicle Type|                                                                                                            
|:--| :-------------  |
Small (1-25 lbs)\ Catering|	Car
Medium (26 – 50 lbs)	|Car, Pickup Truck, Mini Van, Any Vehicles
Large (51 – 70 lbs)	|Car, Pickup Truck, Mini Van, Any Vehicles
Extra Large (More than 70)	|Car, Pickup Truck, Mini Van, Large Van, Any Vehicles

### Package size types
API allows choosing the package size when placing order. The price is calculated based on the package size. Following are the types of package sizes available.

|ID|	Size|	Definition|
|:--| :-------------  |---|
1	|Small (1-25 lbs)	|Small size boxes, envelopes, devices, and other items between 0 - 25 lbs.
2	|Medium (26 – 50 lbs)	|Boxes, devices, equipment, and other items between 26 - 50 lbs.
3	|Large (51 – 70 lbs)	|Large size boxes, devices, equipment, and other items between 51 - 70 lbs (Not require lifting equipment)
4	|Extra Large (More than 70)	|Boxes, devices, equipment, and other items between 70 - 150 Lb
5	|Catering	|Catering - Food Delivery from your favorite restaurants & markets.


### Order Status
API provides different status for the Order that is placed.

|ID|	Status|	Definition|
|:--| :-------------  |---|
0|	Draft Order|	Order has not been placed yet, but is saved as a draft .
5|	Waiting for pay|	Order is placed and is awaiting payment.
7|	Scheduled order|	Order is scheduled for a future date and time.
8|	Repeated order|	Order is a Repetitive Order.
10|	Paid order|	Order payment is done
20|	Courier selected|	Courier service is selected for the order
25|	Arrived to pickup location|	Courier arrived to pickup location
30|	Item in transit|	Package is in transit for delivery
40|	Item is delivered|	Package is delivered
50|	Item not given|	Package is not delivered
90|	Reported order|	Order is reported for some incident
100|	Cancelled order|	Order is cancelled by customer
200|	Cancelled by admin|	Order is cancelled by admin


### Route Status
Route status for any order will be “0” if the order is not yet taken by the courier.

|ID|	Status|	Definition
|:--| :-------------  |---|
0|	Order not taken|	Order not taken by the courier
30|	Order is taken| 	Order is taken by the courier
40|	Order is delivered|	Order is delivered


### Courier package cancellation reasons
A courier can be cancelled anytime. This list shows the available reason for cancellation. 

ID|	Reason|	Definition|
|:--| :-------------  |---|
1|	Personal Problems|	Courier cancelled due to personal problems.
2|	Car Problems|	Courier cancelled due to car problems.
3|	Other issues|	Courier cancelled due to other issues.

### Order Sender report status
Order Sender can report following types of status on the order. 

ID|	Status|	Definition|
|:--| :-------------  |---|
1|	Order was stolen|	Sender reports that the order was stolen.
4|	Delivered late|	Sender reports that the order was delivered late.
5|	Other|	Sender can mention any reason.



### Order schedule status
Order schedule status can be of type urgent or scheduled

ID|	Status|	Definition|
|:--| :-------------  |---|
0|	Scheduled|	Order is scheduled for a future date and time.
1|	Urgent|	Order is to be delivered immediately.


### Order creation source
Order can be placed using any of the following options.
•	Senpex website  
•	Senpex Admin panel  
•	Senpex Rest Api  
•	Senpex application on IOS device  
•	Senpex application on Android device  
The status for the same are as follows  

ID|	Status|	Definition
|:--| :-------------  |---|
-400|	Website|	Senpex Website
-300|	Admin Panel|	Senpex Admin panel
-200|	Rest API|	Senpex Rest API
-500|	IOS|	Senpex application on IOS device
-600|	Android|	Senpex application on Android device



### Courier work status
Courier service or agents can have the following work status

ID|	Status|	Definition
|:--| :-------------  |---|
1	|Online	|Courier is available online
2	|Offline|	Courier is offline
3	|Busy|	Courier is busy right now



### INSTANT SNPX notification status
Instant SNPX notification gives all event updates on the order. The different status available are as follows.


ID|	Status|	Definition
|:--| :-------------  |---|
0	|Scheduled|	Order is scheduled.
2	|Order not found|	Order details not found
3	|URL not in valid format|	API url is not in valid format
4	|Failed to request (awaiting next)|	Instant Notification failed to send the request
5	|Failed and stopped|	Instant Notification failed and stopped
10	|Successfully finished|	Request successfully finished
-1	|Event thrown|	Request throws an error













