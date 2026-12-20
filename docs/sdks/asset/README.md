# Asset

## Overview

### Available Operations

* [createAdsAsset](#createadsasset) - Create an asset
* [getAdsAsset](#getadsasset) - Retrieve an asset
* [listAdsAssets](#listadsassets) - List all assets
* [patchAdsAsset](#patchadsasset) - Update an asset
* [updateAdsAsset](#updateadsasset) - Update an asset

## createAdsAsset

Creates a AdsAsset. Provide the unified AdsAsset fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AdsAsset.

### Example Usage

<!-- UsageSnippet language="java" operationID="createAdsAsset" method="post" path="/ads/{connection_id}/asset" example="ads_asset" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreateAdsAssetRequest;
import to.unified.unified_java_sdk.models.operations.CreateAdsAssetResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        CreateAdsAssetRequest req = CreateAdsAssetRequest.builder()
                .adsAsset(AdsAsset.builder()
                    .createdAt(OffsetDateTime.parse("2020-03-27T20:14:38.603Z"))
                    .descriptions(List.of(
                        "incidunt terga nobis",
                        "talus coma alienus"))
                    .finalUrl("https://distant-rosemary.org/")
                    .id("d56ab36e-a4bc-4e0e-a0c6-0fa8855e80e5")
                    .isOrganizationLevel(false)
                    .metadata(List.of())
                    .name("Gibson and Sons")
                    .text("Shop now")
                    .type(AdsAssetType.SITELINK)
                    .updatedAt(OffsetDateTime.parse("2020-07-11T14:07:44.063Z"))
                    .build())
                .connectionId("<id>")
                .build();

        CreateAdsAssetResponse res = sdk.asset().createAdsAsset()
                .request(req)
                .call();

        if (res.adsAsset().isPresent()) {
            System.out.println(res.adsAsset().get());
        }
    }
}
```

### Parameters

| Parameter                                                                 | Type                                                                      | Required                                                                  | Description                                                               |
| ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `request`                                                                 | [CreateAdsAssetRequest](../../models/operations/CreateAdsAssetRequest.md) | :heavy_check_mark:                                                        | The request object to use for the request.                                |

### Response

**[CreateAdsAssetResponse](../../models/operations/CreateAdsAssetResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getAdsAsset

Retrieves a single AdsAsset by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="java" operationID="getAdsAsset" method="get" path="/ads/{connection_id}/asset/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetAdsAssetRequest;
import to.unified.unified_java_sdk.models.operations.GetAdsAssetResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetAdsAssetRequest req = GetAdsAssetRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        GetAdsAssetResponse res = sdk.asset().getAdsAsset()
                .request(req)
                .call();

        if (res.adsAsset().isPresent()) {
            System.out.println(res.adsAsset().get());
        }
    }
}
```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `request`                                                           | [GetAdsAssetRequest](../../models/operations/GetAdsAssetRequest.md) | :heavy_check_mark:                                                  | The request object to use for the request.                          |

### Response

**[GetAdsAssetResponse](../../models/operations/GetAdsAssetResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listAdsAssets

Returns a list of AdsAssets. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="java" operationID="listAdsAssets" method="get" path="/ads/{connection_id}/asset" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListAdsAssetsRequest;
import to.unified.unified_java_sdk.models.operations.ListAdsAssetsResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListAdsAssetsRequest req = ListAdsAssetsRequest.builder()
                .connectionId("<id>")
                .build();

        ListAdsAssetsResponse res = sdk.asset().listAdsAssets()
                .request(req)
                .call();

        if (res.adsAssets().isPresent()) {
            System.out.println(res.adsAssets().get());
        }
    }
}
```

### Parameters

| Parameter                                                               | Type                                                                    | Required                                                                | Description                                                             |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `request`                                                               | [ListAdsAssetsRequest](../../models/operations/ListAdsAssetsRequest.md) | :heavy_check_mark:                                                      | The request object to use for the request.                              |

### Response

**[ListAdsAssetsResponse](../../models/operations/ListAdsAssetsResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## patchAdsAsset

Updates the AdsAsset identified by `id`. Provide the unified AdsAsset fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="patchAdsAsset" method="patch" path="/ads/{connection_id}/asset/{id}" example="ads_asset" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.PatchAdsAssetRequest;
import to.unified.unified_java_sdk.models.operations.PatchAdsAssetResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        PatchAdsAssetRequest req = PatchAdsAssetRequest.builder()
                .adsAsset(AdsAsset.builder()
                    .createdAt(OffsetDateTime.parse("2020-03-27T20:14:38.603Z"))
                    .descriptions(List.of(
                        "incidunt terga nobis",
                        "talus coma alienus"))
                    .finalUrl("https://distant-rosemary.org/")
                    .id("0c101300-d145-41b5-a3c7-3979b69d4e7c")
                    .isOrganizationLevel(false)
                    .metadata(List.of())
                    .name("Gibson and Sons")
                    .text("Shop now")
                    .type(AdsAssetType.SITELINK)
                    .updatedAt(OffsetDateTime.parse("2020-07-11T14:07:44.063Z"))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        PatchAdsAssetResponse res = sdk.asset().patchAdsAsset()
                .request(req)
                .call();

        if (res.adsAsset().isPresent()) {
            System.out.println(res.adsAsset().get());
        }
    }
}
```

### Parameters

| Parameter                                                               | Type                                                                    | Required                                                                | Description                                                             |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `request`                                                               | [PatchAdsAssetRequest](../../models/operations/PatchAdsAssetRequest.md) | :heavy_check_mark:                                                      | The request object to use for the request.                              |

### Response

**[PatchAdsAssetResponse](../../models/operations/PatchAdsAssetResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## updateAdsAsset

Updates the AdsAsset identified by `id`. Provide the unified AdsAsset fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="updateAdsAsset" method="put" path="/ads/{connection_id}/asset/{id}" example="ads_asset" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.UpdateAdsAssetRequest;
import to.unified.unified_java_sdk.models.operations.UpdateAdsAssetResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        UpdateAdsAssetRequest req = UpdateAdsAssetRequest.builder()
                .adsAsset(AdsAsset.builder()
                    .createdAt(OffsetDateTime.parse("2020-03-27T20:14:38.603Z"))
                    .descriptions(List.of(
                        "incidunt terga nobis",
                        "talus coma alienus"))
                    .finalUrl("https://distant-rosemary.org/")
                    .id("0c101300-d145-41b5-a3c7-3979b69d4e7c")
                    .isOrganizationLevel(false)
                    .metadata(List.of())
                    .name("Gibson and Sons")
                    .text("Shop now")
                    .type(AdsAssetType.SITELINK)
                    .updatedAt(OffsetDateTime.parse("2020-07-11T14:07:44.063Z"))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        UpdateAdsAssetResponse res = sdk.asset().updateAdsAsset()
                .request(req)
                .call();

        if (res.adsAsset().isPresent()) {
            System.out.println(res.adsAsset().get());
        }
    }
}
```

### Parameters

| Parameter                                                                 | Type                                                                      | Required                                                                  | Description                                                               |
| ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `request`                                                                 | [UpdateAdsAssetRequest](../../models/operations/UpdateAdsAssetRequest.md) | :heavy_check_mark:                                                        | The request object to use for the request.                                |

### Response

**[UpdateAdsAssetResponse](../../models/operations/UpdateAdsAssetResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |