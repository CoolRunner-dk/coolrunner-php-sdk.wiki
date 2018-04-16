## Structure
The regular API SDK uses strictly defined classes to wrap the data from the API.

### Main Classes
```php
new Servicepoint()
```
Used by [```$api->findeServicepoints(...)```](regular-sdk/findServicepoints)
 - `id` : int
 - `name` : string
 - `distance` : int
 - `address` : Address  
 - `coordinates` : Coordinates  
<sub>Distance is only available if the request is made using a complete origin address (country_code, zip_code, city and street). Distance is measured in meters.</sub>

```php
new Shipment()
```
 - `length` : int
 - `width` : int
 - `height` : int
 - `weight` : int
 - `distance` : int
 - `address` : Address  
 - `coordinates` : Coordinates
