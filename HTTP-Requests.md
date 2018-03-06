# HTTP Requests
The `picosapi` module provides wrapper methods for making HTTP requests to Picos. Picos use specifically formatted [URLs](https://github.com/hitch-b24/picosapi/wiki/Pico-URLs) to make HTTP requests. The `picosapi` module also provides functions that create these special URL objects for you.

Under the hood, `picosapi` uses the `requests` Python module provided by Kenneth Reitz to make the requests ([learn more](http://docs.python-requests.org/en/master/)).

## GET
The `picosapi.get()` function makes an HTTP GET request targeting the provided URL endpoint. It takes one required argument and three additional optional arguments:

* `purl` (required) - a Pico URL (created using either the [`event_url()`](https://github.com/hitch-b24/picosapi/wiki/Pico-URLs#event-url) or [`api_url()`](https://github.com/hitch-b24/picosapi/wiki/Pico-URLs#api-url) functions) or a string URL endpoint
* `params` (optional, default `None`) - query string parameters to append to the end of the URL, formatted as a dictionary containing `{"key": value}` pairs.
* `headers` (optional, default `{}`) - additional HTTP request headers to send, formatted as a dictionary containing `{"header-name": value}` pairs
* `ok_responses` (optional, default `[200]`) - a list of integers representing acceptable HTTP response codes

This function returns two values: a `boolean` indicating if the request succeeded (`True`) or failed (`False`) and a [Response](https://github.com/hitch-b24/picosapi/wiki/HTTP-Responses) object.

## POST
The `picosapi.post()` function makes an HTTP POST request targeting the provided URL endpoint. It takes one required argument and three additional optional paramters:

* `purl` (required) - a Pico URL (created using either the [`event_url()`](https://github.com/hitch-b24/picosapi/wiki/Pico-URLs#event-url) or [`api_url()`](https://github.com/hitch-b24/picosapi/wiki/Pico-URLs#api-url) functions) or a string URL endpoint
* `data` (optional, default `{}`) - JSON application data to send in the body of the request, formatted as a Python dictionary.
* `headers` (optional, default `{}`) - additional HTTP request headers to send, formatted as a dictionary containing `{"header-name": value}` pairs
* `ok_responses` (optional, default `[200]`) - a list of integers representing acceptable HTTP response codes

This function returns two values: a `boolean` indicating if the request succeeded (`True`) or failed (`False`) and a [Response](https://github.com/hitch-b24/picosapi/wiki/HTTP-Responses) object.

## PUT
The `picosapi.put()` function makes an HTTP PUT request targeting the provided URL endpoint. It takes one required argument and three additional optional paramters:

* `purl` (required) - a Pico URL (created using either the [`event_url()`](https://github.com/hitch-b24/picosapi/wiki/Pico-URLs#event-url) or [`api_url()`](https://github.com/hitch-b24/picosapi/wiki/Pico-URLs#api-url) functions) or a string URL endpoint
* `data` (optional, default `{}`) - JSON application data to send in the body of the request, formatted as a Python dictionary.
* `headers` (optional, default `{}`) - additional HTTP request headers to send, formatted as a dictionary containing `{"header-name": value}` pairs
* `ok_responses` (optional, default `[200]`) - a list of integers representing acceptable HTTP response codes

This function returns two values: a `boolean` indicating if the request succeeded (`True`) or failed (`False`) and a [Response](https://github.com/hitch-b24/picosapi/wiki/HTTP-Responses) object.

## DELETE
The `picosapi.delete()` function currently is not implemented in `picosapi v0.5.1`. If called, the function will simply return `None`.