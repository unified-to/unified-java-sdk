# Reservation

## Overview

### Available Operations

* [createCommerceReservation](#createcommercereservation) - Create a reservation
* [createPropertyReservation](#createpropertyreservation) - Create a reservation
* [getCommerceReservation](#getcommercereservation) - Retrieve a reservation
* [getPropertyReservation](#getpropertyreservation) - Retrieve a reservation
* [listCommerceReservations](#listcommercereservations) - List all reservations
* [listPropertyReservations](#listpropertyreservations) - List all reservations
* [patchCommerceReservation](#patchcommercereservation) - Update a reservation
* [patchPropertyReservation](#patchpropertyreservation) - Update a reservation
* [removeCommerceReservation](#removecommercereservation) - Remove a reservation
* [removePropertyReservation](#removepropertyreservation) - Remove a reservation
* [updateCommerceReservation](#updatecommercereservation) - Update a reservation
* [updatePropertyReservation](#updatepropertyreservation) - Update a reservation

## createCommerceReservation

Creates a CommerceReservation. Provide the unified CommerceReservation fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created CommerceReservation.

### Example Usage

<!-- UsageSnippet language="java" operationID="createCommerceReservation" method="post" path="/commerce/{connection_id}/reservation" example="commerce_reservation" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreateCommerceReservationRequest;
import to.unified.unified_java_sdk.models.operations.CreateCommerceReservationResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        CreateCommerceReservationRequest req = CreateCommerceReservationRequest.builder()
                .commerceReservation(CommerceReservation.builder()
                    .createdAt(OffsetDateTime.parse("2021-12-14T19:50:31.151Z"))
                    .endAt(OffsetDateTime.parse("2022-01-01T22:00:17.868Z"))
                    .guestEmail("alford.schiller@icloud.com")
                    .guestName("Alford Schiller")
                    .guestPhone("(849) 626-2062")
                    .id("52481d59-11e4-4b5a-80ad-417dbc623c0c")
                    .metadata(List.of())
                    .notes("Despecto stultus calculus.")
                    .size(10d)
                    .startAt(OffsetDateTime.parse("2021-12-18T00:40:25.125Z"))
                    .status(CommerceReservationStatus.PENDING)
                    .updatedAt(OffsetDateTime.parse("2023-01-17T19:08:31.680Z"))
                    .url("https://wee-tuba.biz/")
                    .build())
                .connectionId("<id>")
                .build();

        CreateCommerceReservationResponse res = sdk.reservation().createCommerceReservation()
                .request(req)
                .call();

        if (res.commerceReservation().isPresent()) {
            System.out.println(res.commerceReservation().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                       | Type                                                                                            | Required                                                                                        | Description                                                                                     |
| ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `request`                                                                                       | [CreateCommerceReservationRequest](../../models/operations/CreateCommerceReservationRequest.md) | :heavy_check_mark:                                                                              | The request object to use for the request.                                                      |

### Response

**[CreateCommerceReservationResponse](../../models/operations/CreateCommerceReservationResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## createPropertyReservation

Creates a PropertyReservation. Provide the unified PropertyReservation fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyReservation.

### Example Usage

<!-- UsageSnippet language="java" operationID="createPropertyReservation" method="post" path="/property/{connection_id}/reservation" example="property_reservation" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreatePropertyReservationRequest;
import to.unified.unified_java_sdk.models.operations.CreatePropertyReservationResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        CreatePropertyReservationRequest req = CreatePropertyReservationRequest.builder()
                .propertyReservation(PropertyReservation.builder()
                    .adults(4d)
                    .balanceAmount(2181.6)
                    .children(2d)
                    .confirmationCode("TDDQ88ZYCY")
                    .createdAt(OffsetDateTime.parse("2022-06-03T01:40:03.655Z"))
                    .currency("USD")
                    .endAt(OffsetDateTime.parse("2022-10-06T17:17:08.838Z"))
                    .estimatedDepartureTime("10:00")
                    .guestEmail("mariam.metz@hotmail.com")
                    .guestName("Mariam Metz")
                    .guests(6d)
                    .id("985c7bb3-0b85-419f-87b3-b52053ca6dd4")
                    .lineItems(List.of(
                        PropertyLineitem.builder()
                            .amount(1980d)
                            .description("11 nights")
                            .isMandatory(true)
                            .name("Accommodation")
                            .type(PropertyLineitemType.BASE)
                            .build(),
                        PropertyLineitem.builder()
                            .amount(162d)
                            .isMandatory(true)
                            .name("Cleaning fee")
                            .type(PropertyLineitemType.FEE)
                            .build(),
                        PropertyLineitem.builder()
                            .amount(237.6)
                            .isMandatory(true)
                            .name("Lodging tax")
                            .type(PropertyLineitemType.TAX)
                            .build(),
                        PropertyLineitem.builder()
                            .amount(-198d)
                            .isMandatory(false)
                            .name("Weekly discount")
                            .type(PropertyLineitemType.DISCOUNT)
                            .build()))
                    .metadata(List.of())
                    .nights(11d)
                    .notes("Volva quas trepide vae earum temptatio tertius dedico adfectus veniam.")
                    .paidAmount(0d)
                    .pets(1d)
                    .source("Vrbo")
                    .startAt(OffsetDateTime.parse("2022-09-25T17:17:08.838Z"))
                    .status(PropertyReservationStatus.PENDING)
                    .totalAmount(2181.6)
                    .updatedAt(OffsetDateTime.parse("2022-11-22T03:03:07.656Z"))
                    .webUrl("https://winged-lox.name/")
                    .build())
                .connectionId("<id>")
                .build();

        CreatePropertyReservationResponse res = sdk.reservation().createPropertyReservation()
                .request(req)
                .call();

        if (res.propertyReservation().isPresent()) {
            System.out.println(res.propertyReservation().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                       | Type                                                                                            | Required                                                                                        | Description                                                                                     |
| ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `request`                                                                                       | [CreatePropertyReservationRequest](../../models/operations/CreatePropertyReservationRequest.md) | :heavy_check_mark:                                                                              | The request object to use for the request.                                                      |

### Response

**[CreatePropertyReservationResponse](../../models/operations/CreatePropertyReservationResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getCommerceReservation

Retrieves a single CommerceReservation by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="java" operationID="getCommerceReservation" method="get" path="/commerce/{connection_id}/reservation/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetCommerceReservationRequest;
import to.unified.unified_java_sdk.models.operations.GetCommerceReservationResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetCommerceReservationRequest req = GetCommerceReservationRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        GetCommerceReservationResponse res = sdk.reservation().getCommerceReservation()
                .request(req)
                .call();

        if (res.commerceReservation().isPresent()) {
            System.out.println(res.commerceReservation().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [GetCommerceReservationRequest](../../models/operations/GetCommerceReservationRequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[GetCommerceReservationResponse](../../models/operations/GetCommerceReservationResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getPropertyReservation

Retrieves a single PropertyReservation by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="java" operationID="getPropertyReservation" method="get" path="/property/{connection_id}/reservation/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetPropertyReservationRequest;
import to.unified.unified_java_sdk.models.operations.GetPropertyReservationResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetPropertyReservationRequest req = GetPropertyReservationRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        GetPropertyReservationResponse res = sdk.reservation().getPropertyReservation()
                .request(req)
                .call();

        if (res.propertyReservation().isPresent()) {
            System.out.println(res.propertyReservation().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [GetPropertyReservationRequest](../../models/operations/GetPropertyReservationRequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[GetPropertyReservationResponse](../../models/operations/GetPropertyReservationResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listCommerceReservations

Returns a list of CommerceReservations. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="java" operationID="listCommerceReservations" method="get" path="/commerce/{connection_id}/reservation" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListCommerceReservationsRequest;
import to.unified.unified_java_sdk.models.operations.ListCommerceReservationsResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListCommerceReservationsRequest req = ListCommerceReservationsRequest.builder()
                .connectionId("<id>")
                .build();

        ListCommerceReservationsResponse res = sdk.reservation().listCommerceReservations()
                .request(req)
                .call();

        if (res.commerceReservations().isPresent()) {
            System.out.println(res.commerceReservations().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                     | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `request`                                                                                     | [ListCommerceReservationsRequest](../../models/operations/ListCommerceReservationsRequest.md) | :heavy_check_mark:                                                                            | The request object to use for the request.                                                    |

### Response

**[ListCommerceReservationsResponse](../../models/operations/ListCommerceReservationsResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listPropertyReservations

Returns a list of PropertyReservations. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="java" operationID="listPropertyReservations" method="get" path="/property/{connection_id}/reservation" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListPropertyReservationsRequest;
import to.unified.unified_java_sdk.models.operations.ListPropertyReservationsResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListPropertyReservationsRequest req = ListPropertyReservationsRequest.builder()
                .connectionId("<id>")
                .build();

        ListPropertyReservationsResponse res = sdk.reservation().listPropertyReservations()
                .request(req)
                .call();

        if (res.propertyReservations().isPresent()) {
            System.out.println(res.propertyReservations().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                     | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `request`                                                                                     | [ListPropertyReservationsRequest](../../models/operations/ListPropertyReservationsRequest.md) | :heavy_check_mark:                                                                            | The request object to use for the request.                                                    |

### Response

**[ListPropertyReservationsResponse](../../models/operations/ListPropertyReservationsResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## patchCommerceReservation

Updates the CommerceReservation identified by `id`. Provide the unified CommerceReservation fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="patchCommerceReservation" method="patch" path="/commerce/{connection_id}/reservation/{id}" example="commerce_reservation" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.PatchCommerceReservationRequest;
import to.unified.unified_java_sdk.models.operations.PatchCommerceReservationResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        PatchCommerceReservationRequest req = PatchCommerceReservationRequest.builder()
                .commerceReservation(CommerceReservation.builder()
                    .createdAt(OffsetDateTime.parse("2021-12-14T19:50:31.151Z"))
                    .endAt(OffsetDateTime.parse("2022-01-01T22:00:17.868Z"))
                    .guestEmail("alford.schiller@icloud.com")
                    .guestName("Alford Schiller")
                    .guestPhone("(849) 626-2062")
                    .id("3533607c-0dac-4804-8f29-74fff0060f2b")
                    .metadata(List.of())
                    .notes("Despecto stultus calculus.")
                    .size(10d)
                    .startAt(OffsetDateTime.parse("2021-12-18T00:40:25.125Z"))
                    .status(CommerceReservationStatus.PENDING)
                    .updatedAt(OffsetDateTime.parse("2023-01-17T19:08:31.680Z"))
                    .url("https://wee-tuba.biz/")
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        PatchCommerceReservationResponse res = sdk.reservation().patchCommerceReservation()
                .request(req)
                .call();

        if (res.commerceReservation().isPresent()) {
            System.out.println(res.commerceReservation().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                     | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `request`                                                                                     | [PatchCommerceReservationRequest](../../models/operations/PatchCommerceReservationRequest.md) | :heavy_check_mark:                                                                            | The request object to use for the request.                                                    |

### Response

**[PatchCommerceReservationResponse](../../models/operations/PatchCommerceReservationResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## patchPropertyReservation

Updates the PropertyReservation identified by `id`. Provide the unified PropertyReservation fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="patchPropertyReservation" method="patch" path="/property/{connection_id}/reservation/{id}" example="property_reservation" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.PatchPropertyReservationRequest;
import to.unified.unified_java_sdk.models.operations.PatchPropertyReservationResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        PatchPropertyReservationRequest req = PatchPropertyReservationRequest.builder()
                .propertyReservation(PropertyReservation.builder()
                    .adults(4d)
                    .balanceAmount(2181.6)
                    .children(2d)
                    .confirmationCode("TDDQ88ZYCY")
                    .createdAt(OffsetDateTime.parse("2022-06-03T01:40:03.655Z"))
                    .currency("USD")
                    .endAt(OffsetDateTime.parse("2022-10-06T17:17:08.838Z"))
                    .estimatedDepartureTime("10:00")
                    .guestEmail("mariam.metz@hotmail.com")
                    .guestName("Mariam Metz")
                    .guests(6d)
                    .id("72f0e79b-f195-48f0-9cb7-a5195bbb4a10")
                    .lineItems(List.of(
                        PropertyLineitem.builder()
                            .amount(1980d)
                            .description("11 nights")
                            .isMandatory(true)
                            .name("Accommodation")
                            .type(PropertyLineitemType.BASE)
                            .build(),
                        PropertyLineitem.builder()
                            .amount(162d)
                            .isMandatory(true)
                            .name("Cleaning fee")
                            .type(PropertyLineitemType.FEE)
                            .build(),
                        PropertyLineitem.builder()
                            .amount(237.6)
                            .isMandatory(true)
                            .name("Lodging tax")
                            .type(PropertyLineitemType.TAX)
                            .build(),
                        PropertyLineitem.builder()
                            .amount(-198d)
                            .isMandatory(false)
                            .name("Weekly discount")
                            .type(PropertyLineitemType.DISCOUNT)
                            .build()))
                    .metadata(List.of())
                    .nights(11d)
                    .notes("Volva quas trepide vae earum temptatio tertius dedico adfectus veniam.")
                    .paidAmount(0d)
                    .pets(1d)
                    .source("Vrbo")
                    .startAt(OffsetDateTime.parse("2022-09-25T17:17:08.838Z"))
                    .status(PropertyReservationStatus.PENDING)
                    .totalAmount(2181.6)
                    .updatedAt(OffsetDateTime.parse("2022-11-22T03:03:07.657Z"))
                    .webUrl("https://winged-lox.name/")
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        PatchPropertyReservationResponse res = sdk.reservation().patchPropertyReservation()
                .request(req)
                .call();

        if (res.propertyReservation().isPresent()) {
            System.out.println(res.propertyReservation().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                     | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `request`                                                                                     | [PatchPropertyReservationRequest](../../models/operations/PatchPropertyReservationRequest.md) | :heavy_check_mark:                                                                            | The request object to use for the request.                                                    |

### Response

**[PatchPropertyReservationResponse](../../models/operations/PatchPropertyReservationResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## removeCommerceReservation

Deletes the CommerceReservation identified by `id`.

### Example Usage

<!-- UsageSnippet language="java" operationID="removeCommerceReservation" method="delete" path="/commerce/{connection_id}/reservation/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.RemoveCommerceReservationRequest;
import to.unified.unified_java_sdk.models.operations.RemoveCommerceReservationResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        RemoveCommerceReservationRequest req = RemoveCommerceReservationRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        RemoveCommerceReservationResponse res = sdk.reservation().removeCommerceReservation()
                .request(req)
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                                       | Type                                                                                            | Required                                                                                        | Description                                                                                     |
| ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `request`                                                                                       | [RemoveCommerceReservationRequest](../../models/operations/RemoveCommerceReservationRequest.md) | :heavy_check_mark:                                                                              | The request object to use for the request.                                                      |

### Response

**[RemoveCommerceReservationResponse](../../models/operations/RemoveCommerceReservationResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## removePropertyReservation

Deletes the PropertyReservation identified by `id`.

### Example Usage

<!-- UsageSnippet language="java" operationID="removePropertyReservation" method="delete" path="/property/{connection_id}/reservation/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.RemovePropertyReservationRequest;
import to.unified.unified_java_sdk.models.operations.RemovePropertyReservationResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        RemovePropertyReservationRequest req = RemovePropertyReservationRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        RemovePropertyReservationResponse res = sdk.reservation().removePropertyReservation()
                .request(req)
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                                       | Type                                                                                            | Required                                                                                        | Description                                                                                     |
| ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `request`                                                                                       | [RemovePropertyReservationRequest](../../models/operations/RemovePropertyReservationRequest.md) | :heavy_check_mark:                                                                              | The request object to use for the request.                                                      |

### Response

**[RemovePropertyReservationResponse](../../models/operations/RemovePropertyReservationResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## updateCommerceReservation

Updates the CommerceReservation identified by `id`. Provide the unified CommerceReservation fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="updateCommerceReservation" method="put" path="/commerce/{connection_id}/reservation/{id}" example="commerce_reservation" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.UpdateCommerceReservationRequest;
import to.unified.unified_java_sdk.models.operations.UpdateCommerceReservationResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        UpdateCommerceReservationRequest req = UpdateCommerceReservationRequest.builder()
                .commerceReservation(CommerceReservation.builder()
                    .createdAt(OffsetDateTime.parse("2021-12-14T19:50:31.151Z"))
                    .endAt(OffsetDateTime.parse("2022-01-01T22:00:17.868Z"))
                    .guestEmail("alford.schiller@icloud.com")
                    .guestName("Alford Schiller")
                    .guestPhone("(849) 626-2062")
                    .id("3533607c-0dac-4804-8f29-74fff0060f2b")
                    .metadata(List.of())
                    .notes("Despecto stultus calculus.")
                    .size(10d)
                    .startAt(OffsetDateTime.parse("2021-12-18T00:40:25.125Z"))
                    .status(CommerceReservationStatus.PENDING)
                    .updatedAt(OffsetDateTime.parse("2023-01-17T19:08:31.680Z"))
                    .url("https://wee-tuba.biz/")
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        UpdateCommerceReservationResponse res = sdk.reservation().updateCommerceReservation()
                .request(req)
                .call();

        if (res.commerceReservation().isPresent()) {
            System.out.println(res.commerceReservation().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                       | Type                                                                                            | Required                                                                                        | Description                                                                                     |
| ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `request`                                                                                       | [UpdateCommerceReservationRequest](../../models/operations/UpdateCommerceReservationRequest.md) | :heavy_check_mark:                                                                              | The request object to use for the request.                                                      |

### Response

**[UpdateCommerceReservationResponse](../../models/operations/UpdateCommerceReservationResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## updatePropertyReservation

Updates the PropertyReservation identified by `id`. Provide the unified PropertyReservation fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="updatePropertyReservation" method="put" path="/property/{connection_id}/reservation/{id}" example="property_reservation" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.UpdatePropertyReservationRequest;
import to.unified.unified_java_sdk.models.operations.UpdatePropertyReservationResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        UpdatePropertyReservationRequest req = UpdatePropertyReservationRequest.builder()
                .propertyReservation(PropertyReservation.builder()
                    .adults(4d)
                    .balanceAmount(2181.6)
                    .children(2d)
                    .confirmationCode("TDDQ88ZYCY")
                    .createdAt(OffsetDateTime.parse("2022-06-03T01:40:03.655Z"))
                    .currency("USD")
                    .endAt(OffsetDateTime.parse("2022-10-06T17:17:08.838Z"))
                    .estimatedDepartureTime("10:00")
                    .guestEmail("mariam.metz@hotmail.com")
                    .guestName("Mariam Metz")
                    .guests(6d)
                    .id("72f0e79b-f195-48f0-9cb7-a5195bbb4a10")
                    .lineItems(List.of(
                        PropertyLineitem.builder()
                            .amount(1980d)
                            .description("11 nights")
                            .isMandatory(true)
                            .name("Accommodation")
                            .type(PropertyLineitemType.BASE)
                            .build(),
                        PropertyLineitem.builder()
                            .amount(162d)
                            .isMandatory(true)
                            .name("Cleaning fee")
                            .type(PropertyLineitemType.FEE)
                            .build(),
                        PropertyLineitem.builder()
                            .amount(237.6)
                            .isMandatory(true)
                            .name("Lodging tax")
                            .type(PropertyLineitemType.TAX)
                            .build(),
                        PropertyLineitem.builder()
                            .amount(-198d)
                            .isMandatory(false)
                            .name("Weekly discount")
                            .type(PropertyLineitemType.DISCOUNT)
                            .build()))
                    .metadata(List.of())
                    .nights(11d)
                    .notes("Volva quas trepide vae earum temptatio tertius dedico adfectus veniam.")
                    .paidAmount(0d)
                    .pets(1d)
                    .source("Vrbo")
                    .startAt(OffsetDateTime.parse("2022-09-25T17:17:08.838Z"))
                    .status(PropertyReservationStatus.PENDING)
                    .totalAmount(2181.6)
                    .updatedAt(OffsetDateTime.parse("2022-11-22T03:03:07.657Z"))
                    .webUrl("https://winged-lox.name/")
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        UpdatePropertyReservationResponse res = sdk.reservation().updatePropertyReservation()
                .request(req)
                .call();

        if (res.propertyReservation().isPresent()) {
            System.out.println(res.propertyReservation().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                       | Type                                                                                            | Required                                                                                        | Description                                                                                     |
| ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `request`                                                                                       | [UpdatePropertyReservationRequest](../../models/operations/UpdatePropertyReservationRequest.md) | :heavy_check_mark:                                                                              | The request object to use for the request.                                                      |

### Response

**[UpdatePropertyReservationResponse](../../models/operations/UpdatePropertyReservationResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |