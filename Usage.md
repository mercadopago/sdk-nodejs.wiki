### How it works

Basically the SDK is a super enhance REST Client with powerful tools. Almost each resource (Payment, Preference, etc...) have basic methods:

- create (POST)
- update (PUT)
- get (GET)
- remove (DELETE)

Those methods are dynamically created by the SDK. Each one has the following parameters.

```javascript
mercadopago.resource.create( ..., configurations, callback );
```

#### Configurations Parameter

The configurations parameter is a JSON Object that allow the next values:

- qs:

This is a JSON Object with the parameters you want to send over the querystring. Let's do an example trying to get all my payments.

If we see the [Search API](https://www.mercadopago.com.ar/developers/en/api-docs/account/payments/search/), this is going to be a _GET_, and we need to send payer.id = me on the querystring. To do this, we only need to do:

```javascript
var configurations = {
  qs: {
    'payer.id': 'me'
  }
};

mercadopago.payment.search(configurations, callback);
```

Sending that on the qs will convert the output url to:

```
https://api.mercadopago.com/v1/payments/search?payer.id=me
```

- idempotency - Custom idempotency uuid to be send