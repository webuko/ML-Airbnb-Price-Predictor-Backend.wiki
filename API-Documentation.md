### General Use


All API methods can be called via `/api/method_name`. There is no authentication involved as all data and software in this project is open source. Data cannot be altered, only retrieved. API methods make us of the HTTP methods GET and POST. Where applicable, is specified below.

### API methods

#### `allListings`
***

This method is used to retrieve all available listings. Listings cannot be filtered with this method, however, the retrieved data attributes (per listing) can be chosen by the user. For this purpose, the method implements two HTTP methods: GET and POST. The GET method can be used to retrieve listings with a pre-defined (default) set of attributes, while the POST methods allows for customized retrieval. The default attributes are the following:
- id `integer`

  An integer key for uniquely identifying the listing.

- name `string`

  The name of the listing, as provided by the host.

- description `string`
  
  A description of the listing, as provided by the host.

- price `float`
  
  The price of the hosted property (in $).

- picture_url `string`

  An url to a picture of the listing.

- bedrooms `integer`

  The number of bedrooms in the accommodation.

- bathrooms `integer`

  The number of bedrooms in the accommodation.

- accommodates `integer`

  The number of accommodates.

- property_type `string`

  The type of property.

- neighbourhood `string`

  The neighbourhood the accommodation is in.

- longitude `string`

  Longitudinal position of the accommodation.

- latitude `string`

  Latitudinal position of the accommodation.


Whether a GET or POST request is made, the request response is always a JSON array of objects. Two HTML codes are important for this method:
- `200`: Everything was okay.
- `400`: Oops, something went wrong. Check the error message and make sure data is correctly submitted.


#### GET method
Per default this method retrieves all listings including such that contain empty values for certain attributes. If you want to avoid this behaviour, please use the POST method instead (see below).

#### POST method
In order to use this method, provide the parameter as form data. The following parameters are relevant in this matter:
- fields `JSON array`

  This parameter specifies which attributes for each listing should be retrieved. It should be provided as JSON array of string values.

  Example usage (value): `["price", "bedrooms"]`

- force_fields `boolean`

  This parameter defines whether only listings should be retrieved that contain a non-empty value for all requested fields, as defined by the fields parameter (see above).

  Example usage (value): `true`

  

#### `filterListings`
***
tbd


#### `pricePrediction`
***
tbd