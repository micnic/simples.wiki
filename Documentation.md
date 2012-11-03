
# Adding the module

```javascript
var simples = require('simples');
```

# Usage
## New simples instance
`simples(port)`

port: number

```javascript
var server = simples(80);
```

or

```javascript
var server = new simples(80);
```

## Server management
### Starting
`.start(port, callback)`

port: number

callback: function(0)

```javascript
server.start(80, function () {
    // Application logic
});
```
### Stopping
`.stop(callback)`

callback: function(0)

```javascript
server.stop(function () {
    // Application logic
});
```
## Routing
### GET requests
`.get(route, callback)`

route: string

callback: function(2)

```javascript
server.get('/', function (request, response) {
    // Application logic
});
```

### POST requests
`.post(route, callback)`

route: string

callback: function(2)

```javascript
server.post('/', function (request, response) {
    // Application logic
});
```

### All kind of requests
`.all(route, callback)`

route: string

callback: function(2)

```javascript
server.all('/', function (request, response) {
    // Application logic
});
```

### Static files
`.getStatic(path)`

path: string

`path` is the local path to a folder that contains static files (for example: css and js files), this folder will serve as the root folder for the server. Only one folder should be used to server static files, if more `.getStatic()` methods will be called only the last will be used to serve static files. The folder with static files can contain other folders, their content will be also served.

```javascript
server.getStatic('root');
```

### Inexistent routes
`.notFound(callback)`

callback: function(2)

```javascript
server.notFound(function (request, response) {
    // Application logic
});
```
### WebSocket
`.ws(path, config, callback)`

path: string

config: object

callback: function(1)

```javascript
server.ws('/', {
    messageMaxLength: 1024,
    origins: ['null'],
    protocols: ['chat']
}, function (connection) {
    // Application logic
});
```