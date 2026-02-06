
# Custom Query Parameter



Documentation for accessing and setting credentials for ApiKeyAuth.

## Auth Credentials

| Name | Type | Description | Setter | Getter |
|  --- | --- | --- | --- | --- |
| key | `string` | - | `key` | `getKey()` |



**Note:** Auth credentials can be set using `CustomQueryAuthenticationCredentialsBuilder::init()` in `customQueryAuthenticationCredentials` method in the client builder and accessed through `getCustomQueryAuthenticationCredentials` method in the client instance.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```php
use GoogleMapsPlatformLib\Authentication\CustomQueryAuthenticationCredentialsBuilder;
use GoogleMapsPlatformLib\GoogleMapsPlatformClientBuilder;

$client = GoogleMapsPlatformClientBuilder::init()
    ->customQueryAuthenticationCredentials(
        CustomQueryAuthenticationCredentialsBuilder::init(
            'key'
        )
    )
    ->build();
```


