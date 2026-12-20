# Unit

## Overview

### Available Operations

* [createPropertyUnit](#createpropertyunit) - Create an unit
* [getPropertyUnit](#getpropertyunit) - Retrieve an unit
* [listPropertyUnits](#listpropertyunits) - List all units
* [patchPropertyUnit](#patchpropertyunit) - Update an unit
* [removePropertyUnit](#removepropertyunit) - Remove an unit
* [updatePropertyUnit](#updatepropertyunit) - Update an unit

## createPropertyUnit

Creates a PropertyUnit. Provide the unified PropertyUnit fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyUnit.

### Example Usage

<!-- UsageSnippet language="java" operationID="createPropertyUnit" method="post" path="/property/{connection_id}/unit" example="property_unit" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreatePropertyUnitRequest;
import to.unified.unified_java_sdk.models.operations.CreatePropertyUnitResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        CreatePropertyUnitRequest req = CreatePropertyUnitRequest.builder()
                .propertyUnit(PropertyUnit.builder()
                    .amenities(List.of(
                        "Dishwasher",
                        "In-unit laundry",
                        "Balcony"))
                    .bathrooms(3d)
                    .bedrooms(2d)
                    .createdAt(OffsetDateTime.parse("2022-05-30T23:01:41.452Z"))
                    .currency("USD")
                    .description("Conqueror optio vix fuga voveo.")
                    .floor("2")
                    .id("425f4537-6643-4703-b9e3-8be606ee01bd")
                    .imageUrls(List.of())
                    .isAvailable(false)
                    .marketRentAmount(3829d)
                    .metadata(List.of())
                    .name("1946")
                    .squareFeet(598d)
                    .status(PropertyUnitStatus.UNAVAILABLE)
                    .updatedAt(OffsetDateTime.parse("2026-04-24T11:08:55.807Z"))
                    .build())
                .connectionId("<id>")
                .build();

        CreatePropertyUnitResponse res = sdk.unit().createPropertyUnit()
                .request(req)
                .call();

        if (res.propertyUnit().isPresent()) {
            System.out.println(res.propertyUnit().get());
        }
    }
}
```

### Parameters

| Parameter                                                                         | Type                                                                              | Required                                                                          | Description                                                                       |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `request`                                                                         | [CreatePropertyUnitRequest](../../models/operations/CreatePropertyUnitRequest.md) | :heavy_check_mark:                                                                | The request object to use for the request.                                        |

### Response

**[CreatePropertyUnitResponse](../../models/operations/CreatePropertyUnitResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getPropertyUnit

Retrieves a single PropertyUnit by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="java" operationID="getPropertyUnit" method="get" path="/property/{connection_id}/unit/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetPropertyUnitRequest;
import to.unified.unified_java_sdk.models.operations.GetPropertyUnitResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetPropertyUnitRequest req = GetPropertyUnitRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        GetPropertyUnitResponse res = sdk.unit().getPropertyUnit()
                .request(req)
                .call();

        if (res.propertyUnit().isPresent()) {
            System.out.println(res.propertyUnit().get());
        }
    }
}
```

### Parameters

| Parameter                                                                   | Type                                                                        | Required                                                                    | Description                                                                 |
| --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `request`                                                                   | [GetPropertyUnitRequest](../../models/operations/GetPropertyUnitRequest.md) | :heavy_check_mark:                                                          | The request object to use for the request.                                  |

### Response

**[GetPropertyUnitResponse](../../models/operations/GetPropertyUnitResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listPropertyUnits

Returns a list of PropertyUnits. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="java" operationID="listPropertyUnits" method="get" path="/property/{connection_id}/unit" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListPropertyUnitsRequest;
import to.unified.unified_java_sdk.models.operations.ListPropertyUnitsResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListPropertyUnitsRequest req = ListPropertyUnitsRequest.builder()
                .connectionId("<id>")
                .build();

        ListPropertyUnitsResponse res = sdk.unit().listPropertyUnits()
                .request(req)
                .call();

        if (res.propertyUnits().isPresent()) {
            System.out.println(res.propertyUnits().get());
        }
    }
}
```

### Parameters

| Parameter                                                                       | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `request`                                                                       | [ListPropertyUnitsRequest](../../models/operations/ListPropertyUnitsRequest.md) | :heavy_check_mark:                                                              | The request object to use for the request.                                      |

### Response

**[ListPropertyUnitsResponse](../../models/operations/ListPropertyUnitsResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## patchPropertyUnit

Updates the PropertyUnit identified by `id`. Provide the unified PropertyUnit fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="patchPropertyUnit" method="patch" path="/property/{connection_id}/unit/{id}" example="property_unit" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.PatchPropertyUnitRequest;
import to.unified.unified_java_sdk.models.operations.PatchPropertyUnitResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        PatchPropertyUnitRequest req = PatchPropertyUnitRequest.builder()
                .propertyUnit(PropertyUnit.builder()
                    .amenities(List.of(
                        "Dishwasher",
                        "In-unit laundry",
                        "Balcony"))
                    .bathrooms(3d)
                    .bedrooms(2d)
                    .createdAt(OffsetDateTime.parse("2022-05-30T23:01:41.452Z"))
                    .currency("USD")
                    .description("Conqueror optio vix fuga voveo.")
                    .floor("2")
                    .id("8b1994ef-ca98-46b3-9297-c3347b44ea73")
                    .imageUrls(List.of())
                    .isAvailable(false)
                    .marketRentAmount(3829d)
                    .metadata(List.of())
                    .name("1946")
                    .squareFeet(598d)
                    .status(PropertyUnitStatus.UNAVAILABLE)
                    .updatedAt(OffsetDateTime.parse("2026-04-24T11:08:55.815Z"))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        PatchPropertyUnitResponse res = sdk.unit().patchPropertyUnit()
                .request(req)
                .call();

        if (res.propertyUnit().isPresent()) {
            System.out.println(res.propertyUnit().get());
        }
    }
}
```

### Parameters

| Parameter                                                                       | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `request`                                                                       | [PatchPropertyUnitRequest](../../models/operations/PatchPropertyUnitRequest.md) | :heavy_check_mark:                                                              | The request object to use for the request.                                      |

### Response

**[PatchPropertyUnitResponse](../../models/operations/PatchPropertyUnitResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## removePropertyUnit

Deletes the PropertyUnit identified by `id`.

### Example Usage

<!-- UsageSnippet language="java" operationID="removePropertyUnit" method="delete" path="/property/{connection_id}/unit/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.RemovePropertyUnitRequest;
import to.unified.unified_java_sdk.models.operations.RemovePropertyUnitResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        RemovePropertyUnitRequest req = RemovePropertyUnitRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        RemovePropertyUnitResponse res = sdk.unit().removePropertyUnit()
                .request(req)
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                         | Type                                                                              | Required                                                                          | Description                                                                       |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `request`                                                                         | [RemovePropertyUnitRequest](../../models/operations/RemovePropertyUnitRequest.md) | :heavy_check_mark:                                                                | The request object to use for the request.                                        |

### Response

**[RemovePropertyUnitResponse](../../models/operations/RemovePropertyUnitResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## updatePropertyUnit

Updates the PropertyUnit identified by `id`. Provide the unified PropertyUnit fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="updatePropertyUnit" method="put" path="/property/{connection_id}/unit/{id}" example="property_unit" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.UpdatePropertyUnitRequest;
import to.unified.unified_java_sdk.models.operations.UpdatePropertyUnitResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        UpdatePropertyUnitRequest req = UpdatePropertyUnitRequest.builder()
                .propertyUnit(PropertyUnit.builder()
                    .amenities(List.of(
                        "Dishwasher",
                        "In-unit laundry",
                        "Balcony"))
                    .bathrooms(3d)
                    .bedrooms(2d)
                    .createdAt(OffsetDateTime.parse("2022-05-30T23:01:41.452Z"))
                    .currency("USD")
                    .description("Conqueror optio vix fuga voveo.")
                    .floor("2")
                    .id("8b1994ef-ca98-46b3-9297-c3347b44ea73")
                    .imageUrls(List.of())
                    .isAvailable(false)
                    .marketRentAmount(3829d)
                    .metadata(List.of())
                    .name("1946")
                    .squareFeet(598d)
                    .status(PropertyUnitStatus.UNAVAILABLE)
                    .updatedAt(OffsetDateTime.parse("2026-04-24T11:08:55.815Z"))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        UpdatePropertyUnitResponse res = sdk.unit().updatePropertyUnit()
                .request(req)
                .call();

        if (res.propertyUnit().isPresent()) {
            System.out.println(res.propertyUnit().get());
        }
    }
}
```

### Parameters

| Parameter                                                                         | Type                                                                              | Required                                                                          | Description                                                                       |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `request`                                                                         | [UpdatePropertyUnitRequest](../../models/operations/UpdatePropertyUnitRequest.md) | :heavy_check_mark:                                                                | The request object to use for the request.                                        |

### Response

**[UpdatePropertyUnitResponse](../../models/operations/UpdatePropertyUnitResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |