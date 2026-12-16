# Agedreceivable

## Overview

### Available Operations

* [getAccountingAgedreceivable](#getaccountingagedreceivable) - Retrieve an agedreceivable
* [listAccountingAgedreceivables](#listaccountingagedreceivables) - List all agedreceivables

## getAccountingAgedreceivable

Retrieves a single AccountingAgedreceivable by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="java" operationID="getAccountingAgedreceivable" method="get" path="/accounting/{connection_id}/agedreceivable/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetAccountingAgedreceivableRequest;
import to.unified.unified_java_sdk.models.operations.GetAccountingAgedreceivableResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetAccountingAgedreceivableRequest req = GetAccountingAgedreceivableRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        GetAccountingAgedreceivableResponse res = sdk.agedreceivable().getAccountingAgedreceivable()
                .request(req)
                .call();

        if (res.accountingAgedreceivable().isPresent()) {
            System.out.println(res.accountingAgedreceivable().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                           | Type                                                                                                | Required                                                                                            | Description                                                                                         |
| --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `request`                                                                                           | [GetAccountingAgedreceivableRequest](../../models/operations/GetAccountingAgedreceivableRequest.md) | :heavy_check_mark:                                                                                  | The request object to use for the request.                                                          |

### Response

**[GetAccountingAgedreceivableResponse](../../models/operations/GetAccountingAgedreceivableResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listAccountingAgedreceivables

Returns a list of AccountingAgedreceivables. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="java" operationID="listAccountingAgedreceivables" method="get" path="/accounting/{connection_id}/agedreceivable" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListAccountingAgedreceivablesRequest;
import to.unified.unified_java_sdk.models.operations.ListAccountingAgedreceivablesResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListAccountingAgedreceivablesRequest req = ListAccountingAgedreceivablesRequest.builder()
                .connectionId("<id>")
                .build();

        ListAccountingAgedreceivablesResponse res = sdk.agedreceivable().listAccountingAgedreceivables()
                .request(req)
                .call();

        if (res.accountingAgedreceivables().isPresent()) {
            System.out.println(res.accountingAgedreceivables().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                               | Type                                                                                                    | Required                                                                                                | Description                                                                                             |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `request`                                                                                               | [ListAccountingAgedreceivablesRequest](../../models/operations/ListAccountingAgedreceivablesRequest.md) | :heavy_check_mark:                                                                                      | The request object to use for the request.                                                              |

### Response

**[ListAccountingAgedreceivablesResponse](../../models/operations/ListAccountingAgedreceivablesResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |