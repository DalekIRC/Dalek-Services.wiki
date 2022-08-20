## JSON-RPC 2.0 ##
Dalek IRC Services ships with a JSON-RPC API. This follows the [JSON-RPC 2.0 specification](https://www.jsonrpc.org/specification).


## Interfacing ##
This, at the moment, is only done locally on port 1024.

### Example one: Getting information
An example call to get the MD for user `Valware`:

`curl -s --insecure -X POST -d '{"jsonrpc": "2.0", "method": "md.get", "params": {"user": "Valware"}, "id": 123}' http://localhost:1024/api`

which returns something like:

```
{
    "jsonrpc": "2.0",
    "result": {
        "operclass": "netadmin",
        "operlogin": "Valware",
        "creationtime": "1661022098",
        "certfp": "8e8fb90324550d3a379c75c50e9e3cd52e1e21723532eaa4b85b61dc84f48e7e",
        "tls_cipher": "TLSv1.3-TLS_CHACHA20_POLY1305_SHA256",
        "geoip": "cc=FR|cd=France"
    },
    "id": "123"
}
```

### Example two: Executing remote procedures
An example of how to forcefully login a user who is on IRC

`curl -s --insecure -X POST -d '{"jsonrpc": "2.0", "method": "operserv.forcelogin", "params": {"user": "Valware", "account": "Valware"}, "id": 123}' http://localhost:1024/api`

will return something like:

```
{
    "jsonrpc": "2.0",
    "result": "User \"Valware\" logged into account \"Valware\" successfully.",
    "id": "123"
}
```