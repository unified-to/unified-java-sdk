# Conversion

## Overview

### Available Operations

* [getAffiliateConversion](#getaffiliateconversion) - Retrieve a conversion
* [listAffiliateConversions](#listaffiliateconversions) - List all conversions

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

## listAffiliateConversions

Returns a list of AffiliateConversions. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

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