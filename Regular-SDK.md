## Structure
The regular API SDK uses strictly defined classes to wrap the data from the API.

## Definition

`$api` refers to an instance of the API singleton  
`$<classname>` refers to any instance of the class matching the variable name

### Main Classes

#### Servicepoint
```php
new Servicepoint()
```
Returned by [```$api->findeServicepoints(...)```](#findservicepoints)  
Properties:
 - `id` : int
 - `name` : string
 - `distance` : int
 - `address` : Address  
 - `coordinates` : Coordinates  
<sub>Distance is only available if the request is made using a complete origin address (country_code, zip_code, city and street). Distance is measured in meters.</sub>

```php
new Shipment()
```
Properties:
 - `length` : int
 - `width` : int
 - `height` : int
 - `weight` : int
 - `distance` : int
 - `address` : Address  
 - `coordinates` : Coordinates
