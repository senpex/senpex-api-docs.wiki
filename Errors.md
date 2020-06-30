Each REST API request results in giving error information:

Code|Error|Meaning
|:----|:----|:---
28|StripeError|Unable to perform operation. Message: This value must be greater than or equal to 1.
38|EmptyValueError|(parameter) cannot be empty, eg: order name cannot be empty
35|MileError| Maximum 300 miles accepted
58|NoCreditCard|You don’t have linked credit card
59|SecretIDNotFound|Secret id not found
60|ClientIDNotFound|Client id not found
61|CompanyIsDisable|This Key is disabled by Snpx administration .Contact us .
62|SecretIsWrong|Secret or Client key is wrong
63|ApiTokenNotFound|This token cannot be found
64|ApiTokenNotYours|This token is not belongs to you
65|ApiTokenPriceExpired|This price is expired
66|ApiThisOrderAlreadyPaid|This order is already paid
67|RouteCountError|Routes count should be between 1 and 5. You provided 0
68|ScheduleDateLow|Schedule date cannot be less than current date
69|ApiNotApprovedByAdmin|This API has not been approved by Senpex. Please, contact the Senpex support team.
70|ApiNotApprovedByOwner|You should enable you API on your “API Configuration” panel
71|APIPaymentDetailsNotFound|Your should assign your credit card to be able to use API
73|WrongEmailFormat|Please enter email in correct format
13|PackNotFound|You don't have access to this order, or it was canceled.
5|NotNumberValueError|order_id should be numeric
14|PackIncorrectStatus|You cannot do this operation on this order. Current status Cancelled pack. Acceptable statuses
-50|DataVarNotFound|Receiver name for 1 cannot be found
-50|DataVarNotFound|Receiver phone number for 1 cannot be found
-5279|RoutesNotArray|The list of routes should be provided in array
-1081|NotCorrespondingTransportForSize| Not corresponding transport_id for current pack_size. Allowed transports(1)
-1282|DataNotJson| Request body is not in JSON format
-1126|WrongOrderName|alphabetical and numerical symbols accepted
-3250|OrderNotExists|Order ID is not exist
-23123|PriceNotFound|Price information not found
-10000|GoogleAPICannotFindAddress|Google API cannot find required address
