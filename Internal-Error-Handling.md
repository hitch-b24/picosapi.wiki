If the `picosapi` module encounters an error internally (such as when attempting to connect to a resource or when parsing a JSON response), it will return a [`ErrorResponse`](https://github.com/hitch-b24/picosapi/wiki/HTTP-Responses) object with the following properties:

* `code` will be set to 400 (client error)
* `message` will be set to `"caught exception"`
* `content` will be a Python dictionary with the one `"message"` key that maps to a value containing the more detailed exception message