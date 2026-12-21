# Lease

## Overview

### Available Operations

* [createPropertyLease](#createpropertylease) - Create a lease
* [getPropertyLease](#getpropertylease) - Retrieve a lease
* [listPropertyLeases](#listpropertyleases) - List all leases
* [patchPropertyLease](#patchpropertylease) - Update a lease
* [removePropertyLease](#removepropertylease) - Remove a lease
* [updatePropertyLease](#updatepropertylease) - Update a lease

## createPropertyLease

Creates a PropertyLease. Provide the unified PropertyLease fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyLease.

### Example Usage

<!-- UsageSnippet language="java" operationID="createPropertyLease" method="post" path="/property/{connection_id}/lease" example="property_lease" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreatePropertyLeaseRequest;
import to.unified.unified_java_sdk.models.operations.CreatePropertyLeaseResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        CreatePropertyLeaseRequest req = CreatePropertyLeaseRequest.builder()
                .propertyLease(PropertyLease.builder()
                    .balanceAmount(0d)
                    .createdAt(OffsetDateTime.parse("2023-06-18T17:26:45.443Z"))
                    .currency("USD")
                    .endAt(OffsetDateTime.parse("2023-10-11T17:49:50.467Z"))
                    .id("f0f95c62-92ee-4a2d-b3f9-4e01b0bd8d06")
                    .isMonthToMonth(true)
                    .metadata(List.of())
                    .moveInAt(OffsetDateTime.parse("2022-10-11T17:49:50.467Z"))
                    .notes("Ascisco aliquam vulariter brevis amissio.")
                    .rentAmount(974d)
                    .startAt(OffsetDateTime.parse("2022-10-11T17:49:50.467Z"))
                    .status(PropertyLeaseStatus.ACTIVE)
                    .updatedAt(OffsetDateTime.parse("2024-01-26T20:04:56.611Z"))
                    .build())
                .connectionId("<id>")
                .build();

        CreatePropertyLeaseResponse res = sdk.lease().createPropertyLease()
                .request(req)
                .call();

        if (res.propertyLease().isPresent()) {
            System.out.println(res.propertyLease().get());
        }
    }
}
```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `request`                                                                           | [CreatePropertyLeaseRequest](../../models/operations/CreatePropertyLeaseRequest.md) | :heavy_check_mark:                                                                  | The request object to use for the request.                                          |

### Response

**[CreatePropertyLeaseResponse](../../models/operations/CreatePropertyLeaseResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getPropertyLease

Retrieves a single PropertyLease by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="java" operationID="getPropertyLease" method="get" path="/property/{connection_id}/lease/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetPropertyLeaseRequest;
import to.unified.unified_java_sdk.models.operations.GetPropertyLeaseResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetPropertyLeaseRequest req = GetPropertyLeaseRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        GetPropertyLeaseResponse res = sdk.lease().getPropertyLease()
                .request(req)
                .call();

        if (res.propertyLease().isPresent()) {
            System.out.println(res.propertyLease().get());
        }
    }
}
```

### Parameters

| Parameter                                                                     | Type                                                                          | Required                                                                      | Description                                                                   |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `request`                                                                     | [GetPropertyLeaseRequest](../../models/operations/GetPropertyLeaseRequest.md) | :heavy_check_mark:                                                            | The request object to use for the request.                                    |

### Response

**[GetPropertyLeaseResponse](../../models/operations/GetPropertyLeaseResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listPropertyLeases

Returns a list of PropertyLeases. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="java" operationID="listPropertyLeases" method="get" path="/property/{connection_id}/lease" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListPropertyLeasesRequest;
import to.unified.unified_java_sdk.models.operations.ListPropertyLeasesResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListPropertyLeasesRequest req = ListPropertyLeasesRequest.builder()
                .connectionId("<id>")
                .build();

        ListPropertyLeasesResponse res = sdk.lease().listPropertyLeases()
                .request(req)
                .call();

        if (res.propertyLeases().isPresent()) {
            System.out.println(res.propertyLeases().get());
        }
    }
}
```

### Parameters

| Parameter                                                                         | Type                                                                              | Required                                                                          | Description                                                                       |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `request`                                                                         | [ListPropertyLeasesRequest](../../models/operations/ListPropertyLeasesRequest.md) | :heavy_check_mark:                                                                | The request object to use for the request.                                        |

### Response

**[ListPropertyLeasesResponse](../../models/operations/ListPropertyLeasesResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## patchPropertyLease

Updates the PropertyLease identified by `id`. Provide the unified PropertyLease fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="patchPropertyLease" method="patch" path="/property/{connection_id}/lease/{id}" example="property_lease" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.PatchPropertyLeaseRequest;
import to.unified.unified_java_sdk.models.operations.PatchPropertyLeaseResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        PatchPropertyLeaseRequest req = PatchPropertyLeaseRequest.builder()
                .propertyLease(PropertyLease.builder()
                    .balanceAmount(0d)
                    .createdAt(OffsetDateTime.parse("2023-06-18T17:26:45.443Z"))
                    .currency("USD")
                    .endAt(OffsetDateTime.parse("2023-10-11T17:49:50.467Z"))
                    .id("1908cf4b-1e80-475c-a060-dbe43d7d9860")
                    .isMonthToMonth(true)
                    .metadata(List.of())
                    .moveInAt(OffsetDateTime.parse("2022-10-11T17:49:50.467Z"))
                    .notes("Ascisco aliquam vulariter brevis amissio.")
                    .rentAmount(974d)
                    .startAt(OffsetDateTime.parse("2022-10-11T17:49:50.467Z"))
                    .status(PropertyLeaseStatus.ACTIVE)
                    .updatedAt(OffsetDateTime.parse("2024-01-26T20:04:56.612Z"))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        PatchPropertyLeaseResponse res = sdk.lease().patchPropertyLease()
                .request(req)
                .call();

        if (res.propertyLease().isPresent()) {
            System.out.println(res.propertyLease().get());
        }
    }
}
```

### Parameters

| Parameter                                                                         | Type                                                                              | Required                                                                          | Description                                                                       |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `request`                                                                         | [PatchPropertyLeaseRequest](../../models/operations/PatchPropertyLeaseRequest.md) | :heavy_check_mark:                                                                | The request object to use for the request.                                        |

### Response

**[PatchPropertyLeaseResponse](../../models/operations/PatchPropertyLeaseResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## removePropertyLease

Deletes the PropertyLease identified by `id`.

### Example Usage

<!-- UsageSnippet language="java" operationID="removePropertyLease" method="delete" path="/property/{connection_id}/lease/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.RemovePropertyLeaseRequest;
import to.unified.unified_java_sdk.models.operations.RemovePropertyLeaseResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        RemovePropertyLeaseRequest req = RemovePropertyLeaseRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        RemovePropertyLeaseResponse res = sdk.lease().removePropertyLease()
                .request(req)
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `request`                                                                           | [RemovePropertyLeaseRequest](../../models/operations/RemovePropertyLeaseRequest.md) | :heavy_check_mark:                                                                  | The request object to use for the request.                                          |

### Response

**[RemovePropertyLeaseResponse](../../models/operations/RemovePropertyLeaseResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## updatePropertyLease

Updates the PropertyLease identified by `id`. Provide the unified PropertyLease fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="updatePropertyLease" method="put" path="/property/{connection_id}/lease/{id}" example="property_lease" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.UpdatePropertyLeaseRequest;
import to.unified.unified_java_sdk.models.operations.UpdatePropertyLeaseResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        UpdatePropertyLeaseRequest req = UpdatePropertyLeaseRequest.builder()
                .propertyLease(PropertyLease.builder()
                    .balanceAmount(0d)
                    .createdAt(OffsetDateTime.parse("2023-06-18T17:26:45.443Z"))
                    .currency("USD")
                    .endAt(OffsetDateTime.parse("2023-10-11T17:49:50.467Z"))
                    .id("1908cf4b-1e80-475c-a060-dbe43d7d9860")
                    .isMonthToMonth(true)
                    .metadata(List.of())
                    .moveInAt(OffsetDateTime.parse("2022-10-11T17:49:50.467Z"))
                    .notes("Ascisco aliquam vulariter brevis amissio.")
                    .rentAmount(974d)
                    .startAt(OffsetDateTime.parse("2022-10-11T17:49:50.467Z"))
                    .status(PropertyLeaseStatus.ACTIVE)
                    .updatedAt(OffsetDateTime.parse("2024-01-26T20:04:56.612Z"))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        UpdatePropertyLeaseResponse res = sdk.lease().updatePropertyLease()
                .request(req)
                .call();

        if (res.propertyLease().isPresent()) {
            System.out.println(res.propertyLease().get());
        }
    }
}
```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `request`                                                                           | [UpdatePropertyLeaseRequest](../../models/operations/UpdatePropertyLeaseRequest.md) | :heavy_check_mark:                                                                  | The request object to use for the request.                                          |

### Response

**[UpdatePropertyLeaseResponse](../../models/operations/UpdatePropertyLeaseResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |