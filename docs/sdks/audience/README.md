# Audience

## Overview

### Available Operations

* [createAdsAudience](#createadsaudience) - Create an audience
* [getAdsAudience](#getadsaudience) - Retrieve an audience
* [listAdsAudiences](#listadsaudiences) - List all audiences
* [patchAdsAudience](#patchadsaudience) - Update an audience
* [removeAdsAudience](#removeadsaudience) - Remove an audience
* [updateAdsAudience](#updateadsaudience) - Update an audience

## createAdsAudience

Creates a AdsAudience. Provide the unified AdsAudience fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AdsAudience.

### Example Usage

<!-- UsageSnippet language="java" operationID="createAdsAudience" method="post" path="/ads/{connection_id}/audience" example="ads_audience" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreateAdsAudienceRequest;
import to.unified.unified_java_sdk.models.operations.CreateAdsAudienceResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        CreateAdsAudienceRequest req = CreateAdsAudienceRequest.builder()
                .adsAudience(AdsAudience.builder()
                    .createdAt(OffsetDateTime.parse("2023-11-10T10:18:59.315Z"))
                    .id("b74be5a2-c6cf-4d48-bf29-7f614d0f1177")
                    .isReadOnly(false)
                    .matchRatePercent(32d)
                    .membershipDurationDays(30d)
                    .metadata(List.of())
                    .name("Customers")
                    .size(352652d)
                    .status(AdsAudienceStatus.ACTIVE)
                    .type(AdsAudienceType.LOOKALIKE)
                    .updatedAt(OffsetDateTime.parse("2024-09-21T04:44:47.933Z"))
                    .build())
                .connectionId("<id>")
                .build();

        CreateAdsAudienceResponse res = sdk.audience().createAdsAudience()
                .request(req)
                .call();

        if (res.adsAudience().isPresent()) {
            System.out.println(res.adsAudience().get());
        }
    }
}
```

### Parameters

| Parameter                                                                       | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `request`                                                                       | [CreateAdsAudienceRequest](../../models/operations/CreateAdsAudienceRequest.md) | :heavy_check_mark:                                                              | The request object to use for the request.                                      |

### Response

**[CreateAdsAudienceResponse](../../models/operations/CreateAdsAudienceResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getAdsAudience

Retrieves a single AdsAudience by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="java" operationID="getAdsAudience" method="get" path="/ads/{connection_id}/audience/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetAdsAudienceRequest;
import to.unified.unified_java_sdk.models.operations.GetAdsAudienceResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetAdsAudienceRequest req = GetAdsAudienceRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        GetAdsAudienceResponse res = sdk.audience().getAdsAudience()
                .request(req)
                .call();

        if (res.adsAudience().isPresent()) {
            System.out.println(res.adsAudience().get());
        }
    }
}
```

### Parameters

| Parameter                                                                 | Type                                                                      | Required                                                                  | Description                                                               |
| ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `request`                                                                 | [GetAdsAudienceRequest](../../models/operations/GetAdsAudienceRequest.md) | :heavy_check_mark:                                                        | The request object to use for the request.                                |

### Response

**[GetAdsAudienceResponse](../../models/operations/GetAdsAudienceResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listAdsAudiences

Returns a list of AdsAudiences. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="java" operationID="listAdsAudiences" method="get" path="/ads/{connection_id}/audience" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListAdsAudiencesRequest;
import to.unified.unified_java_sdk.models.operations.ListAdsAudiencesResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListAdsAudiencesRequest req = ListAdsAudiencesRequest.builder()
                .connectionId("<id>")
                .build();

        ListAdsAudiencesResponse res = sdk.audience().listAdsAudiences()
                .request(req)
                .call();

        if (res.adsAudiences().isPresent()) {
            System.out.println(res.adsAudiences().get());
        }
    }
}
```

### Parameters

| Parameter                                                                     | Type                                                                          | Required                                                                      | Description                                                                   |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `request`                                                                     | [ListAdsAudiencesRequest](../../models/operations/ListAdsAudiencesRequest.md) | :heavy_check_mark:                                                            | The request object to use for the request.                                    |

### Response

**[ListAdsAudiencesResponse](../../models/operations/ListAdsAudiencesResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## patchAdsAudience

Updates the AdsAudience identified by `id`. Provide the unified AdsAudience fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="patchAdsAudience" method="patch" path="/ads/{connection_id}/audience/{id}" example="ads_audience" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.PatchAdsAudienceRequest;
import to.unified.unified_java_sdk.models.operations.PatchAdsAudienceResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        PatchAdsAudienceRequest req = PatchAdsAudienceRequest.builder()
                .adsAudience(AdsAudience.builder()
                    .createdAt(OffsetDateTime.parse("2023-11-10T10:18:59.315Z"))
                    .id("e747a46a-7418-40a7-a957-33a4427b3412")
                    .isReadOnly(false)
                    .matchRatePercent(32d)
                    .membershipDurationDays(30d)
                    .metadata(List.of())
                    .name("Customers")
                    .size(352652d)
                    .status(AdsAudienceStatus.ACTIVE)
                    .type(AdsAudienceType.LOOKALIKE)
                    .updatedAt(OffsetDateTime.parse("2024-09-21T04:44:47.951Z"))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        PatchAdsAudienceResponse res = sdk.audience().patchAdsAudience()
                .request(req)
                .call();

        if (res.adsAudience().isPresent()) {
            System.out.println(res.adsAudience().get());
        }
    }
}
```

### Parameters

| Parameter                                                                     | Type                                                                          | Required                                                                      | Description                                                                   |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `request`                                                                     | [PatchAdsAudienceRequest](../../models/operations/PatchAdsAudienceRequest.md) | :heavy_check_mark:                                                            | The request object to use for the request.                                    |

### Response

**[PatchAdsAudienceResponse](../../models/operations/PatchAdsAudienceResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## removeAdsAudience

Deletes the AdsAudience identified by `id`.

### Example Usage

<!-- UsageSnippet language="java" operationID="removeAdsAudience" method="delete" path="/ads/{connection_id}/audience/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.RemoveAdsAudienceRequest;
import to.unified.unified_java_sdk.models.operations.RemoveAdsAudienceResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        RemoveAdsAudienceRequest req = RemoveAdsAudienceRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        RemoveAdsAudienceResponse res = sdk.audience().removeAdsAudience()
                .request(req)
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                       | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `request`                                                                       | [RemoveAdsAudienceRequest](../../models/operations/RemoveAdsAudienceRequest.md) | :heavy_check_mark:                                                              | The request object to use for the request.                                      |

### Response

**[RemoveAdsAudienceResponse](../../models/operations/RemoveAdsAudienceResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## updateAdsAudience

Updates the AdsAudience identified by `id`. Provide the unified AdsAudience fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="updateAdsAudience" method="put" path="/ads/{connection_id}/audience/{id}" example="ads_audience" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.UpdateAdsAudienceRequest;
import to.unified.unified_java_sdk.models.operations.UpdateAdsAudienceResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        UpdateAdsAudienceRequest req = UpdateAdsAudienceRequest.builder()
                .adsAudience(AdsAudience.builder()
                    .createdAt(OffsetDateTime.parse("2023-11-10T10:18:59.315Z"))
                    .id("e747a46a-7418-40a7-a957-33a4427b3412")
                    .isReadOnly(false)
                    .matchRatePercent(32d)
                    .membershipDurationDays(30d)
                    .metadata(List.of())
                    .name("Customers")
                    .size(352652d)
                    .status(AdsAudienceStatus.ACTIVE)
                    .type(AdsAudienceType.LOOKALIKE)
                    .updatedAt(OffsetDateTime.parse("2024-09-21T04:44:47.951Z"))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        UpdateAdsAudienceResponse res = sdk.audience().updateAdsAudience()
                .request(req)
                .call();

        if (res.adsAudience().isPresent()) {
            System.out.println(res.adsAudience().get());
        }
    }
}
```

### Parameters

| Parameter                                                                       | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `request`                                                                       | [UpdateAdsAudienceRequest](../../models/operations/UpdateAdsAudienceRequest.md) | :heavy_check_mark:                                                              | The request object to use for the request.                                      |

### Response

**[UpdateAdsAudienceResponse](../../models/operations/UpdateAdsAudienceResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |