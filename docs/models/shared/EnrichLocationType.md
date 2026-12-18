# EnrichLocationType

How precisely the result matches: a rooftop or interpolated address, an intersection, a street, or a postal code, city, region, country or place

## Example Usage

```java
import to.unified.unified_java_sdk.models.shared.EnrichLocationType;

EnrichLocationType value = EnrichLocationType.ROOFTOP;

// Open enum: use .of() to create instances from custom string values
EnrichLocationType custom = EnrichLocationType.of("custom_value");
```


## Values

| Name           | Value          |
| -------------- | -------------- |
| `ROOFTOP`      | ROOFTOP        |
| `INTERPOLATED` | INTERPOLATED   |
| `INTERSECTION` | INTERSECTION   |
| `STREET`       | STREET         |
| `POSTAL_CODE`  | POSTAL_CODE    |
| `CITY`         | CITY           |
| `REGION`       | REGION         |
| `COUNTRY`      | COUNTRY        |
| `PLACE`        | PLACE          |
| `OTHER`        | OTHER          |