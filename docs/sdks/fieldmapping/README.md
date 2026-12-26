# Fieldmapping

## Overview

### Available Operations

* [createUnifiedFieldmapping](#createunifiedfieldmapping) - Create field mappings for an integration and object
* [getUnifiedFieldmapping](#getunifiedfieldmapping) - Retrieve field mappings
* [listUnifiedFieldmappings](#listunifiedfieldmappings) - List field mappings
* [patchUnifiedFieldmapping](#patchunifiedfieldmapping) - Update field mappings
* [removeUnifiedFieldmapping](#removeunifiedfieldmapping) - Remove field mappings
* [updateUnifiedFieldmapping](#updateunifiedfieldmapping) - Update field mappings

## createUnifiedFieldmapping

Create field mappings for an integration and object

### Example Usage

<!-- UsageSnippet language="java" operationID="createUnifiedFieldmapping" method="post" path="/unified/fieldmapping" -->
```java
package hello.world;

import java.lang.Exception;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreateUnifiedFieldmappingResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        Fieldmapping req = Fieldmapping.builder()
                .integrationType("<value>")
                .mappings(List.of(
                    FieldmappingMapping.builder()
                        .name("<value>")
                        .source("<value>")
                        .build()))
                .objectType(FieldmappingObjectType.HRIS_EMPLOYEE)
                .build();

        CreateUnifiedFieldmappingResponse res = sdk.fieldmapping().createUnifiedFieldmapping()
                .request(req)
                .call();

        if (res.fieldmapping().isPresent()) {
            System.out.println(res.fieldmapping().get());
        }
    }
}
```

### Parameters

| Parameter                                           | Type                                                | Required                                            | Description                                         |
| --------------------------------------------------- | --------------------------------------------------- | --------------------------------------------------- | --------------------------------------------------- |
| `request`                                           | [Fieldmapping](../../models/shared/Fieldmapping.md) | :heavy_check_mark:                                  | The request object to use for the request.          |

### Response

**[CreateUnifiedFieldmappingResponse](../../models/operations/CreateUnifiedFieldmappingResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getUnifiedFieldmapping

Retrieve field mappings

### Example Usage

<!-- UsageSnippet language="java" operationID="getUnifiedFieldmapping" method="get" path="/unified/fieldmapping/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetUnifiedFieldmappingRequest;
import to.unified.unified_java_sdk.models.operations.GetUnifiedFieldmappingResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetUnifiedFieldmappingRequest req = GetUnifiedFieldmappingRequest.builder()
                .id("<id>")
                .build();

        GetUnifiedFieldmappingResponse res = sdk.fieldmapping().getUnifiedFieldmapping()
                .request(req)
                .call();

        if (res.fieldmapping().isPresent()) {
            System.out.println(res.fieldmapping().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [GetUnifiedFieldmappingRequest](../../models/operations/GetUnifiedFieldmappingRequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[GetUnifiedFieldmappingResponse](../../models/operations/GetUnifiedFieldmappingResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listUnifiedFieldmappings

List field mappings

### Example Usage

<!-- UsageSnippet language="java" operationID="listUnifiedFieldmappings" method="get" path="/unified/fieldmapping" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListUnifiedFieldmappingsResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListUnifiedFieldmappingsResponse res = sdk.fieldmapping().listUnifiedFieldmappings()
                .call();

        if (res.fieldmappings().isPresent()) {
            System.out.println(res.fieldmappings().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                     | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `request`                                                                                     | [ListUnifiedFieldmappingsRequest](../../models/operations/ListUnifiedFieldmappingsRequest.md) | :heavy_check_mark:                                                                            | The request object to use for the request.                                                    |

### Response

**[ListUnifiedFieldmappingsResponse](../../models/operations/ListUnifiedFieldmappingsResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## patchUnifiedFieldmapping

Update field mappings

### Example Usage

<!-- UsageSnippet language="java" operationID="patchUnifiedFieldmapping" method="patch" path="/unified/fieldmapping/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.PatchUnifiedFieldmappingRequest;
import to.unified.unified_java_sdk.models.operations.PatchUnifiedFieldmappingResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        PatchUnifiedFieldmappingRequest req = PatchUnifiedFieldmappingRequest.builder()
                .fieldmapping(Fieldmapping.builder()
                    .integrationType("<value>")
                    .mappings(List.of())
                    .objectType(FieldmappingObjectType.FORMS_FORM)
                    .build())
                .id("<id>")
                .build();

        PatchUnifiedFieldmappingResponse res = sdk.fieldmapping().patchUnifiedFieldmapping()
                .request(req)
                .call();

        if (res.fieldmapping().isPresent()) {
            System.out.println(res.fieldmapping().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                     | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `request`                                                                                     | [PatchUnifiedFieldmappingRequest](../../models/operations/PatchUnifiedFieldmappingRequest.md) | :heavy_check_mark:                                                                            | The request object to use for the request.                                                    |

### Response

**[PatchUnifiedFieldmappingResponse](../../models/operations/PatchUnifiedFieldmappingResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## removeUnifiedFieldmapping

Remove field mappings

### Example Usage

<!-- UsageSnippet language="java" operationID="removeUnifiedFieldmapping" method="delete" path="/unified/fieldmapping/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.RemoveUnifiedFieldmappingRequest;
import to.unified.unified_java_sdk.models.operations.RemoveUnifiedFieldmappingResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        RemoveUnifiedFieldmappingRequest req = RemoveUnifiedFieldmappingRequest.builder()
                .id("<id>")
                .build();

        RemoveUnifiedFieldmappingResponse res = sdk.fieldmapping().removeUnifiedFieldmapping()
                .request(req)
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                                       | Type                                                                                            | Required                                                                                        | Description                                                                                     |
| ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `request`                                                                                       | [RemoveUnifiedFieldmappingRequest](../../models/operations/RemoveUnifiedFieldmappingRequest.md) | :heavy_check_mark:                                                                              | The request object to use for the request.                                                      |

### Response

**[RemoveUnifiedFieldmappingResponse](../../models/operations/RemoveUnifiedFieldmappingResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## updateUnifiedFieldmapping

Update field mappings

### Example Usage

<!-- UsageSnippet language="java" operationID="updateUnifiedFieldmapping" method="put" path="/unified/fieldmapping/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.UpdateUnifiedFieldmappingRequest;
import to.unified.unified_java_sdk.models.operations.UpdateUnifiedFieldmappingResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        UpdateUnifiedFieldmappingRequest req = UpdateUnifiedFieldmappingRequest.builder()
                .fieldmapping(Fieldmapping.builder()
                    .integrationType("<value>")
                    .mappings(List.of())
                    .objectType(FieldmappingObjectType.GENAI_EMBEDDING)
                    .build())
                .id("<id>")
                .build();

        UpdateUnifiedFieldmappingResponse res = sdk.fieldmapping().updateUnifiedFieldmapping()
                .request(req)
                .call();

        if (res.fieldmapping().isPresent()) {
            System.out.println(res.fieldmapping().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                       | Type                                                                                            | Required                                                                                        | Description                                                                                     |
| ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `request`                                                                                       | [UpdateUnifiedFieldmappingRequest](../../models/operations/UpdateUnifiedFieldmappingRequest.md) | :heavy_check_mark:                                                                              | The request object to use for the request.                                                      |

### Response

**[UpdateUnifiedFieldmappingResponse](../../models/operations/UpdateUnifiedFieldmappingResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |