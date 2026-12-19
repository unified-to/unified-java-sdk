# Service

## Overview

### Available Operations

* [createComputeService](#createcomputeservice) - Create a service
* [getComputeService](#getcomputeservice) - Retrieve a service
* [listComputeServices](#listcomputeservices) - List all services
* [patchComputeService](#patchcomputeservice) - Update a service
* [removeComputeService](#removecomputeservice) - Remove a service
* [updateComputeService](#updatecomputeservice) - Update a service

## createComputeService

Creates a ComputeService. Provide the unified ComputeService fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created ComputeService.

### Example Usage

<!-- UsageSnippet language="java" operationID="createComputeService" method="post" path="/compute/{connection_id}/service" example="compute_service" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreateComputeServiceRequest;
import to.unified.unified_java_sdk.models.operations.CreateComputeServiceResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        CreateComputeServiceRequest req = CreateComputeServiceRequest.builder()
                .computeService(ComputeService.builder()
                    .branch("main")
                    .buildCommand("npm run build")
                    .createdAt(OffsetDateTime.parse("2023-10-04T02:06:29.391Z"))
                    .id("3a686003-1923-4e00-bdfa-18c631f7bbad")
                    .instanceCount(6d)
                    .maxInstanceCount(6d)
                    .metadata(List.of())
                    .minInstanceCount(1d)
                    .name("infatuated-operating")
                    .projectIdentifier("vPfiw4BdJh")
                    .repoUrl("https://github.com/Alexie.Bartoletti/infatuated-operating")
                    .runtime("python")
                    .status(ComputeServiceStatus.SUSPENDED)
                    .type(ComputeServiceType.OTHER)
                    .updatedAt(OffsetDateTime.parse("2025-05-03T18:12:54.157Z"))
                    .url("https://infatuated-operating.warlike-publication.name")
                    .build())
                .connectionId("<id>")
                .build();

        CreateComputeServiceResponse res = sdk.service().createComputeService()
                .request(req)
                .call();

        if (res.computeService().isPresent()) {
            System.out.println(res.computeService().get());
        }
    }
}
```

### Parameters

| Parameter                                                                             | Type                                                                                  | Required                                                                              | Description                                                                           |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `request`                                                                             | [CreateComputeServiceRequest](../../models/operations/CreateComputeServiceRequest.md) | :heavy_check_mark:                                                                    | The request object to use for the request.                                            |

### Response

**[CreateComputeServiceResponse](../../models/operations/CreateComputeServiceResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getComputeService

Retrieves a single ComputeService by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="java" operationID="getComputeService" method="get" path="/compute/{connection_id}/service/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetComputeServiceRequest;
import to.unified.unified_java_sdk.models.operations.GetComputeServiceResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetComputeServiceRequest req = GetComputeServiceRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        GetComputeServiceResponse res = sdk.service().getComputeService()
                .request(req)
                .call();

        if (res.computeService().isPresent()) {
            System.out.println(res.computeService().get());
        }
    }
}
```

### Parameters

| Parameter                                                                       | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `request`                                                                       | [GetComputeServiceRequest](../../models/operations/GetComputeServiceRequest.md) | :heavy_check_mark:                                                              | The request object to use for the request.                                      |

### Response

**[GetComputeServiceResponse](../../models/operations/GetComputeServiceResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listComputeServices

Returns a list of ComputeServices. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="java" operationID="listComputeServices" method="get" path="/compute/{connection_id}/service" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListComputeServicesRequest;
import to.unified.unified_java_sdk.models.operations.ListComputeServicesResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListComputeServicesRequest req = ListComputeServicesRequest.builder()
                .connectionId("<id>")
                .build();

        ListComputeServicesResponse res = sdk.service().listComputeServices()
                .request(req)
                .call();

        if (res.computeServices().isPresent()) {
            System.out.println(res.computeServices().get());
        }
    }
}
```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `request`                                                                           | [ListComputeServicesRequest](../../models/operations/ListComputeServicesRequest.md) | :heavy_check_mark:                                                                  | The request object to use for the request.                                          |

### Response

**[ListComputeServicesResponse](../../models/operations/ListComputeServicesResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## patchComputeService

Updates the ComputeService identified by `id`. Provide the unified ComputeService fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="patchComputeService" method="patch" path="/compute/{connection_id}/service/{id}" example="compute_service" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.PatchComputeServiceRequest;
import to.unified.unified_java_sdk.models.operations.PatchComputeServiceResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        PatchComputeServiceRequest req = PatchComputeServiceRequest.builder()
                .computeService(ComputeService.builder()
                    .branch("main")
                    .buildCommand("npm run build")
                    .createdAt(OffsetDateTime.parse("2023-10-04T02:06:29.391Z"))
                    .id("7227b4a0-80df-448c-85c2-a764df16a4cd")
                    .instanceCount(6d)
                    .maxInstanceCount(6d)
                    .metadata(List.of())
                    .minInstanceCount(1d)
                    .name("infatuated-operating")
                    .projectIdentifier("vPfiw4BdJh")
                    .repoUrl("https://github.com/Alexie.Bartoletti/infatuated-operating")
                    .runtime("python")
                    .status(ComputeServiceStatus.SUSPENDED)
                    .type(ComputeServiceType.OTHER)
                    .updatedAt(OffsetDateTime.parse("2025-05-03T18:12:54.162Z"))
                    .url("https://infatuated-operating.warlike-publication.name")
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        PatchComputeServiceResponse res = sdk.service().patchComputeService()
                .request(req)
                .call();

        if (res.computeService().isPresent()) {
            System.out.println(res.computeService().get());
        }
    }
}
```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `request`                                                                           | [PatchComputeServiceRequest](../../models/operations/PatchComputeServiceRequest.md) | :heavy_check_mark:                                                                  | The request object to use for the request.                                          |

### Response

**[PatchComputeServiceResponse](../../models/operations/PatchComputeServiceResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## removeComputeService

Deletes the ComputeService identified by `id`.

### Example Usage

<!-- UsageSnippet language="java" operationID="removeComputeService" method="delete" path="/compute/{connection_id}/service/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.RemoveComputeServiceRequest;
import to.unified.unified_java_sdk.models.operations.RemoveComputeServiceResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        RemoveComputeServiceRequest req = RemoveComputeServiceRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        RemoveComputeServiceResponse res = sdk.service().removeComputeService()
                .request(req)
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                             | Type                                                                                  | Required                                                                              | Description                                                                           |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `request`                                                                             | [RemoveComputeServiceRequest](../../models/operations/RemoveComputeServiceRequest.md) | :heavy_check_mark:                                                                    | The request object to use for the request.                                            |

### Response

**[RemoveComputeServiceResponse](../../models/operations/RemoveComputeServiceResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## updateComputeService

Updates the ComputeService identified by `id`. Provide the unified ComputeService fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="updateComputeService" method="put" path="/compute/{connection_id}/service/{id}" example="compute_service" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.UpdateComputeServiceRequest;
import to.unified.unified_java_sdk.models.operations.UpdateComputeServiceResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        UpdateComputeServiceRequest req = UpdateComputeServiceRequest.builder()
                .computeService(ComputeService.builder()
                    .branch("main")
                    .buildCommand("npm run build")
                    .createdAt(OffsetDateTime.parse("2023-10-04T02:06:29.391Z"))
                    .id("7227b4a0-80df-448c-85c2-a764df16a4cd")
                    .instanceCount(6d)
                    .maxInstanceCount(6d)
                    .metadata(List.of())
                    .minInstanceCount(1d)
                    .name("infatuated-operating")
                    .projectIdentifier("vPfiw4BdJh")
                    .repoUrl("https://github.com/Alexie.Bartoletti/infatuated-operating")
                    .runtime("python")
                    .status(ComputeServiceStatus.SUSPENDED)
                    .type(ComputeServiceType.OTHER)
                    .updatedAt(OffsetDateTime.parse("2025-05-03T18:12:54.162Z"))
                    .url("https://infatuated-operating.warlike-publication.name")
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        UpdateComputeServiceResponse res = sdk.service().updateComputeService()
                .request(req)
                .call();

        if (res.computeService().isPresent()) {
            System.out.println(res.computeService().get());
        }
    }
}
```

### Parameters

| Parameter                                                                             | Type                                                                                  | Required                                                                              | Description                                                                           |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `request`                                                                             | [UpdateComputeServiceRequest](../../models/operations/UpdateComputeServiceRequest.md) | :heavy_check_mark:                                                                    | The request object to use for the request.                                            |

### Response

**[UpdateComputeServiceResponse](../../models/operations/UpdateComputeServiceResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |