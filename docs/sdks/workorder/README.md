# Workorder

## Overview

### Available Operations

* [createPropertyWorkorder](#createpropertyworkorder) - Create a workorder
* [getPropertyWorkorder](#getpropertyworkorder) - Retrieve a workorder
* [listPropertyWorkorders](#listpropertyworkorders) - List all workorders
* [patchPropertyWorkorder](#patchpropertyworkorder) - Update a workorder
* [removePropertyWorkorder](#removepropertyworkorder) - Remove a workorder
* [updatePropertyWorkorder](#updatepropertyworkorder) - Update a workorder

## createPropertyWorkorder

Creates a PropertyWorkorder. Provide the unified PropertyWorkorder fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyWorkorder.

### Example Usage

<!-- UsageSnippet language="java" operationID="createPropertyWorkorder" method="post" path="/property/{connection_id}/workorder" example="property_workorder" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreatePropertyWorkorderRequest;
import to.unified.unified_java_sdk.models.operations.CreatePropertyWorkorderResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        CreatePropertyWorkorderRequest req = CreatePropertyWorkorderRequest.builder()
                .propertyWorkorder(PropertyWorkorder.builder()
                    .category("General")
                    .completedAt(OffsetDateTime.parse("2021-12-16T00:43:28.216Z"))
                    .costAmount(1363d)
                    .createdAt(OffsetDateTime.parse("2020-02-29T13:01:14.602Z"))
                    .currency("USD")
                    .description("Substantia confido accommodo verumtamen valetudo numquam.")
                    .dueAt(OffsetDateTime.parse("2024-01-05T21:50:39.334Z"))
                    .id("251755b3-21fd-4ee1-99d8-9878699e95a8")
                    .isEntryPermitted(false)
                    .metadata(List.of())
                    .name("Broken dishwasher")
                    .priority(Priority.HIGH)
                    .scheduledAt(OffsetDateTime.parse("2024-01-02T03:43:37.840Z"))
                    .status(PropertyWorkorderStatus.COMPLETED)
                    .updatedAt(OffsetDateTime.parse("2020-11-29T05:03:16.052Z"))
                    .build())
                .connectionId("<id>")
                .build();

        CreatePropertyWorkorderResponse res = sdk.workorder().createPropertyWorkorder()
                .request(req)
                .call();

        if (res.propertyWorkorder().isPresent()) {
            System.out.println(res.propertyWorkorder().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                   | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `request`                                                                                   | [CreatePropertyWorkorderRequest](../../models/operations/CreatePropertyWorkorderRequest.md) | :heavy_check_mark:                                                                          | The request object to use for the request.                                                  |

### Response

**[CreatePropertyWorkorderResponse](../../models/operations/CreatePropertyWorkorderResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getPropertyWorkorder

Retrieves a single PropertyWorkorder by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="java" operationID="getPropertyWorkorder" method="get" path="/property/{connection_id}/workorder/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetPropertyWorkorderRequest;
import to.unified.unified_java_sdk.models.operations.GetPropertyWorkorderResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetPropertyWorkorderRequest req = GetPropertyWorkorderRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        GetPropertyWorkorderResponse res = sdk.workorder().getPropertyWorkorder()
                .request(req)
                .call();

        if (res.propertyWorkorder().isPresent()) {
            System.out.println(res.propertyWorkorder().get());
        }
    }
}
```

### Parameters

| Parameter                                                                             | Type                                                                                  | Required                                                                              | Description                                                                           |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `request`                                                                             | [GetPropertyWorkorderRequest](../../models/operations/GetPropertyWorkorderRequest.md) | :heavy_check_mark:                                                                    | The request object to use for the request.                                            |

### Response

**[GetPropertyWorkorderResponse](../../models/operations/GetPropertyWorkorderResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listPropertyWorkorders

Returns a list of PropertyWorkorders. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="java" operationID="listPropertyWorkorders" method="get" path="/property/{connection_id}/workorder" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListPropertyWorkordersRequest;
import to.unified.unified_java_sdk.models.operations.ListPropertyWorkordersResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListPropertyWorkordersRequest req = ListPropertyWorkordersRequest.builder()
                .connectionId("<id>")
                .build();

        ListPropertyWorkordersResponse res = sdk.workorder().listPropertyWorkorders()
                .request(req)
                .call();

        if (res.propertyWorkorders().isPresent()) {
            System.out.println(res.propertyWorkorders().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [ListPropertyWorkordersRequest](../../models/operations/ListPropertyWorkordersRequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[ListPropertyWorkordersResponse](../../models/operations/ListPropertyWorkordersResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## patchPropertyWorkorder

Updates the PropertyWorkorder identified by `id`. Provide the unified PropertyWorkorder fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="patchPropertyWorkorder" method="patch" path="/property/{connection_id}/workorder/{id}" example="property_workorder" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.PatchPropertyWorkorderRequest;
import to.unified.unified_java_sdk.models.operations.PatchPropertyWorkorderResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        PatchPropertyWorkorderRequest req = PatchPropertyWorkorderRequest.builder()
                .propertyWorkorder(PropertyWorkorder.builder()
                    .category("General")
                    .completedAt(OffsetDateTime.parse("2021-12-16T00:43:28.217Z"))
                    .costAmount(1363d)
                    .createdAt(OffsetDateTime.parse("2020-02-29T13:01:14.602Z"))
                    .currency("USD")
                    .description("Substantia confido accommodo verumtamen valetudo numquam.")
                    .dueAt(OffsetDateTime.parse("2024-01-05T21:50:39.334Z"))
                    .id("323448ab-eca8-4bf4-a05d-7f27800a8f85")
                    .isEntryPermitted(false)
                    .metadata(List.of())
                    .name("Broken dishwasher")
                    .priority(Priority.HIGH)
                    .scheduledAt(OffsetDateTime.parse("2024-01-02T03:43:37.840Z"))
                    .status(PropertyWorkorderStatus.COMPLETED)
                    .updatedAt(OffsetDateTime.parse("2020-11-29T05:03:16.053Z"))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        PatchPropertyWorkorderResponse res = sdk.workorder().patchPropertyWorkorder()
                .request(req)
                .call();

        if (res.propertyWorkorder().isPresent()) {
            System.out.println(res.propertyWorkorder().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [PatchPropertyWorkorderRequest](../../models/operations/PatchPropertyWorkorderRequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[PatchPropertyWorkorderResponse](../../models/operations/PatchPropertyWorkorderResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## removePropertyWorkorder

Deletes the PropertyWorkorder identified by `id`.

### Example Usage

<!-- UsageSnippet language="java" operationID="removePropertyWorkorder" method="delete" path="/property/{connection_id}/workorder/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.RemovePropertyWorkorderRequest;
import to.unified.unified_java_sdk.models.operations.RemovePropertyWorkorderResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        RemovePropertyWorkorderRequest req = RemovePropertyWorkorderRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        RemovePropertyWorkorderResponse res = sdk.workorder().removePropertyWorkorder()
                .request(req)
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                                   | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `request`                                                                                   | [RemovePropertyWorkorderRequest](../../models/operations/RemovePropertyWorkorderRequest.md) | :heavy_check_mark:                                                                          | The request object to use for the request.                                                  |

### Response

**[RemovePropertyWorkorderResponse](../../models/operations/RemovePropertyWorkorderResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## updatePropertyWorkorder

Updates the PropertyWorkorder identified by `id`. Provide the unified PropertyWorkorder fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="updatePropertyWorkorder" method="put" path="/property/{connection_id}/workorder/{id}" example="property_workorder" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.UpdatePropertyWorkorderRequest;
import to.unified.unified_java_sdk.models.operations.UpdatePropertyWorkorderResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        UpdatePropertyWorkorderRequest req = UpdatePropertyWorkorderRequest.builder()
                .propertyWorkorder(PropertyWorkorder.builder()
                    .category("General")
                    .completedAt(OffsetDateTime.parse("2021-12-16T00:43:28.217Z"))
                    .costAmount(1363d)
                    .createdAt(OffsetDateTime.parse("2020-02-29T13:01:14.602Z"))
                    .currency("USD")
                    .description("Substantia confido accommodo verumtamen valetudo numquam.")
                    .dueAt(OffsetDateTime.parse("2024-01-05T21:50:39.334Z"))
                    .id("323448ab-eca8-4bf4-a05d-7f27800a8f85")
                    .isEntryPermitted(false)
                    .metadata(List.of())
                    .name("Broken dishwasher")
                    .priority(Priority.HIGH)
                    .scheduledAt(OffsetDateTime.parse("2024-01-02T03:43:37.840Z"))
                    .status(PropertyWorkorderStatus.COMPLETED)
                    .updatedAt(OffsetDateTime.parse("2020-11-29T05:03:16.053Z"))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        UpdatePropertyWorkorderResponse res = sdk.workorder().updatePropertyWorkorder()
                .request(req)
                .call();

        if (res.propertyWorkorder().isPresent()) {
            System.out.println(res.propertyWorkorder().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                   | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `request`                                                                                   | [UpdatePropertyWorkorderRequest](../../models/operations/UpdatePropertyWorkorderRequest.md) | :heavy_check_mark:                                                                          | The request object to use for the request.                                                  |

### Response

**[UpdatePropertyWorkorderResponse](../../models/operations/UpdatePropertyWorkorderResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |