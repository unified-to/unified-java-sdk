# ListEnrichLocationsRequest


## Fields

| Field                                                | Type                                                 | Required                                             | Description                                          |
| ---------------------------------------------------- | ---------------------------------------------------- | ---------------------------------------------------- | ---------------------------------------------------- |
| `address`                                            | *Optional\<String>*                                  | :heavy_minus_sign:                                   | The address to geocode, as one line of text          |
| `address1`                                           | *Optional\<String>*                                  | :heavy_minus_sign:                                   | The street address to geocode                        |
| `address2`                                           | *Optional\<String>*                                  | :heavy_minus_sign:                                   | The second line of the street address                |
| `city`                                               | *Optional\<String>*                                  | :heavy_minus_sign:                                   | The city of the address                              |
| `connectionId`                                       | *String*                                             | :heavy_check_mark:                                   | ID of the connection                                 |
| `country`                                            | *Optional\<String>*                                  | :heavy_minus_sign:                                   | The country of the address                           |
| `countryCode`                                        | *Optional\<String>*                                  | :heavy_minus_sign:                                   | The ISO 3166-1 alpha-2 country code of the address   |
| `latitude`                                           | *Optional\<Double>*                                  | :heavy_minus_sign:                                   | The latitude to reverse geocode, in decimal degrees  |
| `longitude`                                          | *Optional\<Double>*                                  | :heavy_minus_sign:                                   | The longitude to reverse geocode, in decimal degrees |
| `postalCode`                                         | *Optional\<String>*                                  | :heavy_minus_sign:                                   | The postal code of the address                       |
| `region`                                             | *Optional\<String>*                                  | :heavy_minus_sign:                                   | The region, state or province of the address         |
| `regionCode`                                         | *Optional\<String>*                                  | :heavy_minus_sign:                                   | The region code of the address                       |