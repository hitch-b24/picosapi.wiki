# Picos API

![cloud-network-picosapi](https://github.com/hitch-b24/picosapi/blob/master/docs/images/network-782707_1280.png)

Introducing a simple way to test and integrate with persistent compute objects (picos) with the Python scripting language. (Learn more about [Picos](http://picolabs.io/))

## What is picosapi?

The `picosapi` Python module provides a simple, purely Python-based method of generating events and queries compatible with the Pico Engine developed by Pico Labs at Brigham Young University.

## Why picosapi?

Communication with a pico is done via HTTP requests, either as an event or as an API "function" call (I use the term 'function' here lightly). `picosapi` makes it easier to raise events in a pico and use the Sky Cloud API to interact with picos. As a high-level scripting language that is easy to read and learn, python provides an solid platform for testing, debugging, and producing HTTP interactions.

## Installation

The `picosapi` module can be installed using `pip`:

```
pip install picosapi
```

NOTE: You may have to use the `sudo` command to install the module on Linux systems

```
sudo pip install picosapi
```

You can then use the module by adding an import statement at the top of your Python file:

```python
import picosapi as picos
```

## Wiki Contents

- [HTTP Requests](https://github.com/hitch-b24/picosapi/wiki/HTTP-Requests)
- [HTTP Responses](https://github.com/hitch-b24/picosapi/wiki/HTTP-Responses)
- [Pico URLs](https://github.com/hitch-b24/picosapi/wiki/Pico-URLs)
- [Configuration](https://github.com/hitch-b24/picosapi/wiki/Configuration)
- [Error Handling](https://github.com/hitch-b24/picosapi/wiki/Internal-Error-Handling)
- [Examples](https://github.com/hitch-b24/picosapi/wiki/Examples)

## Learn More

Additional information about picos can be found by visiting [Pico Labs](https://picolabs.io)

## License

`picosapi` is free to use under the [MIT public license](https://github.com/hitch-b24/picosapi/blob/master/LICENSE)
