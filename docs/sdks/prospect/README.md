# Prospect

## Overview

### Available Operations

* [createPropertyProspect](#createpropertyprospect) - Create a prospect
* [getPropertyProspect](#getpropertyprospect) - Retrieve a prospect
* [listPropertyProspects](#listpropertyprospects) - List all prospects
* [patchPropertyProspect](#patchpropertyprospect) - Update a prospect
* [removePropertyProspect](#removepropertyprospect) - Remove a prospect
* [updatePropertyProspect](#updatepropertyprospect) - Update a prospect

## createPropertyProspect

Creates a PropertyProspect. Provide the unified PropertyProspect fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyProspect.

### Example Usage

<!-- UsageSnippet language="java" operationID="createPropertyProspect" method="post" path="/property/{connection_id}/prospect" example="property_prospect" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreatePropertyProspectRequest;
import to.unified.unified_java_sdk.models.operations.CreatePropertyProspectResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        CreatePropertyProspectRequest req = CreatePropertyProspectRequest.builder()
                .propertyProspect(PropertyProspect.builder()
                    .createdAt(OffsetDateTime.parse("2020-10-31T22:28:29.008Z"))
                    .currency("USD")
                    .desiredMoveInAt(OffsetDateTime.parse("2024-01-28T11:44:15.995Z"))
                    .emails(List.of(
                        PropertyEmail.builder()
                            .email("kristian.howe@outlook.com")
                            .type(PropertyEmailType.HOME)
                            .build()))
                    .firstName("Kristian")
                    .id("aa7f4573-7899-4370-b699-9520c406d1d4")
                    .lastName("Howe")
                    .maxRentAmount(1113d)
                    .metadata(List.of())
                    .name("Kristian Howe")
                    .source("Walk-in")
                    .status(PropertyProspectStatus.LEASED)
                    .telephones(List.of(
                        PropertyTelephone.builder()
                            .telephone("+12616412510")
                            .type(PropertyTelephoneType.MOBILE)
                            .build()))
                    .updatedAt(OffsetDateTime.parse("2026-11-16T15:34:52.516Z"))
                    .build())
                .connectionId("<id>")
                .build();

        CreatePropertyProspectResponse res = sdk.prospect().createPropertyProspect()
                .request(req)
                .call();

        if (res.propertyProspect().isPresent()) {
            System.out.println(res.propertyProspect().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [CreatePropertyProspectRequest](../../models/operations/CreatePropertyProspectRequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[CreatePropertyProspectResponse](../../models/operations/CreatePropertyProspectResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getPropertyProspect

Retrieves a single PropertyProspect by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="java" operationID="getPropertyProspect" method="get" path="/property/{connection_id}/prospect/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetPropertyProspectRequest;
import to.unified.unified_java_sdk.models.operations.GetPropertyProspectResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetPropertyProspectRequest req = GetPropertyProspectRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        GetPropertyProspectResponse res = sdk.prospect().getPropertyProspect()
                .request(req)
                .call();

        if (res.propertyProspect().isPresent()) {
            System.out.println(res.propertyProspect().get());
        }
    }
}
```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `request`                                                                           | [GetPropertyProspectRequest](../../models/operations/GetPropertyProspectRequest.md) | :heavy_check_mark:                                                                  | The request object to use for the request.                                          |

### Response

**[GetPropertyProspectResponse](../../models/operations/GetPropertyProspectResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listPropertyProspects

Returns a list of PropertyProspects. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="java" operationID="listPropertyProspects" method="get" path="/property/{connection_id}/prospect" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListPropertyProspectsRequest;
import to.unified.unified_java_sdk.models.operations.ListPropertyProspectsResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListPropertyProspectsRequest req = ListPropertyProspectsRequest.builder()
                .connectionId("<id>")
                .build();

        ListPropertyProspectsResponse res = sdk.prospect().listPropertyProspects()
                .request(req)
                .call();

        if (res.propertyProspects().isPresent()) {
            System.out.println(res.propertyProspects().get());
        }
    }
}
```

### Parameters

| Parameter                                                                               | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `request`                                                                               | [ListPropertyProspectsRequest](../../models/operations/ListPropertyProspectsRequest.md) | :heavy_check_mark:                                                                      | The request object to use for the request.                                              |

### Response

**[ListPropertyProspectsResponse](../../models/operations/ListPropertyProspectsResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## patchPropertyProspect

Updates the PropertyProspect identified by `id`. Provide the unified PropertyProspect fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="patchPropertyProspect" method="patch" path="/property/{connection_id}/prospect/{id}" example="property_prospect" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.PatchPropertyProspectRequest;
import to.unified.unified_java_sdk.models.operations.PatchPropertyProspectResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        PatchPropertyProspectRequest req = PatchPropertyProspectRequest.builder()
                .propertyProspect(PropertyProspect.builder()
                    .createdAt(OffsetDateTime.parse("2020-10-31T22:28:29.008Z"))
                    .currency("USD")
                    .desiredMoveInAt(OffsetDateTime.parse("2024-01-28T11:44:15.995Z"))
                    .emails(List.of(
                        PropertyEmail.builder()
                            .email("kristian.howe@outlook.com")
                            .type(PropertyEmailType.HOME)
                            .build()))
                    .firstName("Kristian")
                    .id("69084f82-88c1-410a-b777-d7d2cadf7300")
                    .lastName("Howe")
                    .maxRentAmount(1113d)
                    .metadata(List.of())
                    .name("Kristian Howe")
                    .source("Walk-in")
                    .status(PropertyProspectStatus.LEASED)
                    .telephones(List.of(
                        PropertyTelephone.builder()
                            .telephone("+12616412510")
                            .type(PropertyTelephoneType.MOBILE)
                            .build()))
                    .updatedAt(OffsetDateTime.parse("2026-11-16T15:34:52.522Z"))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        PatchPropertyProspectResponse res = sdk.prospect().patchPropertyProspect()
                .request(req)
                .call();

        if (res.propertyProspect().isPresent()) {
            System.out.println(res.propertyProspect().get());
        }
    }
}
```

### Parameters

| Parameter                                                                               | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `request`                                                                               | [PatchPropertyProspectRequest](../../models/operations/PatchPropertyProspectRequest.md) | :heavy_check_mark:                                                                      | The request object to use for the request.                                              |

### Response

**[PatchPropertyProspectResponse](../../models/operations/PatchPropertyProspectResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## removePropertyProspect

Deletes the PropertyProspect identified by `id`.

### Example Usage

<!-- UsageSnippet language="java" operationID="removePropertyProspect" method="delete" path="/property/{connection_id}/prospect/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.RemovePropertyProspectRequest;
import to.unified.unified_java_sdk.models.operations.RemovePropertyProspectResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        RemovePropertyProspectRequest req = RemovePropertyProspectRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        RemovePropertyProspectResponse res = sdk.prospect().removePropertyProspect()
                .request(req)
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [RemovePropertyProspectRequest](../../models/operations/RemovePropertyProspectRequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[RemovePropertyProspectResponse](../../models/operations/RemovePropertyProspectResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## updatePropertyProspect

Updates the PropertyProspect identified by `id`. Provide the unified PropertyProspect fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="updatePropertyProspect" method="put" path="/property/{connection_id}/prospect/{id}" example="property_prospect" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.UpdatePropertyProspectRequest;
import to.unified.unified_java_sdk.models.operations.UpdatePropertyProspectResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        UpdatePropertyProspectRequest req = UpdatePropertyProspectRequest.builder()
                .propertyProspect(PropertyProspect.builder()
                    .createdAt(OffsetDateTime.parse("2020-10-31T22:28:29.008Z"))
                    .currency("USD")
                    .desiredMoveInAt(OffsetDateTime.parse("2024-01-28T11:44:15.995Z"))
                    .emails(List.of(
                        PropertyEmail.builder()
                            .email("kristian.howe@outlook.com")
                            .type(PropertyEmailType.HOME)
                            .build()))
                    .firstName("Kristian")
                    .id("69084f82-88c1-410a-b777-d7d2cadf7300")
                    .lastName("Howe")
                    .maxRentAmount(1113d)
                    .metadata(List.of())
                    .name("Kristian Howe")
                    .source("Walk-in")
                    .status(PropertyProspectStatus.LEASED)
                    .telephones(List.of(
                        PropertyTelephone.builder()
                            .telephone("+12616412510")
                            .type(PropertyTelephoneType.MOBILE)
                            .build()))
                    .updatedAt(OffsetDateTime.parse("2026-11-16T15:34:52.522Z"))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        UpdatePropertyProspectResponse res = sdk.prospect().updatePropertyProspect()
                .request(req)
                .call();

        if (res.propertyProspect().isPresent()) {
            System.out.println(res.propertyProspect().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [UpdatePropertyProspectRequest](../../models/operations/UpdatePropertyProspectRequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[UpdatePropertyProspectResponse](../../models/operations/UpdatePropertyProspectResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |