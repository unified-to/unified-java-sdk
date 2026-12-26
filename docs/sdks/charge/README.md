# Charge

## Overview

### Available Operations

* [createPropertyCharge](#createpropertycharge) - Create a charge
* [getPropertyCharge](#getpropertycharge) - Retrieve a charge
* [listPropertyCharges](#listpropertycharges) - List all charges
* [patchPropertyCharge](#patchpropertycharge) - Update a charge
* [removePropertyCharge](#removepropertycharge) - Remove a charge
* [updatePropertyCharge](#updatepropertycharge) - Update a charge

## createPropertyCharge

Creates a PropertyCharge. Provide the unified PropertyCharge fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyCharge.

### Example Usage

<!-- UsageSnippet language="java" operationID="createPropertyCharge" method="post" path="/property/{connection_id}/charge" example="property_charge" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreatePropertyChargeRequest;
import to.unified.unified_java_sdk.models.operations.CreatePropertyChargeResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        CreatePropertyChargeRequest req = CreatePropertyChargeRequest.builder()
                .propertyCharge(PropertyCharge.builder()
                    .balanceAmount(2174d)
                    .createdAt(OffsetDateTime.parse("2020-02-13T15:06:35.052Z"))
                    .currency("USD")
                    .dueAt(OffsetDateTime.parse("2023-06-13T08:54:02.758Z"))
                    .id("f1daff3f-e973-4d93-a09d-d77150f27482")
                    .isRecurring(true)
                    .metadata(List.of())
                    .name("Rent")
                    .postedAt(OffsetDateTime.parse("2023-06-13T08:54:02.758Z"))
                    .totalAmount(2174d)
                    .type(PropertyChargeType.RENT)
                    .updatedAt(OffsetDateTime.parse("2021-08-09T13:34:54.584Z"))
                    .build())
                .connectionId("<id>")
                .build();

        CreatePropertyChargeResponse res = sdk.charge().createPropertyCharge()
                .request(req)
                .call();

        if (res.propertyCharge().isPresent()) {
            System.out.println(res.propertyCharge().get());
        }
    }
}
```

### Parameters

| Parameter                                                                             | Type                                                                                  | Required                                                                              | Description                                                                           |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `request`                                                                             | [CreatePropertyChargeRequest](../../models/operations/CreatePropertyChargeRequest.md) | :heavy_check_mark:                                                                    | The request object to use for the request.                                            |

### Response

**[CreatePropertyChargeResponse](../../models/operations/CreatePropertyChargeResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getPropertyCharge

Retrieves a single PropertyCharge by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="java" operationID="getPropertyCharge" method="get" path="/property/{connection_id}/charge/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetPropertyChargeRequest;
import to.unified.unified_java_sdk.models.operations.GetPropertyChargeResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetPropertyChargeRequest req = GetPropertyChargeRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        GetPropertyChargeResponse res = sdk.charge().getPropertyCharge()
                .request(req)
                .call();

        if (res.propertyCharge().isPresent()) {
            System.out.println(res.propertyCharge().get());
        }
    }
}
```

### Parameters

| Parameter                                                                       | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `request`                                                                       | [GetPropertyChargeRequest](../../models/operations/GetPropertyChargeRequest.md) | :heavy_check_mark:                                                              | The request object to use for the request.                                      |

### Response

**[GetPropertyChargeResponse](../../models/operations/GetPropertyChargeResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listPropertyCharges

Returns a list of PropertyCharges. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="java" operationID="listPropertyCharges" method="get" path="/property/{connection_id}/charge" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListPropertyChargesRequest;
import to.unified.unified_java_sdk.models.operations.ListPropertyChargesResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListPropertyChargesRequest req = ListPropertyChargesRequest.builder()
                .connectionId("<id>")
                .build();

        ListPropertyChargesResponse res = sdk.charge().listPropertyCharges()
                .request(req)
                .call();

        if (res.propertyCharges().isPresent()) {
            System.out.println(res.propertyCharges().get());
        }
    }
}
```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `request`                                                                           | [ListPropertyChargesRequest](../../models/operations/ListPropertyChargesRequest.md) | :heavy_check_mark:                                                                  | The request object to use for the request.                                          |

### Response

**[ListPropertyChargesResponse](../../models/operations/ListPropertyChargesResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## patchPropertyCharge

Updates the PropertyCharge identified by `id`. Provide the unified PropertyCharge fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="patchPropertyCharge" method="patch" path="/property/{connection_id}/charge/{id}" example="property_charge" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.PatchPropertyChargeRequest;
import to.unified.unified_java_sdk.models.operations.PatchPropertyChargeResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        PatchPropertyChargeRequest req = PatchPropertyChargeRequest.builder()
                .propertyCharge(PropertyCharge.builder()
                    .balanceAmount(2174d)
                    .createdAt(OffsetDateTime.parse("2020-02-13T15:06:35.052Z"))
                    .currency("USD")
                    .dueAt(OffsetDateTime.parse("2023-06-13T08:54:02.758Z"))
                    .id("9a9722a3-c455-477b-979c-4a418b6448f9")
                    .isRecurring(true)
                    .metadata(List.of())
                    .name("Rent")
                    .postedAt(OffsetDateTime.parse("2023-06-13T08:54:02.758Z"))
                    .totalAmount(2174d)
                    .type(PropertyChargeType.RENT)
                    .updatedAt(OffsetDateTime.parse("2021-08-09T13:34:54.586Z"))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        PatchPropertyChargeResponse res = sdk.charge().patchPropertyCharge()
                .request(req)
                .call();

        if (res.propertyCharge().isPresent()) {
            System.out.println(res.propertyCharge().get());
        }
    }
}
```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `request`                                                                           | [PatchPropertyChargeRequest](../../models/operations/PatchPropertyChargeRequest.md) | :heavy_check_mark:                                                                  | The request object to use for the request.                                          |

### Response

**[PatchPropertyChargeResponse](../../models/operations/PatchPropertyChargeResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## removePropertyCharge

Deletes the PropertyCharge identified by `id`.

### Example Usage

<!-- UsageSnippet language="java" operationID="removePropertyCharge" method="delete" path="/property/{connection_id}/charge/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.RemovePropertyChargeRequest;
import to.unified.unified_java_sdk.models.operations.RemovePropertyChargeResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        RemovePropertyChargeRequest req = RemovePropertyChargeRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        RemovePropertyChargeResponse res = sdk.charge().removePropertyCharge()
                .request(req)
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                             | Type                                                                                  | Required                                                                              | Description                                                                           |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `request`                                                                             | [RemovePropertyChargeRequest](../../models/operations/RemovePropertyChargeRequest.md) | :heavy_check_mark:                                                                    | The request object to use for the request.                                            |

### Response

**[RemovePropertyChargeResponse](../../models/operations/RemovePropertyChargeResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## updatePropertyCharge

Updates the PropertyCharge identified by `id`. Provide the unified PropertyCharge fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="updatePropertyCharge" method="put" path="/property/{connection_id}/charge/{id}" example="property_charge" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.UpdatePropertyChargeRequest;
import to.unified.unified_java_sdk.models.operations.UpdatePropertyChargeResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        UpdatePropertyChargeRequest req = UpdatePropertyChargeRequest.builder()
                .propertyCharge(PropertyCharge.builder()
                    .balanceAmount(2174d)
                    .createdAt(OffsetDateTime.parse("2020-02-13T15:06:35.052Z"))
                    .currency("USD")
                    .dueAt(OffsetDateTime.parse("2023-06-13T08:54:02.758Z"))
                    .id("9a9722a3-c455-477b-979c-4a418b6448f9")
                    .isRecurring(true)
                    .metadata(List.of())
                    .name("Rent")
                    .postedAt(OffsetDateTime.parse("2023-06-13T08:54:02.758Z"))
                    .totalAmount(2174d)
                    .type(PropertyChargeType.RENT)
                    .updatedAt(OffsetDateTime.parse("2021-08-09T13:34:54.586Z"))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        UpdatePropertyChargeResponse res = sdk.charge().updatePropertyCharge()
                .request(req)
                .call();

        if (res.propertyCharge().isPresent()) {
            System.out.println(res.propertyCharge().get());
        }
    }
}
```

### Parameters

| Parameter                                                                             | Type                                                                                  | Required                                                                              | Description                                                                           |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `request`                                                                             | [UpdatePropertyChargeRequest](../../models/operations/UpdatePropertyChargeRequest.md) | :heavy_check_mark:                                                                    | The request object to use for the request.                                            |

### Response

**[UpdatePropertyChargeResponse](../../models/operations/UpdatePropertyChargeResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |