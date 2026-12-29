# API for Voices.az

> **This package is outdated and no longer maintained.** It was written in 2024 and covers
> only a small part of today's Voices.az API.
>
> Use instead:
>
> - the [Voices.az API documentation](https://voices.az/docs) - the API works with any HTTP client, PHP included;
> - the official Python client [voices-az](https://pypi.org/project/voices-az/) ([source](https://github.com/Voices-az/voices-python)).
>
> Questions: info@voices.az



[![Latest Version](https://img.shields.io/github/release/voices-az/api.svg?style=flat-square)](https://github.com/voices-az/api/releases)

----------

## Installation

- [Voices.az API Docs](https://voices.az/api/docs)
- [Voices.az API on Packagist](https://packagist.org/packages/voices-az/api)
- [Voices.az API on GitHub](https://github.com/voices-az/api)

From the command line run

```
$ composer require voices-az/api
```

Once VoicesAPI is installed you need initialize with API Key. Sign up or login for go to cabinet on [Voices.az](https://app.voices.az/profile) and get API Key for authentication.

```php
VoicesAi::initialize("{api_key}");
```

For setting locale (Azerbaijani - az, English - en, Russian - ru)

```php
VoicesAi::setLocale("{language_key}");
```
