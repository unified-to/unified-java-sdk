# Coverage

## Overview

### Available Operations

* [getFhirCoverage](#getfhircoverage) - Read a Coverage
* [getHealthcareCoverage](#gethealthcarecoverage) - Retrieve a coverage
* [listFhirCoverages](#listfhircoverages) - Search Coverage resources
* [listHealthcareCoverages](#listhealthcarecoverages) - List all coverages

## getFhirCoverage

Responses use the application/fhir+json media type; errors are OperationOutcome resources. Read-only (FHIR R4 4.0.1).

### Example Usage

<!-- UsageSnippet language="java" operationID="getFhirCoverage" method="get" path="/fhir/{connection_id}/Coverage/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetFhirCoverageRequest;
import to.unified.unified_java_sdk.models.operations.GetFhirCoverageResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetFhirCoverageRequest req = GetFhirCoverageRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        GetFhirCoverageResponse res = sdk.coverage().getFhirCoverage()
                .request(req)
                .call();

        if (res.fhirCoverage().isPresent()) {
            System.out.println(res.fhirCoverage().get());
        }
    }
}
```

### Parameters

| Parameter                                                                   | Type                                                                        | Required                                                                    | Description                                                                 |
| --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `request`                                                                   | [GetFhirCoverageRequest](../../models/operations/GetFhirCoverageRequest.md) | :heavy_check_mark:                                                          | The request object to use for the request.                                  |

### Response

**[GetFhirCoverageResponse](../../models/operations/GetFhirCoverageResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getHealthcareCoverage

Retrieves a single HealthcareCoverage by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="java" operationID="getHealthcareCoverage" method="get" path="/healthcare/{connection_id}/coverage/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetHealthcareCoverageRequest;
import to.unified.unified_java_sdk.models.operations.GetHealthcareCoverageResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetHealthcareCoverageRequest req = GetHealthcareCoverageRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        GetHealthcareCoverageResponse res = sdk.coverage().getHealthcareCoverage()
                .request(req)
                .call();

        if (res.healthcareCoverage().isPresent()) {
            System.out.println(res.healthcareCoverage().get());
        }
    }
}
```

### Parameters

| Parameter                                                                               | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `request`                                                                               | [GetHealthcareCoverageRequest](../../models/operations/GetHealthcareCoverageRequest.md) | :heavy_check_mark:                                                                      | The request object to use for the request.                                              |

### Response

**[GetHealthcareCoverageResponse](../../models/operations/GetHealthcareCoverageResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listFhirCoverages

Returns a searchset Bundle; follow its next link for more pages. Responses use the application/fhir+json media type; errors are OperationOutcome resources. Read-only (FHIR R4 4.0.1).

### Example Usage

<!-- UsageSnippet language="java" operationID="listFhirCoverages" method="get" path="/fhir/{connection_id}/Coverage" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListFhirCoveragesRequest;
import to.unified.unified_java_sdk.models.operations.ListFhirCoveragesResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListFhirCoveragesRequest req = ListFhirCoveragesRequest.builder()
                .connectionId("<id>")
                .build();

        ListFhirCoveragesResponse res = sdk.coverage().listFhirCoverages()
                .request(req)
                .call();

        if (res.fhirBundle().isPresent()) {
            System.out.println(res.fhirBundle().get());
        }
    }
}
```

### Parameters

| Parameter                                                                       | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `request`                                                                       | [ListFhirCoveragesRequest](../../models/operations/ListFhirCoveragesRequest.md) | :heavy_check_mark:                                                              | The request object to use for the request.                                      |

### Response

**[ListFhirCoveragesResponse](../../models/operations/ListFhirCoveragesResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listHealthcareCoverages

Returns a list of HealthcareCoverages. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="java" operationID="listHealthcareCoverages" method="get" path="/healthcare/{connection_id}/coverage" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListHealthcareCoveragesRequest;
import to.unified.unified_java_sdk.models.operations.ListHealthcareCoveragesResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListHealthcareCoveragesRequest req = ListHealthcareCoveragesRequest.builder()
                .connectionId("<id>")
                .build();

        ListHealthcareCoveragesResponse res = sdk.coverage().listHealthcareCoverages()
                .request(req)
                .call();

        if (res.healthcareCoverages().isPresent()) {
            System.out.println(res.healthcareCoverages().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                   | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `request`                                                                                   | [ListHealthcareCoveragesRequest](../../models/operations/ListHealthcareCoveragesRequest.md) | :heavy_check_mark:                                                                          | The request object to use for the request.                                                  |

### Response

**[ListHealthcareCoveragesResponse](../../models/operations/ListHealthcareCoveragesResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |