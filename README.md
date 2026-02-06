
# Getting Started with Google Maps Platform

## Introduction

API Specification for Google Maps Platform

## Install the Package

Run the following command to install the package and automatically add the dependency to your composer.json file:

```bash
composer require "googlemapapiapimatic/google-maps-api-sdk:1.0.0"
```

Or add it to the composer.json file manually as given below:

```json
"require": {
    "googlemapapiapimatic/google-maps-api-sdk": "1.0.0"
}
```

You can also view the package at:
https://packagist.org/packages/googlemapapiapimatic/google-maps-api-sdk#1.0.0

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/apimatic/google-maps-api-php-sdk/tree/1.0.0/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | [`Environment`](https://www.github.com/apimatic/google-maps-api-php-sdk/tree/1.0.0/README.md#environments) | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| timeout | `int` | Timeout for API calls in seconds.<br>*Default*: `30` |
| enableRetries | `bool` | Whether to enable retries and backoff feature.<br>*Default*: `false` |
| numberOfRetries | `int` | The number of retries to make.<br>*Default*: `0` |
| retryInterval | `float` | The retry time interval between the endpoint calls.<br>*Default*: `1` |
| backOffFactor | `float` | Exponential backoff factor to increase interval between retries.<br>*Default*: `2` |
| maximumRetryWaitTime | `int` | The maximum wait time in seconds for overall retrying requests.<br>*Default*: `0` |
| retryOnTimeout | `bool` | Whether to retry on request timeout.<br>*Default*: `true` |
| httpStatusCodesToRetry | `array` | Http status codes to retry against.<br>*Default*: `408, 413, 429, 500, 502, 503, 504, 521, 522, 524` |
| httpMethodsToRetry | `array` | Http methods to retry against.<br>*Default*: `'GET', 'PUT'` |
| loggingConfiguration | [`LoggingConfigurationBuilder`](https://www.github.com/apimatic/google-maps-api-php-sdk/tree/1.0.0/doc/logging-configuration-builder.md) | Represents the logging configurations for API calls |
| proxyConfiguration | [`ProxyConfigurationBuilder`](https://www.github.com/apimatic/google-maps-api-php-sdk/tree/1.0.0/doc/proxy-configuration-builder.md) | Represents the proxy configurations for API calls |
| customQueryAuthenticationCredentials | [`CustomQueryAuthenticationCredentials`](https://www.github.com/apimatic/google-maps-api-php-sdk/tree/1.0.0/doc/auth/custom-query-parameter.md) | The Credentials Setter for Custom Query Parameter |

The API client can be initialized as follows:

```php
use GoogleMapsPlatformLib\Logging\LoggingConfigurationBuilder;
use GoogleMapsPlatformLib\Logging\RequestLoggingConfigurationBuilder;
use GoogleMapsPlatformLib\Logging\ResponseLoggingConfigurationBuilder;
use Psr\Log\LogLevel;
use GoogleMapsPlatformLib\Environment;
use GoogleMapsPlatformLib\Authentication\CustomQueryAuthenticationCredentialsBuilder;
use GoogleMapsPlatformLib\GoogleMapsPlatformClientBuilder;

$client = GoogleMapsPlatformClientBuilder::init()
    ->customQueryAuthenticationCredentials(
        CustomQueryAuthenticationCredentialsBuilder::init(
            'key'
        )
    )
    ->environment(Environment::PRODUCTION)
    ->loggingConfiguration(
        LoggingConfigurationBuilder::init()
            ->level(LogLevel::INFO)
            ->requestConfiguration(RequestLoggingConfigurationBuilder::init()->body(true))
            ->responseConfiguration(ResponseLoggingConfigurationBuilder::init()->headers(true))
    )
    ->build();
```

## Environments

The SDK can be configured to use a different environment for making API calls. Available environments are:

### Fields

| Name | Description |
|  --- | --- |
| PRODUCTION | **Default** |
| ENVIRONMENT2 | - |
| ENVIRONMENT3 | - |

## Authorization

This API uses the following authentication schemes.

* [`ApiKeyAuth (Custom Query Parameter)`](https://www.github.com/apimatic/google-maps-api-php-sdk/tree/1.0.0/doc/auth/custom-query-parameter.md)

## List of APIs

* [Geolocation API](https://www.github.com/apimatic/google-maps-api-php-sdk/tree/1.0.0/doc/controllers/geolocation-api.md)
* [Directions API](https://www.github.com/apimatic/google-maps-api-php-sdk/tree/1.0.0/doc/controllers/directions-api.md)
* [Elevation API](https://www.github.com/apimatic/google-maps-api-php-sdk/tree/1.0.0/doc/controllers/elevation-api.md)
* [Geocoding API](https://www.github.com/apimatic/google-maps-api-php-sdk/tree/1.0.0/doc/controllers/geocoding-api.md)
* [Time Zone API](https://www.github.com/apimatic/google-maps-api-php-sdk/tree/1.0.0/doc/controllers/time-zone-api.md)
* [Roads API](https://www.github.com/apimatic/google-maps-api-php-sdk/tree/1.0.0/doc/controllers/roads-api.md)
* [Distance Matrix API](https://www.github.com/apimatic/google-maps-api-php-sdk/tree/1.0.0/doc/controllers/distance-matrix-api.md)
* [Places API](https://www.github.com/apimatic/google-maps-api-php-sdk/tree/1.0.0/doc/controllers/places-api.md)
* [Street View API](https://www.github.com/apimatic/google-maps-api-php-sdk/tree/1.0.0/doc/controllers/street-view-api.md)

## SDK Infrastructure

### Configuration

* [ProxyConfigurationBuilder](https://www.github.com/apimatic/google-maps-api-php-sdk/tree/1.0.0/doc/proxy-configuration-builder.md)
* [LoggingConfigurationBuilder](https://www.github.com/apimatic/google-maps-api-php-sdk/tree/1.0.0/doc/logging-configuration-builder.md)
* [RequestLoggingConfigurationBuilder](https://www.github.com/apimatic/google-maps-api-php-sdk/tree/1.0.0/doc/request-logging-configuration-builder.md)
* [ResponseLoggingConfigurationBuilder](https://www.github.com/apimatic/google-maps-api-php-sdk/tree/1.0.0/doc/response-logging-configuration-builder.md)

### HTTP

* [HttpRequest](https://www.github.com/apimatic/google-maps-api-php-sdk/tree/1.0.0/doc/http-request.md)

### Utilities

* [ApiResponse](https://www.github.com/apimatic/google-maps-api-php-sdk/tree/1.0.0/doc/api-response.md)

