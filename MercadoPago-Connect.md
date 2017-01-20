The methods available for MercadoPago Connect are the following:

- sendAuthorizationCode - Send a request to an specific URI with an authorization_code

```javascript
mercadopago.connect.sendAuthorizationCode(client_id, redirect_uri, callback);
```

Example:

```javascript
mercadopago.connect.sendAuthorizationCode('CLIENT_ID', 'http://www.mywebsite.com/mercadopago/webhook').then(function () {
  console.log('Everything went OK');
});
```

Now you are going to receive a call to that redirect_uri:

```
http://www.URL_de_retorno.com?code=AUTHORIZATION_CODE
```

- getCredentials - Get your personal credentials from MercadoPago API

```javascript
mercadopago.connect.getCredentials(access_token, authorization_code, redirect_uri, callback);
```

Example:

```javascript
mercadopago.connect.getCredentials('ACCESS_TOKEN','AUTHORIZATION_CODE', 'http://www.mywebsite.com/mercadopago/webhook').then(function (response) {
  console.log(response);
});
```

The output will be this:

```javascript
{
    "access_token": "USER_AT",
    "public_key": "USER_PK",
    "refresh_token": "USER_RT",
    "live_mode": false,
    "user_id": 123456789,
    "token_type": "bearer",
    "expires_in": 15768000,
    "scope": "offline_access read write"
}
```
- getCredentialsAndConfigure - Get your personal credentials from MercadoPago API and Connect the SDK

```javascript
mercadopago.connect.getCredentialsAndConfigure('ACCESS_TOKEN','AUTHORIZATION_CODE', 'http://www.mywebsite.com/mercadopago/webhook').then(function (response) {
  console.log('Now i can use the SDK and charge using my name');
});
```

Once you do this, the SDK will be configure with your user. The operations that you perform are going to be made with your name. The output of this function will be the same as _getCredentials_.