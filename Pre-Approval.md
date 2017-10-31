The methods available on preapproval are:

- create - Create a Pre Approval

```javascript
mercadopago.preapproval.create(payload, configurations, callback);
````

- save - Create a Pre Approval

```javascript
mercadopago.preapproval.save(payload, configurations, callback);
````

- update - Update a Pre Approval

```javascript
mercadopago.preapproval.update(payload, configurations, callback);
````

- get - Get a Pre Approval

```javascript
mercadopago.preapproval.get(id, configurations, callback);
````

- findById - Get a Pre Approval

```javascript
mercadopago.preapproval.findById(id, configurations, callback);
````

- search - Searching Pre Approvals

```javascript
mercadopago.preapproval.search(configurations, callback);
````

Wrapper Methods:

- cancel - Cancel a Pre Approval

```javascript
mercadopago.preapproval.cancel(id, configurations, callback);
````

- pause - Pause a Pre Approval

```javascript
mercadopago.preapproval.pause(id, configurations, callback);
````

The method functionality was already explain here.

For API references [click here](https://www.mercadopago.com.ar/developers/en/api-docs/custom-checkout/create-payments/).

### Wrapper Methods

Methods like cancel, pause are wrappers of put and post methods that add the correspondent values on the payload. For Example:

If you want to cancel a payment you need to do:

```javascript
mercadopago.preapproval.update({
  id: 1,
  status: 'cancelled'
}).then().catch();
```

But, you can more easily make:

```javascript
mercadopago.preapproval.cancel(1).then.catch();
```