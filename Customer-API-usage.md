Customer controller api

**Customer**

[Customer REST API Postman collection](https://github.com/sanabramov/prototype/blob/master/utils/jmeter/Customer_REST_API.json.postman_collection)

_1. Find Customer_

   * Method - GET
   * URL - [http://localhost:9001/epamcustomer/v1/customers/{customerId}](http://localhost:9001/epamcustomer/v1/customers/{userId})
   * Body -  empty
   * Response Body
```json  
{
  "uid": "some_email@epam.com",
  "name": "Irina Vasilyeva",
  "firstName": "Irina",
  "email": "some_email@epam.com",
  "active": true,
  "createdDt": "06/02/2015 13:12:41",
  "lastName": "Vasilyeva"
}
```
   * HTTP Status Code - 200

_2. Create Customer_

   * Method - POST
   * URL - [http://localhost:9001/epamcustomer/v1/customers](http://localhost:9001/epamcustomer/v1/customers)
   * Body 
```json  
{  
    "firstName":"Irina",
    "lastName":"Vasilyeva",
    "email":"some_email@epam.com"
}
```
   * HTTP Status Code - 200

_3. Update Customer_

   * Method - PUT
   * URL - [http://localhost:9001/epamcustomer/v1/customers](http://localhost:9001/epamcustomer/v1/customers)
   * Body 
```json  
{  
    "uid":"some_email@epam.com",
    "firstName":"Irina",
    "lastName":"Vasilyeva",
    "email":"some_email@epam.com",
    "active": false
}
```
   * HTTP Status Code - 200
 
**Customer address**

_1. Find Customer Addresses_

   * Method - GET
   * URL - [http://localhost:9001/epamcustomer/v1/customers/{customerId}/address](http://localhost:9001/epamcustomer/v1/customers/{userId}/address)
   * Body -  empty
   * Response Body
```json  
    {  
        "pk": 8796191358999,
        "firstName":"Roman",
        "address1":"Kudrashova",
        "address2":"TODO",
        "phone":"09978965425",
        "town":"Kyiv",
        "postalCode":"01001",
        "region":null,
        "country":"Ukraine",
        "billingAddress":false,
        "deliveryAddress":true,
        "lastName":"Kovalenko",
        "primaryDeliveryAddress":false,
        "primaryBillingAddress":false
    }
```
   * HTTP Status Code - 201

_2. Create customer address_
   * Method - POST
   * URL - [http://localhost:9001/epamcustomer/v1/customers/{customerId}/address](http://localhost:9001/epamcustomer/v1/customers/{userId}/address)
   * Body
```json  
    {  
        "firstName":"Roman",
        "address1":"Kudrashova",
        "address2":"TODO",
        "phone":"09978965425",
        "town":"Kyiv",
        "postalCode":"01001",
        "region":null,
        "country":"Ukraine",
        "billingAddress":false,
        "deliveryAddress":true,
        "lastName":"Kovalenko",
        "primaryDeliveryAddress":false,
        "primaryBillingAddress":false
    }
```
_3. Update customer address_

   * Method - PUT
   * URL - [http://localhost:9001/epamcustomer/v1/customers/{customerId}/address](http://localhost:9001/epamcustomer/v1/customers/{userId}/address)
   * Body
```json  
    {  
        "pk": 8796191358999,
        "firstName":"Roman",
        "address1":"Kudrashova",
        "address2":"TODO",
        "phone":"09978965425",
        "town":"Kyiv",
        "postalCode":"01001",
        "region":null,
        "country":"Ukraine",
        "billingAddress":false,
        "deliveryAddress":true,
        "lastName":"Kovalenko",
        "primaryDeliveryAddress":false,
        "primaryBillingAddress":false
    }
```