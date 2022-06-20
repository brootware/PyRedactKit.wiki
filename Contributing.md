If you have _any_ problems at all leave a GitHub issue or a discussion post!

## Custom contribution

The easiest way to contribute is by updating the [custom pattern database](https://github.com/brootware/PyRedactKit/blob/main/custom.json).

You can:
* Add regex patterns, type of pattern for example "email" like [this](https://github.com/brootware/PyRedactKit/blob/aa0076083469aa8f4662dee3e98c7f460284caaa/custom.json#L4) if you are a regex guru!

## Advanced contribution to core patterns

By default, the core regex patterns are 

* sg nric 🆔
* credit cards 🏧
* domain names 🌐
* emails ✉️
* ipv4 📟
* ipv6 📟
* base64

If you believe that a particular regex pattern should be included, please feel free to do a PR in [identifiers.py](https://github.com/brootware/PyRedactKit/blob/main/pyredactkit/identifiers.py) and state the reason for e.g: "Base 64 encoded strings are usually sensitive secrets encoded to transmit data and can be found in log files."
