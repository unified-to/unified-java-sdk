# Resident

## Overview

### Available Operations

* [createPropertyResident](#createpropertyresident) - Create a resident
* [getPropertyResident](#getpropertyresident) - Retrieve a resident
* [listPropertyResidents](#listpropertyresidents) - List all residents
* [patchPropertyResident](#patchpropertyresident) - Update a resident
* [removePropertyResident](#removepropertyresident) - Remove a resident
* [updatePropertyResident](#updatepropertyresident) - Update a resident

## createPropertyResident

Creates a PropertyResident. Provide the unified PropertyResident fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyResident.

### Example Usage

<!-- UsageSnippet language="java" operationID="createPropertyResident" method="post" path="/property/{connection_id}/resident" example="property_resident" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreatePropertyResidentRequest;
import to.unified.unified_java_sdk.models.operations.CreatePropertyResidentResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        CreatePropertyResidentRequest req = CreatePropertyResidentRequest.builder()
                .propertyResident(PropertyResident.builder()
                    .balanceAmount(1150d)
                    .createdAt(OffsetDateTime.parse("2020-07-09T03:49:17.269Z"))
                    .currency("USD")
                    .emails(List.of(
                        PropertyEmail.builder()
                            .email("sallie.daniel@hotmail.com")
                            .type(PropertyEmailType.HOME)
                            .build()))
                    .firstName("Sallie")
                    .id("d601c741-0575-4f98-b0aa-7bb740d03abb")
                    .lastName("Daniel")
                    .metadata(List.of())
                    .moveInAt(OffsetDateTime.parse("2022-12-15T17:17:10.101Z"))
                    .name("Sallie Daniel")
                    .notes("Ait canto arguo optio ventus adiuvo odio abeo.")
                    .status(PropertyResidentStatus.OTHER)
                    .telephones(List.of(
                        PropertyTelephone.builder()
                            .telephone("+13365370073")
                            .type(PropertyTelephoneType.MOBILE)
                            .build()))
                    .type(PropertyResidentType.CO_RESIDENT)
                    .updatedAt(OffsetDateTime.parse("2021-12-31T18:03:59.418Z"))
                    .build())
                .connectionId("<id>")
                .build();

        CreatePropertyResidentResponse res = sdk.resident().createPropertyResident()
                .request(req)
                .call();

        if (res.propertyResident().isPresent()) {
            System.out.println(res.propertyResident().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [CreatePropertyResidentRequest](../../models/operations/CreatePropertyResidentRequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[CreatePropertyResidentResponse](../../models/operations/CreatePropertyResidentResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getPropertyResident

Retrieves a single PropertyResident by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="java" operationID="getPropertyResident" method="get" path="/property/{connection_id}/resident/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetPropertyResidentRequest;
import to.unified.unified_java_sdk.models.operations.GetPropertyResidentResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetPropertyResidentRequest req = GetPropertyResidentRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        GetPropertyResidentResponse res = sdk.resident().getPropertyResident()
                .request(req)
                .call();

        if (res.propertyResident().isPresent()) {
            System.out.println(res.propertyResident().get());
        }
    }
}
```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `request`                                                                           | [GetPropertyResidentRequest](../../models/operations/GetPropertyResidentRequest.md) | :heavy_check_mark:                                                                  | The request object to use for the request.                                          |

### Response

**[GetPropertyResidentResponse](../../models/operations/GetPropertyResidentResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listPropertyResidents

Returns a list of PropertyResidents. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="java" operationID="listPropertyResidents" method="get" path="/property/{connection_id}/resident" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListPropertyResidentsRequest;
import to.unified.unified_java_sdk.models.operations.ListPropertyResidentsResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListPropertyResidentsRequest req = ListPropertyResidentsRequest.builder()
                .connectionId("<id>")
                .build();

        ListPropertyResidentsResponse res = sdk.resident().listPropertyResidents()
                .request(req)
                .call();

        if (res.propertyResidents().isPresent()) {
            System.out.println(res.propertyResidents().get());
        }
    }
}
```

### Parameters

| Parameter                                                                               | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `request`                                                                               | [ListPropertyResidentsRequest](../../models/operations/ListPropertyResidentsRequest.md) | :heavy_check_mark:                                                                      | The request object to use for the request.                                              |

### Response

**[ListPropertyResidentsResponse](../../models/operations/ListPropertyResidentsResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## patchPropertyResident

Updates the PropertyResident identified by `id`. Provide the unified PropertyResident fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="patchPropertyResident" method="patch" path="/property/{connection_id}/resident/{id}" example="property_resident" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.PatchPropertyResidentRequest;
import to.unified.unified_java_sdk.models.operations.PatchPropertyResidentResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        PatchPropertyResidentRequest req = PatchPropertyResidentRequest.builder()
                .propertyResident(PropertyResident.builder()
                    .balanceAmount(1150d)
                    .createdAt(OffsetDateTime.parse("2020-07-09T03:49:17.269Z"))
                    .currency("USD")
                    .emails(List.of(
                        PropertyEmail.builder()
                            .email("sallie.daniel@hotmail.com")
                            .type(PropertyEmailType.HOME)
                            .build()))
                    .firstName("Sallie")
                    .id("2b115fc6-a9b4-4b9a-a03e-1620c20ebfdd")
                    .lastName("Daniel")
                    .metadata(List.of())
                    .moveInAt(OffsetDateTime.parse("2022-12-15T17:17:10.101Z"))
                    .name("Sallie Daniel")
                    .notes("Ait canto arguo optio ventus adiuvo odio abeo.")
                    .status(PropertyResidentStatus.OTHER)
                    .telephones(List.of(
                        PropertyTelephone.builder()
                            .telephone("+13365370073")
                            .type(PropertyTelephoneType.MOBILE)
                            .build()))
                    .type(PropertyResidentType.CO_RESIDENT)
                    .updatedAt(OffsetDateTime.parse("2021-12-31T18:03:59.421Z"))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        PatchPropertyResidentResponse res = sdk.resident().patchPropertyResident()
                .request(req)
                .call();

        if (res.propertyResident().isPresent()) {
            System.out.println(res.propertyResident().get());
        }
    }
}
```

### Parameters

| Parameter                                                                               | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `request`                                                                               | [PatchPropertyResidentRequest](../../models/operations/PatchPropertyResidentRequest.md) | :heavy_check_mark:                                                                      | The request object to use for the request.                                              |

### Response

**[PatchPropertyResidentResponse](../../models/operations/PatchPropertyResidentResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## removePropertyResident

Deletes the PropertyResident identified by `id`.

### Example Usage

<!-- UsageSnippet language="java" operationID="removePropertyResident" method="delete" path="/property/{connection_id}/resident/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.RemovePropertyResidentRequest;
import to.unified.unified_java_sdk.models.operations.RemovePropertyResidentResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        RemovePropertyResidentRequest req = RemovePropertyResidentRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        RemovePropertyResidentResponse res = sdk.resident().removePropertyResident()
                .request(req)
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [RemovePropertyResidentRequest](../../models/operations/RemovePropertyResidentRequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[RemovePropertyResidentResponse](../../models/operations/RemovePropertyResidentResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## updatePropertyResident

Updates the PropertyResident identified by `id`. Provide the unified PropertyResident fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="updatePropertyResident" method="put" path="/property/{connection_id}/resident/{id}" example="property_resident" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.UpdatePropertyResidentRequest;
import to.unified.unified_java_sdk.models.operations.UpdatePropertyResidentResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        UpdatePropertyResidentRequest req = UpdatePropertyResidentRequest.builder()
                .propertyResident(PropertyResident.builder()
                    .balanceAmount(1150d)
                    .createdAt(OffsetDateTime.parse("2020-07-09T03:49:17.269Z"))
                    .currency("USD")
                    .emails(List.of(
                        PropertyEmail.builder()
                            .email("sallie.daniel@hotmail.com")
                            .type(PropertyEmailType.HOME)
                            .build()))
                    .firstName("Sallie")
                    .id("2b115fc6-a9b4-4b9a-a03e-1620c20ebfdd")
                    .lastName("Daniel")
                    .metadata(List.of())
                    .moveInAt(OffsetDateTime.parse("2022-12-15T17:17:10.101Z"))
                    .name("Sallie Daniel")
                    .notes("Ait canto arguo optio ventus adiuvo odio abeo.")
                    .status(PropertyResidentStatus.OTHER)
                    .telephones(List.of(
                        PropertyTelephone.builder()
                            .telephone("+13365370073")
                            .type(PropertyTelephoneType.MOBILE)
                            .build()))
                    .type(PropertyResidentType.CO_RESIDENT)
                    .updatedAt(OffsetDateTime.parse("2021-12-31T18:03:59.421Z"))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        UpdatePropertyResidentResponse res = sdk.resident().updatePropertyResident()
                .request(req)
                .call();

        if (res.propertyResident().isPresent()) {
            System.out.println(res.propertyResident().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [UpdatePropertyResidentRequest](../../models/operations/UpdatePropertyResidentRequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[UpdatePropertyResidentResponse](../../models/operations/UpdatePropertyResidentResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |