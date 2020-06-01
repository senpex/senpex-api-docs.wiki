Each REST API request results in giving error information:

Code|Error|Meaning
|:----|:----|:---
58|NoCreditCard|You don’t have linked credit card
59|SecretIDNotFound|Secret id not found
60|ClientIDNotFound|Client id not found
61|CompanyIsDisable|This Key is disabled by Snpx administration .Contact us .
62|SecretIsWrong|Secret or Client key is wrong
63|ApiTokenNotFound|This token cannot be found
64|ApiTokenNotYours|This token is not belongs to you
65|ApiTokenPriceExpired|This price is expired
66|ApiThisOrderAlreadyPaid|This order is already paid
67|RouteCountError|Routes count should be between [min] and [max] . You provided [count]
68|ScheduleDateLow|Schedule date cannot be less than current date
69|ApiNotApprovedByAdmin|This API has not been approved by Senpex. Please, contact the Senpex support team.
70|ApiNotApprovedByOwner|You should enable you API on your “API Configuration” panel
71|APIPaymentDetailsNotFound|Your should assign your credit card to be able to use API


### Cancellation Response Error Messages

Code|Error|Meaning
|:----|:----|:---
13|PackNotFound|You don't have access to this order, or it was canceled.
5|NotNumberValueError|order_id should be numeric
38|EmptyValueError|order_id cannot be empty
14|PackIncorrectStatus|You cannot do this operation on this order. Current status Cancelled pack. Acceptable statuses

### Create Quick Order Response Error Messages

Code|Error|Meaning
|:----|:----|:---
-50|Receiver name for 1 cannot be found|DataVarNotFound  
-50|Receiver phone number for 1 cannot be found|DataVarNotFound  
