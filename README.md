# OpenAPIClient-php

This API issues Oauth access tokens that are needed to invoke other GLS APIs.<br><br> <sub><sup> Corporate information: <br> General Logistics Systems, Germany GmbH & Co. OHG, GLS Germany-Straße 1 - 7, 36286 Neuenstein, Germany Authorised representatives: Personally liable participators: GLS Beteiligungs GmbH, represented by Saadi Al-Soudani, Eberhard Fritze, Martin Seidenberg and Dr. Karl Pfaff, General Logistics Systems B.V., represented by Martin Seidenberg Commercial Register No: Local Court Bad Hersfeld HRA 863, Sales Tax ID No: DE 812802911 Information on Online Dispute Resolution for consumers: The EU commission has set up an online platform for the online-resolution of disputes (\"ODR-platform\"). This platform serves as a contact point for extrajudicial resolutions of disputes concerning contractual obligations, arising from online sales or services agreements. Customers can reach the ODR-platform under the following [<sub><sup> link](http://ec.europa.eu/consumers/odr) General obligation to provide information under Section 36 of the German Act on Alternative Dispute Resolution in Consumer Matters (VSBG), Senders who contractually make use of postal services of GLS Germany under generally accessible conditions with regard to prices and services (e.g. via GLS ParcelShops, GLS-ONE and GLS App) and their recipients, may call upon the regulatory authority as conciliation body for the settlement of disputes with GLS Germany concerning rights and obligations in the event of loss, theft or damage to postal items or the infringement of their own rights to which they are entitled on the basis of a statutory ordinance under Section 18 of the German Postal Act, if dispute settlement with GLS Germany has previously been unsuccessful. If a consumer calls the conciliation body, GLS Germany is obliged to take part in the dispute resolution procedure. Beyond that, GLS Germany does not to take part in dispute resolution procedures before a consumer conciliation body. Competent consumer conciliation body: Bundesnetzagentur für Elektrizität, Gas, Telekommunikation, Post und Eisenbahnen, Schlichtungsstelle Post, Tulpenfeld 4, 53113 Bonn, Internet: www.bundesnetzagentur.de To the extent participation is mandatory, GLS Germany will take part in a dispute resolution procedure before this consumer conciliation body. <br> </sub></sup>


## Installation & Usage

### Requirements

PHP 8.1 and later.

### Composer

To install the bindings via [Composer](https://getcomposer.org/), add the following to `composer.json`:

```json
{
  "repositories": [
    {
      "type": "vcs",
      "url": "https://github.com/GIT_USER_ID/GIT_REPO_ID.git"
    }
  ],
  "require": {
    "GIT_USER_ID/GIT_REPO_ID": "*@dev"
  }
}
```

Then run `composer install`

### Manual Installation

Download the files and include `autoload.php`:

```php
<?php
require_once('/path/to/OpenAPIClient-php/vendor/autoload.php');
```

## Getting Started

Please follow the [installation procedure](#installation--usage) and then run the following:

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



// Configure HTTP basic authorization: basicAuth
$config = kruegge82\glsAuth\Configuration::getDefaultConfiguration()
              ->setUsername('YOUR_USERNAME')
              ->setPassword('YOUR_PASSWORD');


$apiInstance = new kruegge82\glsAuth\Api\TokenApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$grant_type = 'grant_type_example'; // string | The desired type of Authentication grant as per RFC 6749.
$authorization = Basic e3t1c2VyfX06e3twd319; // string | Base64 encoded string of your apps client_key and client_secret
$client_id = 'client_id_example'; // string | If you don't use the Authorization Header, you can provide the client_id and client_secret in the body as urlencoded parameter
$client_secret = 'client_secret_example'; // string | If you don't use the Authorization Header, you can provide the client_id and client_secret in the body as urlencoded parameter
$scope = 'scope_example'; // string | The scopes the token should be valid for. If no scope is provided the token will contain all available scopes of the client app

try {
    $result = $apiInstance->createToken($grant_type, $authorization, $client_id, $client_secret, $scope);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TokenApi->createToken: ', $e->getMessage(), PHP_EOL;
}

```

## API Endpoints

All URIs are relative to *https://api-sandbox.gls-group.net/oauth2/v2*

Class | Method | HTTP request | Description
------------ | ------------- | ------------- | -------------
*TokenApi* | [**createToken**](docs/Api/TokenApi.md#createtoken) | **POST** /token | Generate access token

## Models

- [FaultResponse](docs/Model/FaultResponse.md)
- [FaultResponseErrorsInner](docs/Model/FaultResponseErrorsInner.md)
- [TokenResponse](docs/Model/TokenResponse.md)

## Authorization

Authentication schemes defined for the API:
### basicAuth

- **Type**: HTTP basic authentication

## Tests

To run the tests, use:

```bash
composer install
vendor/bin/phpunit
```

## Author



## About this package

This PHP package is automatically generated by the [OpenAPI Generator](https://openapi-generator.tech) project:

- API version: `2.0.0`
    - Generator version: `7.15.0`
- Build package: `org.openapitools.codegen.languages.PhpClientCodegen`
