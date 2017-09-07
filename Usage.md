<img align="right" width="200" src="https://octodex.github.com/images/setuptocat.jpg" alt="Setuptocat">

#### Installation
`npm install pogobuf-vnext --save`

#### Development version
`npm install git+https://github.com/pogosandbox/pogobuf.git`

### Basic Usage
Generally, every method that makes an API call returns an ES6 Promise that will be resolved with the response message object (or `true` if there was no response message).

Before using a `pogobuf.Client` instance to make API calls you need to supply it with an auth token (which you can get from the `pogobuf.PTCLogin` or `pogobuf.GoogleLogin` class) and call `init()` to make an initial request.

Example usage with PTC login:

```javascript
const pogobuf = require('pogobuf-vnext');

var login = new pogobuf.PTCLogin(),
    client = new pogobuf.Client();

login.login('username', 'password')
.then(token => {
    client.setAuthInfo('ptc', token);
    client.setPosition(lat, lng);
    return client.init();
}).then(() => {
    // Make some API calls!
    return client.getInventory(0);
}).then(inventory => {
    // Use the returned data
});
```

Example usage with Google login:

```javascript
const pogobuf = require('pogobuf-vnext');

var login = new pogobuf.GoogleLogin(),
    client = new pogobuf.Client();

login.login('username', 'password')
.then(token => {
    client.setAuthInfo('google', token);
    client.setPosition(lat, lng);
    return client.init();
}).then(() => {
    // Make some API calls!
    return client.getInventory(0);
}).then(inventory => {
    // Use the returned data
});
```

For more details, see the [API documentation](API-documentation) or [the example scripts](https://github.com/pogosandbox/pogobuf/blob/master/examples).

### Batch mode
The Pokémon Go API offers the ability to send multiple requests in one call. To do this you can use pogobuf's batch mode:

First call `batchStart()` to enable batch mode. When in batch mode, all API request methods will append the request to the current batch instead of immediately sending it to the server. Once you have all your requests, call `batchCall()` which submits them to the server, disables batch mode, and returns a Promise that will be resolved with an array of response messages corresponding to your requests.

When in batch mode, all API request methods (as well as `batchStart()`) return the `Client` instance so you can chain them.

Example batch usage:

```javascript
client.batchStart()
    .getPlayer()
    .getHatchedEggs()
    .getInventory(0)
    .batchCall()
    .then(responses => {
        // responses is: [GetPlayerResponse, GetHatchedEggsResponse, GetInventoryResponse]
    });
```

<img src="https://octodex.github.com/images/inspectocat.jpg" width="200" align="left">

### Examples
You can find more examples in the [examples](https://github.com/pogosandbox/pogobuf/tree/master/examples) directory.