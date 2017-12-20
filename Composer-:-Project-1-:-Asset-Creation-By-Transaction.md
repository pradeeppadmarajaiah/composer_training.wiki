# Asset Creation By Transaction

There is an option to create an asset using transaction.  Below samples provides you the detailed information in achieving it.

## Model and Transaction File
Two Assets are defined "Order" and "LineItem". Transaction "createLineItem" will create a LineItem and attach it to the order

### Test Flow
* Import the .bna into playground
* Go to Test Tab
   * Create the Order asset 

`{`

  `"$class": "org.acme.model.Order",`

  `"orderId": "Order1"`

`}`
 
   * Submit the transaction "createLineTime" with the below Json

`{`
  `"$class": "org.acme.model.createLineItem",`
  `"lineItem": {`
    `"$class": "org.acme.model.LineItem",`
    `"lineItemId": "LineItem1",`
    `"lineItemDesc": "Reebok Shoe",`
    `"order": "resource:org.acme.model.Order#Order1"`
  `}`
`}`

* Above transaction will create the LineItem and also updates the Order with  line item reference

## Source Code : 
https://github.com/pradeeppadmarajaiah/composer_training/tree/master/Samples/AssetCreationByTransaction
