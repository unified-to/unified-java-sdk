# Conversion

## Overview

### Available Operations

* [createAdsConversion](#createadsconversion) - Create a conversion
* [getAdsConversion](#getadsconversion) - Retrieve a conversion
* [getAffiliateConversion](#getaffiliateconversion) - Retrieve a conversion
* [listAdsConversions](#listadsconversions) - List all conversions
* [listAffiliateConversions](#listaffiliateconversions) - List all conversions
* [patchAdsConversion](#patchadsconversion) - Update a conversion
* [removeAdsConversion](#removeadsconversion) - Remove a conversion
* [updateAdsConversion](#updateadsconversion) - Update a conversion

## createAdsConversion

Creates a AdsConversion. Provide the unified AdsConversion fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AdsConversion.

### Example Usage

<!-- UsageSnippet language="java" operationID="createAdsConversion" method="post" path="/ads/{connection_id}/conversion" example="ads_conversion" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreateAdsConversionRequest;
import to.unified.unified_java_sdk.models.operations.CreateAdsConversionResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        CreateAdsConversionRequest req = CreateAdsConversionRequest.builder()
                .adsConversion(AdsConversion.builder()
                    .category(AdsConversionCategory.DOWNLOAD)
                    .countType(CountType.ONE)
                    .createdAt(OffsetDateTime.parse("2023-01-11T01:33:27.791Z"))
                    .currency("USD")
                    .defaultValueAmount(61.52031909348443)
                    .id("a5e1b3e7-6d42-49db-9636-d434baf6b19d")
                    .metadata(List.of())
                    .name("Phone call")
                    .postClickWindowDays(30d)
                    .postViewWindowDays(1d)
                    .status(AdsConversionStatus.ACTIVE)
                    .type(AdsConversionType.OTHER)
                    .updatedAt(OffsetDateTime.parse("2026-10-27T14:01:43.614Z"))
                    .urlRules(List.of(
                        AdsConversionUrlRule.builder()
                            .matchType(MatchType.CONTAINS)
                            .value("thank-you")
                            .build()))
                    .build())
                .connectionId("<id>")
                .build();

        CreateAdsConversionResponse res = sdk.conversion().createAdsConversion()
                .request(req)
                .call();

        if (res.adsConversion().isPresent()) {
            System.out.println(res.adsConversion().get());
        }
    }
}
```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `request`                                                                           | [CreateAdsConversionRequest](../../models/operations/CreateAdsConversionRequest.md) | :heavy_check_mark:                                                                  | The request object to use for the request.                                          |

### Response

**[CreateAdsConversionResponse](../../models/operations/CreateAdsConversionResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getAdsConversion

Retrieves a single AdsConversion by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="java" operationID="getAdsConversion" method="get" path="/ads/{connection_id}/conversion/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetAdsConversionRequest;
import to.unified.unified_java_sdk.models.operations.GetAdsConversionResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetAdsConversionRequest req = GetAdsConversionRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        GetAdsConversionResponse res = sdk.conversion().getAdsConversion()
                .request(req)
                .call();

        if (res.adsConversion().isPresent()) {
            System.out.println(res.adsConversion().get());
        }
    }
}
```

### Parameters

| Parameter                                                                     | Type                                                                          | Required                                                                      | Description                                                                   |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `request`                                                                     | [GetAdsConversionRequest](../../models/operations/GetAdsConversionRequest.md) | :heavy_check_mark:                                                            | The request object to use for the request.                                    |

### Response

**[GetAdsConversionResponse](../../models/operations/GetAdsConversionResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getAffiliateConversion

Retrieves a single AffiliateConversion by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="java" operationID="getAffiliateConversion" method="get" path="/affiliate/{connection_id}/conversion/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetAffiliateConversionRequest;
import to.unified.unified_java_sdk.models.operations.GetAffiliateConversionResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetAffiliateConversionRequest req = GetAffiliateConversionRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        GetAffiliateConversionResponse res = sdk.conversion().getAffiliateConversion()
                .request(req)
                .call();

        if (res.affiliateConversion().isPresent()) {
            System.out.println(res.affiliateConversion().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [GetAffiliateConversionRequest](../../models/operations/GetAffiliateConversionRequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[GetAffiliateConversionResponse](../../models/operations/GetAffiliateConversionResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listAdsConversions

Returns a list of AdsConversions. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="java" operationID="listAdsConversions" method="get" path="/ads/{connection_id}/conversion" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListAdsConversionsRequest;
import to.unified.unified_java_sdk.models.operations.ListAdsConversionsResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListAdsConversionsRequest req = ListAdsConversionsRequest.builder()
                .connectionId("<id>")
                .build();

        ListAdsConversionsResponse res = sdk.conversion().listAdsConversions()
                .request(req)
                .call();

        if (res.adsConversions().isPresent()) {
            System.out.println(res.adsConversions().get());
        }
    }
}
```

### Parameters

| Parameter                                                                         | Type                                                                              | Required                                                                          | Description                                                                       |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `request`                                                                         | [ListAdsConversionsRequest](../../models/operations/ListAdsConversionsRequest.md) | :heavy_check_mark:                                                                | The request object to use for the request.                                        |

### Response

**[ListAdsConversionsResponse](../../models/operations/ListAdsConversionsResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listAffiliateConversions

Returns a list of AffiliateConversions. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="java" operationID="listAffiliateConversions" method="get" path="/affiliate/{connection_id}/conversion" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListAffiliateConversionsRequest;
import to.unified.unified_java_sdk.models.operations.ListAffiliateConversionsResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListAffiliateConversionsRequest req = ListAffiliateConversionsRequest.builder()
                .connectionId("<id>")
                .build();

        ListAffiliateConversionsResponse res = sdk.conversion().listAffiliateConversions()
                .request(req)
                .call();

        if (res.affiliateConversions().isPresent()) {
            System.out.println(res.affiliateConversions().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                     | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `request`                                                                                     | [ListAffiliateConversionsRequest](../../models/operations/ListAffiliateConversionsRequest.md) | :heavy_check_mark:                                                                            | The request object to use for the request.                                                    |

### Response

**[ListAffiliateConversionsResponse](../../models/operations/ListAffiliateConversionsResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## patchAdsConversion

Updates the AdsConversion identified by `id`. Provide the unified AdsConversion fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="patchAdsConversion" method="patch" path="/ads/{connection_id}/conversion/{id}" example="ads_conversion" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.PatchAdsConversionRequest;
import to.unified.unified_java_sdk.models.operations.PatchAdsConversionResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        PatchAdsConversionRequest req = PatchAdsConversionRequest.builder()
                .adsConversion(AdsConversion.builder()
                    .category(AdsConversionCategory.DOWNLOAD)
                    .countType(CountType.ONE)
                    .createdAt(OffsetDateTime.parse("2023-01-11T01:33:27.791Z"))
                    .currency("USD")
                    .defaultValueAmount(61.52031909348443)
                    .id("f5c15c7a-6d6b-49d7-aaea-ca601914a6c5")
                    .metadata(List.of())
                    .name("Phone call")
                    .postClickWindowDays(30d)
                    .postViewWindowDays(1d)
                    .status(AdsConversionStatus.ACTIVE)
                    .type(AdsConversionType.OTHER)
                    .updatedAt(OffsetDateTime.parse("2026-10-27T14:01:43.619Z"))
                    .urlRules(List.of(
                        AdsConversionUrlRule.builder()
                            .matchType(MatchType.CONTAINS)
                            .value("thank-you")
                            .build()))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        PatchAdsConversionResponse res = sdk.conversion().patchAdsConversion()
                .request(req)
                .call();

        if (res.adsConversion().isPresent()) {
            System.out.println(res.adsConversion().get());
        }
    }
}
```

### Parameters

| Parameter                                                                         | Type                                                                              | Required                                                                          | Description                                                                       |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `request`                                                                         | [PatchAdsConversionRequest](../../models/operations/PatchAdsConversionRequest.md) | :heavy_check_mark:                                                                | The request object to use for the request.                                        |

### Response

**[PatchAdsConversionResponse](../../models/operations/PatchAdsConversionResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## removeAdsConversion

Deletes the AdsConversion identified by `id`.

### Example Usage

<!-- UsageSnippet language="java" operationID="removeAdsConversion" method="delete" path="/ads/{connection_id}/conversion/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.RemoveAdsConversionRequest;
import to.unified.unified_java_sdk.models.operations.RemoveAdsConversionResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        RemoveAdsConversionRequest req = RemoveAdsConversionRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        RemoveAdsConversionResponse res = sdk.conversion().removeAdsConversion()
                .request(req)
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `request`                                                                           | [RemoveAdsConversionRequest](../../models/operations/RemoveAdsConversionRequest.md) | :heavy_check_mark:                                                                  | The request object to use for the request.                                          |

### Response

**[RemoveAdsConversionResponse](../../models/operations/RemoveAdsConversionResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## updateAdsConversion

Updates the AdsConversion identified by `id`. Provide the unified AdsConversion fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="updateAdsConversion" method="put" path="/ads/{connection_id}/conversion/{id}" example="ads_conversion" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.UpdateAdsConversionRequest;
import to.unified.unified_java_sdk.models.operations.UpdateAdsConversionResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        UpdateAdsConversionRequest req = UpdateAdsConversionRequest.builder()
                .adsConversion(AdsConversion.builder()
                    .category(AdsConversionCategory.DOWNLOAD)
                    .countType(CountType.ONE)
                    .createdAt(OffsetDateTime.parse("2023-01-11T01:33:27.791Z"))
                    .currency("USD")
                    .defaultValueAmount(61.52031909348443)
                    .id("f5c15c7a-6d6b-49d7-aaea-ca601914a6c5")
                    .metadata(List.of())
                    .name("Phone call")
                    .postClickWindowDays(30d)
                    .postViewWindowDays(1d)
                    .status(AdsConversionStatus.ACTIVE)
                    .type(AdsConversionType.OTHER)
                    .updatedAt(OffsetDateTime.parse("2026-10-27T14:01:43.619Z"))
                    .urlRules(List.of(
                        AdsConversionUrlRule.builder()
                            .matchType(MatchType.CONTAINS)
                            .value("thank-you")
                            .build()))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        UpdateAdsConversionResponse res = sdk.conversion().updateAdsConversion()
                .request(req)
                .call();

        if (res.adsConversion().isPresent()) {
            System.out.println(res.adsConversion().get());
        }
    }
}
```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `request`                                                                           | [UpdateAdsConversionRequest](../../models/operations/UpdateAdsConversionRequest.md) | :heavy_check_mark:                                                                  | The request object to use for the request.                                          |

### Response

**[UpdateAdsConversionResponse](../../models/operations/UpdateAdsConversionResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |