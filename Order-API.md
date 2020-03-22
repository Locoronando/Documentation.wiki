# Order-API
## General settings
- Endpoint: `localhost:8080/order/`
- order object
```json
{
  "id": 1,
  "customerId": 1,
  "dealerId": 2,
  "shoppingCart": [],
  "status": "OPEN"
}
```
`id`: unique order id,  
`customerId`: customer id,  
`dealerId`: dealer id,  
`shoppingCart`: array of item objects  
`status`: order status defined by `OPEN, ACCEPTED, IN_PROCESS, DELIVERY, DONE, ARCHIVED`

- item object
```json
{
  "productId": 5,
  "amount": 2
}
```
`productId`: product id of reference product (added product)  
`amount`: the amount of products the user wants to order

## Create new order
- POST: `create/{customerId}/{dealerId}`
- Body: ignored
- Response: new order object with a new unique id, empty array of items and status `OPEN`

`customerId`: customer id referring to the customer who orders an item  
`dealerId`: dealer id referring to the dealer who holds the product items the user wants to order

## Add item to order
- PUT: `{orderId}/items/add`
- Body: item object (see general settings)
- Response: equal order object (same id, status, ..) with updated array of items (order includes body item)

`orderId`: unique order id referring to the changed order

## Change status
- PATCH: `{orderId}/status`
- Body:
```json
{
  "status": "IN_PROCESS"
}
```
- Response: equal order object (same id, items, ..) with updated status

`orderId`: unique order id referring to the changed order
`status`: enumeration of possible statuses, see general

## Get orders
### Get order by its id
- GET: `{orderId}`
- Body: ignored
- Response: order object referring to the order id

`orderId`: unique order id referring to the order id

### Get order by customer id
- GET: `customer/{customerId}`
- Body: ignored
- Response: array of order objects from a customer

`customerId`: customer id referring to the customer to lookup for

### Get order by dealer id
- GET: `dealer/{dealerId}`
- Body: ignored
- Response: array of order objects from a dealer

`dealerId`: dealer id referring to the dealer to lookup for
