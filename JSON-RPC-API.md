# JSON-RPC 2.0 #
Dalek IRC Services ships with a JSON-RPC API. This follows the [JSON-RPC 2.0 specification](https://www.jsonrpc.org/specification).


# Interfacing #
This, at the moment, is only done locally on port `1024`, using `POST` method to send JSON requests (like in the below examples).

Calls **must** be made to the `/api` endpoint.

## Examples: ##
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

## Notes ##
- Your RPC request **must** contain `"jsonrpc": "2.0"`, otherwise it will not be valid.
- You **must** specify an ID. This can be random, however the reply will reflect the ID so you can be sure the response is for what you requested.
- The `method` must be a valid Dalek RPC method as documented below or added by a third-party module.
- The `result` field in the response JSON object will contain the result of your request.

# Built-In RPC method names #
[To-do]