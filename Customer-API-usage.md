Customer controller api

**Customer**
 - todo
 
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