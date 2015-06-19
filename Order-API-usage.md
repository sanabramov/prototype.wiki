Order controller api

**Order**

[OrderREST API Postman collection](https://github.com/sanabramov/prototype/blob/master/utils/jmeter/Order_REST_API.json.postman_collection)

_1. Find Order_

   * Method - GET
   * URL - [http://localhost:9001/epamorder/orders/{orderCode}](http://localhost:9001/epamorder/orders/{orderCode})
   * Request Body -  empty
   * Response Body
```json  
{
  "code": "00000001",
  "currency": {
    "isoCode": "EUR",
    "symbol": "€",
    "displayName": "Euro"
  },
  "createdDate": "Jun 16 - 11:44 AM",
  "deliveryAddressId": "8796093054999",
  "deliveryStatus": "SHIPPED",
  "orderStatus": "PAYMENT_AUTHORIZED",
  "epamPaymentInfoData": {
    "type": null,
    "cardOwner": null,
    "accountNumber": null,
    "expirationDate": null,
    "authorizationNumber": null
  },
  "totalPrice": "0.0",
  "isFraudulent": false,
  "isPotentiallyFraudulent": false,
  "displayOrderStatus": "Payment Authorized",
  "store": null,
  "salesApplication": "Web"
}
```
   * HTTP Status Code - 200

_2. Find Order by Criteria_

   * Method - POST
   * URL - [http://localhost:9001/epamorder/orders](http://localhost:9001/epamorder/orders)
   * Request Body 
```json  
{  
        "orderCode": "00000001",
        "firstName":"Roman",
        "lastName":null,
        "email":null,
        "phone":null,
        "town":null,
        "region":null,
        "postalCode":"01001"
    }
```
   * Response Body 
```json  
[
  {
    "code": "00000001",
    "currency": {
      "isoCode": "EUR",
      "symbol": "€",
      "displayName": "Euro"
    },
    "createdDate": "Jun 16 - 11:44 AM",
    "deliveryAddressId": "8796093054999",
    "deliveryStatus": "SHIPPED",
    "orderStatus": "PAYMENT_AUTHORIZED",
    "epamPaymentInfoData": {
      "type": null,
      "cardOwner": null,
      "accountNumber": null,
      "expirationDate": null,
      "authorizationNumber": null
    },
    "totalPrice": "0.0",
    "isFraudulent": false,
    "isPotentiallyFraudulent": false,
    "displayOrderStatus": "Payment Authorized",
    "store": null,
    "salesApplication": "Web"
  }
]
```
   * HTTP Status Code - 200