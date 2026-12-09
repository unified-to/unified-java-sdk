# Documentreference

## Overview

### Available Operations

* [getFhirDocumentreference](#getfhirdocumentreference) - Read a DocumentReference
* [listFhirDocumentreferences](#listfhirdocumentreferences) - Search DocumentReference resources

## getFhirDocumentreference

Responses use the application/fhir+json media type; errors are OperationOutcome resources. Read-only (FHIR R4 4.0.1).

### Example Usage

<!-- UsageSnippet language="java" operationID="getFhirDocumentreference" method="get" path="/fhir/{connection_id}/DocumentReference/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetFhirDocumentreferenceRequest;
import to.unified.unified_java_sdk.models.operations.GetFhirDocumentreferenceResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetFhirDocumentreferenceRequest req = GetFhirDocumentreferenceRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        GetFhirDocumentreferenceResponse res = sdk.documentreference().getFhirDocumentreference()
                .request(req)
                .call();

        if (res.fhirDocumentReference().isPresent()) {
            System.out.println(res.fhirDocumentReference().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                     | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `request`                                                                                     | [GetFhirDocumentreferenceRequest](../../models/operations/GetFhirDocumentreferenceRequest.md) | :heavy_check_mark:                                                                            | The request object to use for the request.                                                    |

### Response

**[GetFhirDocumentreferenceResponse](../../models/operations/GetFhirDocumentreferenceResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listFhirDocumentreferences

Returns a searchset Bundle; follow its next link for more pages. Responses use the application/fhir+json media type; errors are OperationOutcome resources. Read-only (FHIR R4 4.0.1).

### Example Usage

<!-- UsageSnippet language="java" operationID="listFhirDocumentreferences" method="get" path="/fhir/{connection_id}/DocumentReference" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListFhirDocumentreferencesRequest;
import to.unified.unified_java_sdk.models.operations.ListFhirDocumentreferencesResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListFhirDocumentreferencesRequest req = ListFhirDocumentreferencesRequest.builder()
                .connectionId("<id>")
                .build();

        ListFhirDocumentreferencesResponse res = sdk.documentreference().listFhirDocumentreferences()
                .request(req)
                .call();

        if (res.fhirBundle().isPresent()) {
            System.out.println(res.fhirBundle().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                         | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `request`                                                                                         | [ListFhirDocumentreferencesRequest](../../models/operations/ListFhirDocumentreferencesRequest.md) | :heavy_check_mark:                                                                                | The request object to use for the request.                                                        |

### Response

**[ListFhirDocumentreferencesResponse](../../models/operations/ListFhirDocumentreferencesResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |