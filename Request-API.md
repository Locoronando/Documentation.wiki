# Request-API
## General settings
- Socket-URL: `ws://localhost:8080/socket-registry`
- Every operation (excluding `Register`) requires an established socket connection.
- A user can be `customer` or `dealer`.
- Responses will be sent to `/user/queue/message/{chat / all / new}` depending on the purpose.

## Register
The client has to register the `user` one time.
After connecting to the socket server, send the following message to `/register`.

```json
{ 	
  "participant": "DEALER", 
  "id": 1337 
}
 ```

`participant` has to be `CUSTOMER` or `DEALER`.
`id` is the identifier of the registered user.

Now the client mapped the `user` to the current `sessionId` for further responses.

## Sending a message
To send a `message` from `user` to `user`with a different `participant` you need to send it via `/send/{targetId}`
where the `targetId` is the ID of the partner to chat with. The indication for the `type` is already handled in the client. 

A message object looks like the following:
```json
{ 
  "message": "Hallo, ich bin ein Kunde.", 
  "type": "PRODUCT", 
  "productId": 3 
}
```
The `message` within the object is the actual text the user wants to send to the other user.
The `type` can either be `GENERAL` or `PRODUCT` depending on if the message is based on a specific product e.g. the customer requests a specific book from the dealer. 
The `productId` is the ID of the product from the dealer. It is optional and only set if the type is `PRODUCT`.

If the messaged user is not online he will be messaged via his preferred way e.g. SMS or E-Mail.

## Receiving messages
There are two different ways to obtain messages that have already been sent:
A normal response message looks like the following:
```json
{ 
  "id": 1, 
  "customerId": 1, 
  "dealerId": 2, 
  "sender": "CUSTOMER", 
  "timeStamp": 1584833559880, 
  "message": "Hallo, ich bin ein Kunde.", 
  "type": "PRODUCT", "productId": 3 
}
```

 1. Get all messages the current user patricpated in yet:
	Subscribe to the endpoint `/user/queue/message/all`.
	Send a request to `/receive` and get the response.
	The response is a `List<List<Message>>` sorted by the partner IDs.

 2. Get all messages from a specific chat with a partner
	 Subscribe to the endpoint `/user/queue/message/chat`.
	 Send a request to `/receive/{partnerId}` and get response.
	 The response is a `List<Message>` but only those the current user and the other user with the ID 			  participated in.
 
 To obtain messages that are currently being sent while the user is online you need to subscribe to the endpoint `/user/queue/message/new`. When a user sends a message this user gets this message object.

