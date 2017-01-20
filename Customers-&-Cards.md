### Customers

The methods available for customers are:

- create - Create a Customer

```javascript
mercadopago.customers.create(payload, configurations, callback);
````

- update - Update a Customer

```javascript
mercadopago.customers.update(payload, configurations, callback);
````

- get - Get a Customer

```javascript
mercadopago.customers.get(id, configurations, callback);
````

- search - Searching Payments

```javascript
mercadopago.customers.search(configurations, callback);
````

- Remove - Remove a Customer

```javascript
mercadopago.customers.remove(id, configurations, callback);
```

### Cards

The methods available for cards are:

- create - Create a Card

```javascript
mercadopago.customers.cards.create(payload, configurations, callback);
````

> Inside the payload you need to send the id that is going to be the one for the customer_id

- update - Update a Card

```javascript
mercadopago.customers.cards.update(payload, configurations, callback);
````

> Inside the payload you need to send the id that is going to be the one for the customer_id

- get - Get a Card

```javascript
mercadopago.customers.cards.get(customer_id, configurations, callback);
````

- all - Get all the cards for an specific customer

```javascript
mercadopago.customers.cards.all(customer_id, card_id, configurations, callback);
````

- Remove - Remove a card

```javascript
mercadopago.customers.cards.remove(customer_id, card_id, configurations, callback);