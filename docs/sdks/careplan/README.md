# Careplan

## Overview

### Available Operations

* [getFhirCareplan](#getfhircareplan) - Read a CarePlan
* [getHealthcareCareplan](#gethealthcarecareplan) - Retrieve a careplan
* [listFhirCareplans](#listfhircareplans) - Search CarePlan resources
* [listHealthcareCareplans](#listhealthcarecareplans) - List all careplans

## getFhirCareplan

Responses use the application/fhir+json media type; errors are OperationOutcome resources. Read-only (FHIR R4 4.0.1).

### Example Usage

<!-- UsageSnippet language="java" operationID="getFhirCareplan" method="get" path="/fhir/{connection_id}/CarePlan/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetFhirCareplanRequest;
import to.unified.unified_java_sdk.models.operations.GetFhirCareplanResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetFhirCareplanRequest req = GetFhirCareplanRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        GetFhirCareplanResponse res = sdk.careplan().getFhirCareplan()
                .request(req)
                .call();

        if (res.fhirCarePlan().isPresent()) {
            System.out.println(res.fhirCarePlan().get());
        }
    }
}
```

### Parameters

| Parameter                                                                   | Type                                                                        | Required                                                                    | Description                                                                 |
| --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `request`                                                                   | [GetFhirCareplanRequest](../../models/operations/GetFhirCareplanRequest.md) | :heavy_check_mark:                                                          | The request object to use for the request.                                  |

### Response

**[GetFhirCareplanResponse](../../models/operations/GetFhirCareplanResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getHealthcareCareplan

Retrieves a single HealthcareCareplan by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="java" operationID="getHealthcareCareplan" method="get" path="/healthcare/{connection_id}/careplan/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetHealthcareCareplanRequest;
import to.unified.unified_java_sdk.models.operations.GetHealthcareCareplanResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetHealthcareCareplanRequest req = GetHealthcareCareplanRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        GetHealthcareCareplanResponse res = sdk.careplan().getHealthcareCareplan()
                .request(req)
                .call();

        if (res.healthcareCareplan().isPresent()) {
            System.out.println(res.healthcareCareplan().get());
        }
    }
}
```

### Parameters

| Parameter                                                                               | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `request`                                                                               | [GetHealthcareCareplanRequest](../../models/operations/GetHealthcareCareplanRequest.md) | :heavy_check_mark:                                                                      | The request object to use for the request.                                              |

### Response

**[GetHealthcareCareplanResponse](../../models/operations/GetHealthcareCareplanResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listFhirCareplans

Returns a searchset Bundle; follow its next link for more pages. Responses use the application/fhir+json media type; errors are OperationOutcome resources. Read-only (FHIR R4 4.0.1).

### Example Usage

<!-- UsageSnippet language="java" operationID="listFhirCareplans" method="get" path="/fhir/{connection_id}/CarePlan" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListFhirCareplansRequest;
import to.unified.unified_java_sdk.models.operations.ListFhirCareplansResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListFhirCareplansRequest req = ListFhirCareplansRequest.builder()
                .connectionId("<id>")
                .build();

        ListFhirCareplansResponse res = sdk.careplan().listFhirCareplans()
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
| `request`                                                                       | [ListFhirCareplansRequest](../../models/operations/ListFhirCareplansRequest.md) | :heavy_check_mark:                                                              | The request object to use for the request.                                      |

### Response

**[ListFhirCareplansResponse](../../models/operations/ListFhirCareplansResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listHealthcareCareplans

Returns a list of HealthcareCareplans. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="java" operationID="listHealthcareCareplans" method="get" path="/healthcare/{connection_id}/careplan" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListHealthcareCareplansRequest;
import to.unified.unified_java_sdk.models.operations.ListHealthcareCareplansResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListHealthcareCareplansRequest req = ListHealthcareCareplansRequest.builder()
                .connectionId("<id>")
                .build();

        ListHealthcareCareplansResponse res = sdk.careplan().listHealthcareCareplans()
                .request(req)
                .call();

        if (res.healthcareCareplans().isPresent()) {
            System.out.println(res.healthcareCareplans().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                   | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `request`                                                                                   | [ListHealthcareCareplansRequest](../../models/operations/ListHealthcareCareplansRequest.md) | :heavy_check_mark:                                                                          | The request object to use for the request.                                                  |

### Response

**[ListHealthcareCareplansResponse](../../models/operations/ListHealthcareCareplansResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |