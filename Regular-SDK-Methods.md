### Get
```php
/**
* Execute a cURL request against a given address with POST/GET and custom data
*
* If the request method is GET, then the supplied data will be url encoded and appended to the url.
* If the request method is POST, then the supplied data will be url encoded and sent with the request
* If enc_type is json, then the supplied data will be json encoded and sent with the request, along with 
* appropriate content headers
*
* @param string $url      URL to send the request to
* @param string $method   POST|GET
* @param array  $data     Array of data to be sent along with the request
* @param string $enc_type Form encoding type. Allowed values: 'json', ''
*
* @return CurlResponse
*/
public function get($url, $method = 'GET', $data = array(), $enc_type = '') {...} : CurlResponse
```
__Example:__
```php
$response = $api->get('https://api.coolrunner.dk/v3/products/dk');

echo $response->getData() // Whatever data returned from the request
```

### [Servicepoints/Find](https://docs.coolrunner.dk/v3/#find)
```php
/**
* Find closest servicepoints for a specific address.
*
* @param string $carrier      Carrier to poll (DAO, GLS, postnord)
* @param string $country_code ISO 3166-1 Alpha-2 format. eg. DK
* @param string $zip_code     Zipcode. eg. 9000
* @param string $city         [Optional] City. eg. Aalborg
* @param string $street       [Optional] Street. eg. Slotsgade 8
*
* @return Servicepoint[]|ServicepointList|false
*
* @see https://docs.coolrunner.dk/v3/#find CoolRunner API v3 Docs Servicepoints/Find
*/
public function findServicepoints($carrier, $country_code, $zip_code, $city = '', $street = '') {...} : Servicepoint[]|ServicepointList
```
__Example:__
```php
$servicepoints = $api->findServicepoints('dao','dk','9000','aalborg'); // Returns all servicepoints for the carrier DAO in close proximity to the city of Aalborg, Denmark
```

### [Servicepoints/Get](https://docs.coolrunner.dk/v3/#get)
```php
/**
* Get servicepoint by ID
*
* @param string $carrier Carrier to poll (DAO, GLS, postnord)
* @param int    $id      Servicepoint id. eg. 97405
*
* @return bool|Servicepoint
*
* @see https://docs.coolrunner.dk/v3/#find CoolRunner API v3 Docs Servicepoints/Get
*/
public function getServicepoint($carrier, $id) {..} : Servicepoint
```
__Example:__
```php
$servicepoint = $api->getServicepoint('dao',6039); // Returns the DAO servicepoint with id 6039
```

### [Products/Get](https://docs.coolrunner.dk/v3/#get-3)
```php
/**
* Get all products available from one country to another
* 
* @param string $from_country_code
* @param string $to_country_code
*
* @return bool|CountryList|CarrierList[]|false
*
* @see https://docs.coolrunner.dk/v3/#get-3 CoolRunner API v3 Docs Products/Get
*/
public function getProducts($from_country_code, $to_country_code = '') {..} : CountryList|CarrierList[]
```
__Example:__
```php
$countrylist = $api->getProducts('DK'); // Returns a list of countries with carriers and products available in the country

$carrierlist = $api->getProducts('DK','SE'); // Returns a list of carriers and products available from the origin country to the receiving
```