# Rateplan

## Overview

### Available Operations

* [getPropertyRateplan](#getpropertyrateplan) - Retrieve a rateplan
* [listPropertyRateplans](#listpropertyrateplans) - List all rateplans

## getPropertyRateplan

Retrieves a single PropertyRateplan by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="java" operationID="getPropertyRateplan" method="get" path="/property/{connection_id}/rateplan/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetPropertyRateplanRequest;
import to.unified.unified_java_sdk.models.operations.GetPropertyRateplanResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetPropertyRateplanRequest req = GetPropertyRateplanRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        GetPropertyRateplanResponse res = sdk.rateplan().getPropertyRateplan()
                .request(req)
                .call();

        if (res.propertyRateplan().isPresent()) {
            System.out.println(res.propertyRateplan().get());
        }
    }
}
```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `request`                                                                           | [GetPropertyRateplanRequest](../../models/operations/GetPropertyRateplanRequest.md) | :heavy_check_mark:                                                                  | The request object to use for the request.                                          |

### Response

**[GetPropertyRateplanResponse](../../models/operations/GetPropertyRateplanResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listPropertyRateplans

Returns a list of PropertyRateplans. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="java" operationID="listPropertyRateplans" method="get" path="/property/{connection_id}/rateplan" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListPropertyRateplansRequest;
import to.unified.unified_java_sdk.models.operations.ListPropertyRateplansResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListPropertyRateplansRequest req = ListPropertyRateplansRequest.builder()
                .connectionId("<id>")
                .build();

        ListPropertyRateplansResponse res = sdk.rateplan().listPropertyRateplans()
                .request(req)
                .call();

        if (res.propertyRateplans().isPresent()) {
            System.out.println(res.propertyRateplans().get());
        }
    }
}
```

### Parameters

| Parameter                                                                               | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `request`                                                                               | [ListPropertyRateplansRequest](../../models/operations/ListPropertyRateplansRequest.md) | :heavy_check_mark:                                                                      | The request object to use for the request.                                              |

### Response

**[ListPropertyRateplansResponse](../../models/operations/ListPropertyRateplansResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |