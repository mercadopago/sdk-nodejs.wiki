The methods available on payment are:

- create - Create a Payment

```javascript
mercadopago.payment.create(payload, configurations, callback);
````

- save - Create a Payment

```javascript
mercadopago.payment.save(payload, configurations, callback);
````

- update - Update a Payment

```javascript
mercadopago.payment.update(payload, configurations, callback);
````

- get - Get a Payment

```javascript
mercadopago.payment.get(id, configurations, callback);
````

- findById - Get a Payment

```javascript
mercadopago.payment.findById(id, configurations, callback);
````

- search - Searching Payments

```javascript
mercadopago.payment.search(configurations, callback);
````

Wrapper Methods:

- cancel - Cancel a Payment

```javascript
mercadopago.payment.cancel(id, configurations, callback);
````

- refund - Refund a Payment

```javascript
mercadopago.payment.refund(id, configurations, callback);
````

- refundPartial - Refund partial amount from a Payment

```javascript
mercadopago.payment.refundPartial(refundObject, configurations, callback);
````

The method functionality was already explain here.

For API references [click here](https://www.mercadopago.com.ar/developers/en/api-docs/custom-checkout/create-payments/).

### Wrapper Methods

Methods like cancel, refund and refundPartial are wrappers of put and post methods that add the correspondent values on the payload. For Example:

If you want to cancel a payment you need to do:

```javascript
mercadopago.payment.update({
  id: 1,
  status: 'cancelled'
}).then().catch();
```

But, you can more easily make:

```javascript
mercadopago.payment.cancel(1).then.catch();
```