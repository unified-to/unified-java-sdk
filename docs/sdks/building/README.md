# Building

## Overview

### Available Operations

* [createPropertyBuilding](#createpropertybuilding) - Create a building
* [getPropertyBuilding](#getpropertybuilding) - Retrieve a building
* [listPropertyBuildings](#listpropertybuildings) - List all buildings
* [patchPropertyBuilding](#patchpropertybuilding) - Update a building
* [removePropertyBuilding](#removepropertybuilding) - Remove a building
* [updatePropertyBuilding](#updatepropertybuilding) - Update a building

## createPropertyBuilding

Creates a PropertyBuilding. Provide the unified PropertyBuilding fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyBuilding.

### Example Usage

<!-- UsageSnippet language="java" operationID="createPropertyBuilding" method="post" path="/property/{connection_id}/building" example="property_building" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreatePropertyBuildingRequest;
import to.unified.unified_java_sdk.models.operations.CreatePropertyBuildingResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        CreatePropertyBuildingRequest req = CreatePropertyBuildingRequest.builder()
                .propertyBuilding(PropertyBuilding.builder()
                    .address(PropertyPropertyBuildingAddress.builder()
                        .address1("29067 West Street")
                        .city("West Noemy")
                        .country("United States")
                        .countryCode("US")
                        .postalCode("72912-3359")
                        .region("Arkansas")
                        .regionCode("NJ")
                        .build())
                    .createdAt(OffsetDateTime.parse("2023-05-07T18:53:59.761Z"))
                    .description("Auctus asporto deserunt uredo vae adsidue mollitia laboriosam temeritas cerno. Venustas maiores consectetur. Cito somnus provident.")
                    .emails(List.of(
                        PropertyEmail.builder()
                            .email("Nathan_Walter@gmail.com")
                            .type(PropertyEmailType.WORK)
                            .build()))
                    .id("1ea70d06-05eb-4c7a-a242-4c3091fe9b69")
                    .imageUrls(List.of(
                        "https://picsum.photos/seed/iKwTH/3933/54"))
                    .isActive(false)
                    .latitude(-57.9167)
                    .longitude(167.1389)
                    .metadata(List.of())
                    .name("Murphy Ways Lofts")
                    .telephones(List.of(
                        PropertyTelephone.builder()
                            .telephone("+19309710348")
                            .type(PropertyTelephoneType.WORK)
                            .build()))
                    .timezone("America/Los_Angeles")
                    .type(PropertyBuildingType.STUDENT)
                    .unitCount(132d)
                    .updatedAt(OffsetDateTime.parse("2026-10-08T13:58:14.865Z"))
                    .yearBuilt(1963d)
                    .build())
                .connectionId("<id>")
                .build();

        CreatePropertyBuildingResponse res = sdk.building().createPropertyBuilding()
                .request(req)
                .call();

        if (res.propertyBuilding().isPresent()) {
            System.out.println(res.propertyBuilding().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [CreatePropertyBuildingRequest](../../models/operations/CreatePropertyBuildingRequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[CreatePropertyBuildingResponse](../../models/operations/CreatePropertyBuildingResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getPropertyBuilding

Retrieves a single PropertyBuilding by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="java" operationID="getPropertyBuilding" method="get" path="/property/{connection_id}/building/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetPropertyBuildingRequest;
import to.unified.unified_java_sdk.models.operations.GetPropertyBuildingResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetPropertyBuildingRequest req = GetPropertyBuildingRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        GetPropertyBuildingResponse res = sdk.building().getPropertyBuilding()
                .request(req)
                .call();

        if (res.propertyBuilding().isPresent()) {
            System.out.println(res.propertyBuilding().get());
        }
    }
}
```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `request`                                                                           | [GetPropertyBuildingRequest](../../models/operations/GetPropertyBuildingRequest.md) | :heavy_check_mark:                                                                  | The request object to use for the request.                                          |

### Response

**[GetPropertyBuildingResponse](../../models/operations/GetPropertyBuildingResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listPropertyBuildings

Returns a list of PropertyBuildings. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="java" operationID="listPropertyBuildings" method="get" path="/property/{connection_id}/building" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListPropertyBuildingsRequest;
import to.unified.unified_java_sdk.models.operations.ListPropertyBuildingsResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListPropertyBuildingsRequest req = ListPropertyBuildingsRequest.builder()
                .connectionId("<id>")
                .build();

        ListPropertyBuildingsResponse res = sdk.building().listPropertyBuildings()
                .request(req)
                .call();

        if (res.propertyBuildings().isPresent()) {
            System.out.println(res.propertyBuildings().get());
        }
    }
}
```

### Parameters

| Parameter                                                                               | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `request`                                                                               | [ListPropertyBuildingsRequest](../../models/operations/ListPropertyBuildingsRequest.md) | :heavy_check_mark:                                                                      | The request object to use for the request.                                              |

### Response

**[ListPropertyBuildingsResponse](../../models/operations/ListPropertyBuildingsResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## patchPropertyBuilding

Updates the PropertyBuilding identified by `id`. Provide the unified PropertyBuilding fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="patchPropertyBuilding" method="patch" path="/property/{connection_id}/building/{id}" example="property_building" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.PatchPropertyBuildingRequest;
import to.unified.unified_java_sdk.models.operations.PatchPropertyBuildingResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        PatchPropertyBuildingRequest req = PatchPropertyBuildingRequest.builder()
                .propertyBuilding(PropertyBuilding.builder()
                    .address(PropertyPropertyBuildingAddress.builder()
                        .address1("29067 West Street")
                        .city("West Noemy")
                        .country("United States")
                        .countryCode("US")
                        .postalCode("72912-3359")
                        .region("Arkansas")
                        .regionCode("NJ")
                        .build())
                    .createdAt(OffsetDateTime.parse("2023-05-07T18:53:59.761Z"))
                    .description("Auctus asporto deserunt uredo vae adsidue mollitia laboriosam temeritas cerno. Venustas maiores consectetur. Cito somnus provident.")
                    .emails(List.of(
                        PropertyEmail.builder()
                            .email("Nathan_Walter@gmail.com")
                            .type(PropertyEmailType.WORK)
                            .build()))
                    .id("0d2cada6-ac99-4ef4-bb45-0e2a2960eb6a")
                    .imageUrls(List.of(
                        "https://picsum.photos/seed/iKwTH/3933/54"))
                    .isActive(false)
                    .latitude(-57.9167)
                    .longitude(167.1389)
                    .metadata(List.of())
                    .name("Murphy Ways Lofts")
                    .telephones(List.of(
                        PropertyTelephone.builder()
                            .telephone("+19309710348")
                            .type(PropertyTelephoneType.WORK)
                            .build()))
                    .timezone("America/Los_Angeles")
                    .type(PropertyBuildingType.STUDENT)
                    .unitCount(132d)
                    .updatedAt(OffsetDateTime.parse("2026-10-08T13:58:14.871Z"))
                    .yearBuilt(1963d)
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        PatchPropertyBuildingResponse res = sdk.building().patchPropertyBuilding()
                .request(req)
                .call();

        if (res.propertyBuilding().isPresent()) {
            System.out.println(res.propertyBuilding().get());
        }
    }
}
```

### Parameters

| Parameter                                                                               | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `request`                                                                               | [PatchPropertyBuildingRequest](../../models/operations/PatchPropertyBuildingRequest.md) | :heavy_check_mark:                                                                      | The request object to use for the request.                                              |

### Response

**[PatchPropertyBuildingResponse](../../models/operations/PatchPropertyBuildingResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## removePropertyBuilding

Deletes the PropertyBuilding identified by `id`.

### Example Usage

<!-- UsageSnippet language="java" operationID="removePropertyBuilding" method="delete" path="/property/{connection_id}/building/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.RemovePropertyBuildingRequest;
import to.unified.unified_java_sdk.models.operations.RemovePropertyBuildingResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        RemovePropertyBuildingRequest req = RemovePropertyBuildingRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        RemovePropertyBuildingResponse res = sdk.building().removePropertyBuilding()
                .request(req)
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [RemovePropertyBuildingRequest](../../models/operations/RemovePropertyBuildingRequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[RemovePropertyBuildingResponse](../../models/operations/RemovePropertyBuildingResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## updatePropertyBuilding

Updates the PropertyBuilding identified by `id`. Provide the unified PropertyBuilding fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="updatePropertyBuilding" method="put" path="/property/{connection_id}/building/{id}" example="property_building" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.UpdatePropertyBuildingRequest;
import to.unified.unified_java_sdk.models.operations.UpdatePropertyBuildingResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        UpdatePropertyBuildingRequest req = UpdatePropertyBuildingRequest.builder()
                .propertyBuilding(PropertyBuilding.builder()
                    .address(PropertyPropertyBuildingAddress.builder()
                        .address1("29067 West Street")
                        .city("West Noemy")
                        .country("United States")
                        .countryCode("US")
                        .postalCode("72912-3359")
                        .region("Arkansas")
                        .regionCode("NJ")
                        .build())
                    .createdAt(OffsetDateTime.parse("2023-05-07T18:53:59.761Z"))
                    .description("Auctus asporto deserunt uredo vae adsidue mollitia laboriosam temeritas cerno. Venustas maiores consectetur. Cito somnus provident.")
                    .emails(List.of(
                        PropertyEmail.builder()
                            .email("Nathan_Walter@gmail.com")
                            .type(PropertyEmailType.WORK)
                            .build()))
                    .id("0d2cada6-ac99-4ef4-bb45-0e2a2960eb6a")
                    .imageUrls(List.of(
                        "https://picsum.photos/seed/iKwTH/3933/54"))
                    .isActive(false)
                    .latitude(-57.9167)
                    .longitude(167.1389)
                    .metadata(List.of())
                    .name("Murphy Ways Lofts")
                    .telephones(List.of(
                        PropertyTelephone.builder()
                            .telephone("+19309710348")
                            .type(PropertyTelephoneType.WORK)
                            .build()))
                    .timezone("America/Los_Angeles")
                    .type(PropertyBuildingType.STUDENT)
                    .unitCount(132d)
                    .updatedAt(OffsetDateTime.parse("2026-10-08T13:58:14.871Z"))
                    .yearBuilt(1963d)
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        UpdatePropertyBuildingResponse res = sdk.building().updatePropertyBuilding()
                .request(req)
                .call();

        if (res.propertyBuilding().isPresent()) {
            System.out.println(res.propertyBuilding().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [UpdatePropertyBuildingRequest](../../models/operations/UpdatePropertyBuildingRequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[UpdatePropertyBuildingResponse](../../models/operations/UpdatePropertyBuildingResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |