# Key

## Overview

### Available Operations

* [createComputeKey](#createcomputekey) - Create a key
* [getComputeKey](#getcomputekey) - Retrieve a key
* [listComputeKeys](#listcomputekeys) - List all keys
* [patchComputeKey](#patchcomputekey) - Update a key
* [removeComputeKey](#removecomputekey) - Remove a key
* [updateComputeKey](#updatecomputekey) - Update a key

## createComputeKey

Creates a ComputeKey. Provide the unified ComputeKey fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created ComputeKey.

### Example Usage

<!-- UsageSnippet language="java" operationID="createComputeKey" method="post" path="/compute/{connection_id}/key" example="compute_key" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreateComputeKeyRequest;
import to.unified.unified_java_sdk.models.operations.CreateComputeKeyResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        CreateComputeKeyRequest req = CreateComputeKeyRequest.builder()
                .computeKey(ComputeKey.builder()
                    .createdAt(OffsetDateTime.parse("2023-08-19T14:31:46.492Z"))
                    .id("ec026c24-201f-46d0-b675-c0060ff7474a")
                    .metadata(List.of())
                    .name("huels-secret")
                    .type(ComputeKeyType.SECRET)
                    .updatedAt(OffsetDateTime.parse("2024-10-28T10:53:57.569Z"))
                    .build())
                .connectionId("<id>")
                .build();

        CreateComputeKeyResponse res = sdk.key().createComputeKey()
                .request(req)
                .call();

        if (res.computeKey().isPresent()) {
            System.out.println(res.computeKey().get());
        }
    }
}
```

### Parameters

| Parameter                                                                     | Type                                                                          | Required                                                                      | Description                                                                   |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `request`                                                                     | [CreateComputeKeyRequest](../../models/operations/CreateComputeKeyRequest.md) | :heavy_check_mark:                                                            | The request object to use for the request.                                    |

### Response

**[CreateComputeKeyResponse](../../models/operations/CreateComputeKeyResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getComputeKey

Retrieves a single ComputeKey by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="java" operationID="getComputeKey" method="get" path="/compute/{connection_id}/key/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetComputeKeyRequest;
import to.unified.unified_java_sdk.models.operations.GetComputeKeyResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetComputeKeyRequest req = GetComputeKeyRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        GetComputeKeyResponse res = sdk.key().getComputeKey()
                .request(req)
                .call();

        if (res.computeKey().isPresent()) {
            System.out.println(res.computeKey().get());
        }
    }
}
```

### Parameters

| Parameter                                                               | Type                                                                    | Required                                                                | Description                                                             |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `request`                                                               | [GetComputeKeyRequest](../../models/operations/GetComputeKeyRequest.md) | :heavy_check_mark:                                                      | The request object to use for the request.                              |

### Response

**[GetComputeKeyResponse](../../models/operations/GetComputeKeyResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listComputeKeys

Returns a list of ComputeKeys. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="java" operationID="listComputeKeys" method="get" path="/compute/{connection_id}/key" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListComputeKeysRequest;
import to.unified.unified_java_sdk.models.operations.ListComputeKeysResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListComputeKeysRequest req = ListComputeKeysRequest.builder()
                .connectionId("<id>")
                .build();

        ListComputeKeysResponse res = sdk.key().listComputeKeys()
                .request(req)
                .call();

        if (res.computeKeys().isPresent()) {
            System.out.println(res.computeKeys().get());
        }
    }
}
```

### Parameters

| Parameter                                                                   | Type                                                                        | Required                                                                    | Description                                                                 |
| --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `request`                                                                   | [ListComputeKeysRequest](../../models/operations/ListComputeKeysRequest.md) | :heavy_check_mark:                                                          | The request object to use for the request.                                  |

### Response

**[ListComputeKeysResponse](../../models/operations/ListComputeKeysResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## patchComputeKey

Updates the ComputeKey identified by `id`. Provide the unified ComputeKey fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="patchComputeKey" method="patch" path="/compute/{connection_id}/key/{id}" example="compute_key" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.PatchComputeKeyRequest;
import to.unified.unified_java_sdk.models.operations.PatchComputeKeyResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        PatchComputeKeyRequest req = PatchComputeKeyRequest.builder()
                .computeKey(ComputeKey.builder()
                    .createdAt(OffsetDateTime.parse("2023-08-19T14:31:46.492Z"))
                    .id("34fc392b-ed73-4d72-84b9-7d5533227999")
                    .metadata(List.of())
                    .name("huels-secret")
                    .type(ComputeKeyType.SECRET)
                    .updatedAt(OffsetDateTime.parse("2024-10-28T10:53:57.570Z"))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        PatchComputeKeyResponse res = sdk.key().patchComputeKey()
                .request(req)
                .call();

        if (res.computeKey().isPresent()) {
            System.out.println(res.computeKey().get());
        }
    }
}
```

### Parameters

| Parameter                                                                   | Type                                                                        | Required                                                                    | Description                                                                 |
| --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `request`                                                                   | [PatchComputeKeyRequest](../../models/operations/PatchComputeKeyRequest.md) | :heavy_check_mark:                                                          | The request object to use for the request.                                  |

### Response

**[PatchComputeKeyResponse](../../models/operations/PatchComputeKeyResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## removeComputeKey

Deletes the ComputeKey identified by `id`.

### Example Usage

<!-- UsageSnippet language="java" operationID="removeComputeKey" method="delete" path="/compute/{connection_id}/key/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.RemoveComputeKeyRequest;
import to.unified.unified_java_sdk.models.operations.RemoveComputeKeyResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        RemoveComputeKeyRequest req = RemoveComputeKeyRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        RemoveComputeKeyResponse res = sdk.key().removeComputeKey()
                .request(req)
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                     | Type                                                                          | Required                                                                      | Description                                                                   |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `request`                                                                     | [RemoveComputeKeyRequest](../../models/operations/RemoveComputeKeyRequest.md) | :heavy_check_mark:                                                            | The request object to use for the request.                                    |

### Response

**[RemoveComputeKeyResponse](../../models/operations/RemoveComputeKeyResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## updateComputeKey

Updates the ComputeKey identified by `id`. Provide the unified ComputeKey fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="updateComputeKey" method="put" path="/compute/{connection_id}/key/{id}" example="compute_key" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.UpdateComputeKeyRequest;
import to.unified.unified_java_sdk.models.operations.UpdateComputeKeyResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        UpdateComputeKeyRequest req = UpdateComputeKeyRequest.builder()
                .computeKey(ComputeKey.builder()
                    .createdAt(OffsetDateTime.parse("2023-08-19T14:31:46.492Z"))
                    .id("34fc392b-ed73-4d72-84b9-7d5533227999")
                    .metadata(List.of())
                    .name("huels-secret")
                    .type(ComputeKeyType.SECRET)
                    .updatedAt(OffsetDateTime.parse("2024-10-28T10:53:57.570Z"))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        UpdateComputeKeyResponse res = sdk.key().updateComputeKey()
                .request(req)
                .call();

        if (res.computeKey().isPresent()) {
            System.out.println(res.computeKey().get());
        }
    }
}
```

### Parameters

| Parameter                                                                     | Type                                                                          | Required                                                                      | Description                                                                   |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `request`                                                                     | [UpdateComputeKeyRequest](../../models/operations/UpdateComputeKeyRequest.md) | :heavy_check_mark:                                                            | The request object to use for the request.                                    |

### Response

**[UpdateComputeKeyResponse](../../models/operations/UpdateComputeKeyResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |