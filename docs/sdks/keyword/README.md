# Keyword

## Overview

### Available Operations

* [createAdsKeyword](#createadskeyword) - Create a keyword
* [getAdsKeyword](#getadskeyword) - Retrieve a keyword
* [listAdsKeywords](#listadskeywords) - List all keywords
* [patchAdsKeyword](#patchadskeyword) - Update a keyword
* [removeAdsKeyword](#removeadskeyword) - Remove a keyword
* [updateAdsKeyword](#updateadskeyword) - Update a keyword

## createAdsKeyword

Creates a AdsKeyword. Provide the unified AdsKeyword fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AdsKeyword.

### Example Usage

<!-- UsageSnippet language="java" operationID="createAdsKeyword" method="post" path="/ads/{connection_id}/keyword" example="ads_keyword" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreateAdsKeywordRequest;
import to.unified.unified_java_sdk.models.operations.CreateAdsKeywordResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        CreateAdsKeywordRequest req = CreateAdsKeywordRequest.builder()
                .adsKeyword(AdsKeyword.builder()
                    .text("trail running shoes")
                    .approvalStatus(AdsKeywordApprovalStatus.APPROVED_LIMITED)
                    .bidAmount(1.4326869390904902)
                    .createdAt(OffsetDateTime.parse("2019-02-09T06:31:13.682Z"))
                    .finalUrl("https://focused-utilization.info/")
                    .id("33da0312-db5b-47cc-9112-15467b885929")
                    .isNegative(false)
                    .matchType(AdsKeywordMatchType.PHRASE)
                    .metadata(List.of())
                    .qualityScore(10d)
                    .status(AdsKeywordStatus.PAUSED)
                    .updatedAt(OffsetDateTime.parse("2020-12-18T18:02:52.251Z"))
                    .build())
                .connectionId("<id>")
                .build();

        CreateAdsKeywordResponse res = sdk.keyword().createAdsKeyword()
                .request(req)
                .call();

        if (res.adsKeyword().isPresent()) {
            System.out.println(res.adsKeyword().get());
        }
    }
}
```

### Parameters

| Parameter                                                                     | Type                                                                          | Required                                                                      | Description                                                                   |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `request`                                                                     | [CreateAdsKeywordRequest](../../models/operations/CreateAdsKeywordRequest.md) | :heavy_check_mark:                                                            | The request object to use for the request.                                    |

### Response

**[CreateAdsKeywordResponse](../../models/operations/CreateAdsKeywordResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getAdsKeyword

Retrieves a single AdsKeyword by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="java" operationID="getAdsKeyword" method="get" path="/ads/{connection_id}/keyword/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetAdsKeywordRequest;
import to.unified.unified_java_sdk.models.operations.GetAdsKeywordResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetAdsKeywordRequest req = GetAdsKeywordRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        GetAdsKeywordResponse res = sdk.keyword().getAdsKeyword()
                .request(req)
                .call();

        if (res.adsKeyword().isPresent()) {
            System.out.println(res.adsKeyword().get());
        }
    }
}
```

### Parameters

| Parameter                                                               | Type                                                                    | Required                                                                | Description                                                             |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `request`                                                               | [GetAdsKeywordRequest](../../models/operations/GetAdsKeywordRequest.md) | :heavy_check_mark:                                                      | The request object to use for the request.                              |

### Response

**[GetAdsKeywordResponse](../../models/operations/GetAdsKeywordResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listAdsKeywords

Returns a list of AdsKeywords. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="java" operationID="listAdsKeywords" method="get" path="/ads/{connection_id}/keyword" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListAdsKeywordsRequest;
import to.unified.unified_java_sdk.models.operations.ListAdsKeywordsResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListAdsKeywordsRequest req = ListAdsKeywordsRequest.builder()
                .connectionId("<id>")
                .build();

        ListAdsKeywordsResponse res = sdk.keyword().listAdsKeywords()
                .request(req)
                .call();

        if (res.adsKeywords().isPresent()) {
            System.out.println(res.adsKeywords().get());
        }
    }
}
```

### Parameters

| Parameter                                                                   | Type                                                                        | Required                                                                    | Description                                                                 |
| --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `request`                                                                   | [ListAdsKeywordsRequest](../../models/operations/ListAdsKeywordsRequest.md) | :heavy_check_mark:                                                          | The request object to use for the request.                                  |

### Response

**[ListAdsKeywordsResponse](../../models/operations/ListAdsKeywordsResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## patchAdsKeyword

Updates the AdsKeyword identified by `id`. Provide the unified AdsKeyword fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="patchAdsKeyword" method="patch" path="/ads/{connection_id}/keyword/{id}" example="ads_keyword" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.PatchAdsKeywordRequest;
import to.unified.unified_java_sdk.models.operations.PatchAdsKeywordResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        PatchAdsKeywordRequest req = PatchAdsKeywordRequest.builder()
                .adsKeywordPatch(AdsKeywordPatch.builder()
                    .approvalStatus(AdsKeywordPatchApprovalStatus.APPROVED_LIMITED)
                    .bidAmount(1.4326869390904902)
                    .createdAt(OffsetDateTime.parse("2019-02-09T06:31:13.682Z"))
                    .finalUrl("https://focused-utilization.info/")
                    .id("0b1cd946-3a34-420c-b575-7d3f8583a04a")
                    .isNegative(false)
                    .matchType(AdsKeywordPatchMatchType.PHRASE)
                    .metadata(List.of())
                    .qualityScore(10d)
                    .status(AdsKeywordPatchStatus.PAUSED)
                    .text("trail running shoes")
                    .updatedAt(OffsetDateTime.parse("2020-12-18T18:02:52.253Z"))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        PatchAdsKeywordResponse res = sdk.keyword().patchAdsKeyword()
                .request(req)
                .call();

        if (res.adsKeyword().isPresent()) {
            System.out.println(res.adsKeyword().get());
        }
    }
}
```

### Parameters

| Parameter                                                                   | Type                                                                        | Required                                                                    | Description                                                                 |
| --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `request`                                                                   | [PatchAdsKeywordRequest](../../models/operations/PatchAdsKeywordRequest.md) | :heavy_check_mark:                                                          | The request object to use for the request.                                  |

### Response

**[PatchAdsKeywordResponse](../../models/operations/PatchAdsKeywordResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## removeAdsKeyword

Deletes the AdsKeyword identified by `id`.

### Example Usage

<!-- UsageSnippet language="java" operationID="removeAdsKeyword" method="delete" path="/ads/{connection_id}/keyword/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.RemoveAdsKeywordRequest;
import to.unified.unified_java_sdk.models.operations.RemoveAdsKeywordResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        RemoveAdsKeywordRequest req = RemoveAdsKeywordRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        RemoveAdsKeywordResponse res = sdk.keyword().removeAdsKeyword()
                .request(req)
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                     | Type                                                                          | Required                                                                      | Description                                                                   |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `request`                                                                     | [RemoveAdsKeywordRequest](../../models/operations/RemoveAdsKeywordRequest.md) | :heavy_check_mark:                                                            | The request object to use for the request.                                    |

### Response

**[RemoveAdsKeywordResponse](../../models/operations/RemoveAdsKeywordResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## updateAdsKeyword

Updates the AdsKeyword identified by `id`. Provide the unified AdsKeyword fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="updateAdsKeyword" method="put" path="/ads/{connection_id}/keyword/{id}" example="ads_keyword" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.UpdateAdsKeywordRequest;
import to.unified.unified_java_sdk.models.operations.UpdateAdsKeywordResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        UpdateAdsKeywordRequest req = UpdateAdsKeywordRequest.builder()
                .adsKeyword(AdsKeyword.builder()
                    .text("trail running shoes")
                    .approvalStatus(AdsKeywordApprovalStatus.APPROVED_LIMITED)
                    .bidAmount(1.4326869390904902)
                    .createdAt(OffsetDateTime.parse("2019-02-09T06:31:13.682Z"))
                    .finalUrl("https://focused-utilization.info/")
                    .id("81033da4-c1ed-4247-ba50-2b165e3b37e4")
                    .isNegative(false)
                    .matchType(AdsKeywordMatchType.PHRASE)
                    .metadata(List.of())
                    .qualityScore(10d)
                    .status(AdsKeywordStatus.PAUSED)
                    .updatedAt(OffsetDateTime.parse("2020-12-18T18:02:52.252Z"))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        UpdateAdsKeywordResponse res = sdk.keyword().updateAdsKeyword()
                .request(req)
                .call();

        if (res.adsKeyword().isPresent()) {
            System.out.println(res.adsKeyword().get());
        }
    }
}
```

### Parameters

| Parameter                                                                     | Type                                                                          | Required                                                                      | Description                                                                   |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `request`                                                                     | [UpdateAdsKeywordRequest](../../models/operations/UpdateAdsKeywordRequest.md) | :heavy_check_mark:                                                            | The request object to use for the request.                                    |

### Response

**[UpdateAdsKeywordResponse](../../models/operations/UpdateAdsKeywordResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |