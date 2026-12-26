# Vehicle

## Overview

### Available Operations

* [createDmsVehicle](#createdmsvehicle) - Create a vehicle
* [getDmsVehicle](#getdmsvehicle) - Retrieve a vehicle
* [listDmsVehicles](#listdmsvehicles) - List all vehicles
* [patchDmsVehicle](#patchdmsvehicle) - Update a vehicle
* [updateDmsVehicle](#updatedmsvehicle) - Update a vehicle

## createDmsVehicle

Creates a DmsVehicle. Provide the unified DmsVehicle fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created DmsVehicle.

### Example Usage

<!-- UsageSnippet language="java" operationID="createDmsVehicle" method="post" path="/dms/{connection_id}/vehicle" example="dms_vehicle" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreateDmsVehicleRequest;
import to.unified.unified_java_sdk.models.operations.CreateDmsVehicleResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        CreateDmsVehicleRequest req = CreateDmsVehicleRequest.builder()
                .dmsVehicle(DmsVehicle.builder()
                    .bodyStyle("Pickup")
                    .condition(Condition.NEW)
                    .costAmount(28171d)
                    .createdAt(OffsetDateTime.parse("2021-02-03T08:01:58.559Z"))
                    .currency("USD")
                    .description("2023 Citroën Silverado")
                    .exteriorColor("lavender")
                    .fuelType(FuelType.LPG)
                    .id("e93c37b1-b854-48c4-aeb0-9a53a94175f5")
                    .imageUrls(List.of(
                        "https://picsum.photos/seed/ltdtOU/497/577"))
                    .interiorColor("Gray")
                    .internetPriceAmount(29826d)
                    .isActive(true)
                    .isCertified(false)
                    .isInventory(true)
                    .isPublished(false)
                    .make("Citroën")
                    .metadata(List.of())
                    .model("Silverado")
                    .modelCode("PMU8KI")
                    .msrpAmount(33100d)
                    .odometer(23d)
                    .odometerUnit(DmsVehicleOdometerUnit.MILES)
                    .options(List.of(
                        DmsVehicleOption.builder()
                            .code("SXE")
                            .costAmount(350d)
                            .description("Navigation")
                            .priceAmount(350d)
                            .type(DmsVehicleOptionType.OTHER)
                            .build()))
                    .priceAmount(29926d)
                    .receivedAt(OffsetDateTime.parse("2021-02-03T08:01:58.559Z"))
                    .status(DmsVehicleStatus.OTHER)
                    .stockNumber("N12500")
                    .transmission("Automatic")
                    .type(DmsVehicleType.TRUCK)
                    .updatedAt(OffsetDateTime.parse("2023-01-21T20:38:41.242Z"))
                    .vin("C29ZDU474DDR70955")
                    .vinDecoded(PropertyDmsVehicleVinDecoded.builder()
                        .bodyStyle("Pickup")
                        .fuelType(PropertyDmsVehicleVinDecodedFuelType.LPG)
                        .make("CITROËN")
                        .model("Silverado")
                        .transmission("5-speed Automatic")
                        .trim("Base")
                        .year(2023d)
                        .build())
                    .warrantyExpiresAt(OffsetDateTime.parse("2022-03-28T09:10:09.889Z"))
                    .year(2023d)
                    .build())
                .connectionId("<id>")
                .build();

        CreateDmsVehicleResponse res = sdk.vehicle().createDmsVehicle()
                .request(req)
                .call();

        if (res.dmsVehicle().isPresent()) {
            System.out.println(res.dmsVehicle().get());
        }
    }
}
```

### Parameters

| Parameter                                                                     | Type                                                                          | Required                                                                      | Description                                                                   |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `request`                                                                     | [CreateDmsVehicleRequest](../../models/operations/CreateDmsVehicleRequest.md) | :heavy_check_mark:                                                            | The request object to use for the request.                                    |

### Response

**[CreateDmsVehicleResponse](../../models/operations/CreateDmsVehicleResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getDmsVehicle

Retrieves a single DmsVehicle by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="java" operationID="getDmsVehicle" method="get" path="/dms/{connection_id}/vehicle/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetDmsVehicleRequest;
import to.unified.unified_java_sdk.models.operations.GetDmsVehicleResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetDmsVehicleRequest req = GetDmsVehicleRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        GetDmsVehicleResponse res = sdk.vehicle().getDmsVehicle()
                .request(req)
                .call();

        if (res.dmsVehicle().isPresent()) {
            System.out.println(res.dmsVehicle().get());
        }
    }
}
```

### Parameters

| Parameter                                                               | Type                                                                    | Required                                                                | Description                                                             |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `request`                                                               | [GetDmsVehicleRequest](../../models/operations/GetDmsVehicleRequest.md) | :heavy_check_mark:                                                      | The request object to use for the request.                              |

### Response

**[GetDmsVehicleResponse](../../models/operations/GetDmsVehicleResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listDmsVehicles

Returns a list of DmsVehicles. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="java" operationID="listDmsVehicles" method="get" path="/dms/{connection_id}/vehicle" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListDmsVehiclesRequest;
import to.unified.unified_java_sdk.models.operations.ListDmsVehiclesResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListDmsVehiclesRequest req = ListDmsVehiclesRequest.builder()
                .connectionId("<id>")
                .build();

        ListDmsVehiclesResponse res = sdk.vehicle().listDmsVehicles()
                .request(req)
                .call();

        if (res.dmsVehicles().isPresent()) {
            System.out.println(res.dmsVehicles().get());
        }
    }
}
```

### Parameters

| Parameter                                                                   | Type                                                                        | Required                                                                    | Description                                                                 |
| --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `request`                                                                   | [ListDmsVehiclesRequest](../../models/operations/ListDmsVehiclesRequest.md) | :heavy_check_mark:                                                          | The request object to use for the request.                                  |

### Response

**[ListDmsVehiclesResponse](../../models/operations/ListDmsVehiclesResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## patchDmsVehicle

Updates the DmsVehicle identified by `id`. Provide the unified DmsVehicle fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="patchDmsVehicle" method="patch" path="/dms/{connection_id}/vehicle/{id}" example="dms_vehicle" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.PatchDmsVehicleRequest;
import to.unified.unified_java_sdk.models.operations.PatchDmsVehicleResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        PatchDmsVehicleRequest req = PatchDmsVehicleRequest.builder()
                .dmsVehicle(DmsVehicle.builder()
                    .bodyStyle("Pickup")
                    .condition(Condition.NEW)
                    .costAmount(28171d)
                    .createdAt(OffsetDateTime.parse("2021-02-03T08:01:58.559Z"))
                    .currency("USD")
                    .description("2023 Citroën Silverado")
                    .exteriorColor("lavender")
                    .fuelType(FuelType.LPG)
                    .id("954f86ea-0fa9-4a60-a96d-dc1fc9198cd1")
                    .imageUrls(List.of(
                        "https://picsum.photos/seed/ltdtOU/497/577"))
                    .interiorColor("Gray")
                    .internetPriceAmount(29826d)
                    .isActive(true)
                    .isCertified(false)
                    .isInventory(true)
                    .isPublished(false)
                    .make("Citroën")
                    .metadata(List.of())
                    .model("Silverado")
                    .modelCode("PMU8KI")
                    .msrpAmount(33100d)
                    .odometer(23d)
                    .odometerUnit(DmsVehicleOdometerUnit.MILES)
                    .options(List.of(
                        DmsVehicleOption.builder()
                            .code("SXE")
                            .costAmount(350d)
                            .description("Navigation")
                            .priceAmount(350d)
                            .type(DmsVehicleOptionType.OTHER)
                            .build()))
                    .priceAmount(29926d)
                    .receivedAt(OffsetDateTime.parse("2021-02-03T08:01:58.559Z"))
                    .status(DmsVehicleStatus.OTHER)
                    .stockNumber("N12500")
                    .transmission("Automatic")
                    .type(DmsVehicleType.TRUCK)
                    .updatedAt(OffsetDateTime.parse("2023-01-21T20:38:41.248Z"))
                    .vin("C29ZDU474DDR70955")
                    .vinDecoded(PropertyDmsVehicleVinDecoded.builder()
                        .bodyStyle("Pickup")
                        .fuelType(PropertyDmsVehicleVinDecodedFuelType.LPG)
                        .make("CITROËN")
                        .model("Silverado")
                        .transmission("5-speed Automatic")
                        .trim("Base")
                        .year(2023d)
                        .build())
                    .warrantyExpiresAt(OffsetDateTime.parse("2022-03-28T09:10:09.889Z"))
                    .year(2023d)
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        PatchDmsVehicleResponse res = sdk.vehicle().patchDmsVehicle()
                .request(req)
                .call();

        if (res.dmsVehicle().isPresent()) {
            System.out.println(res.dmsVehicle().get());
        }
    }
}
```

### Parameters

| Parameter                                                                   | Type                                                                        | Required                                                                    | Description                                                                 |
| --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `request`                                                                   | [PatchDmsVehicleRequest](../../models/operations/PatchDmsVehicleRequest.md) | :heavy_check_mark:                                                          | The request object to use for the request.                                  |

### Response

**[PatchDmsVehicleResponse](../../models/operations/PatchDmsVehicleResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## updateDmsVehicle

Updates the DmsVehicle identified by `id`. Provide the unified DmsVehicle fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="updateDmsVehicle" method="put" path="/dms/{connection_id}/vehicle/{id}" example="dms_vehicle" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.UpdateDmsVehicleRequest;
import to.unified.unified_java_sdk.models.operations.UpdateDmsVehicleResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        UpdateDmsVehicleRequest req = UpdateDmsVehicleRequest.builder()
                .dmsVehicle(DmsVehicle.builder()
                    .bodyStyle("Pickup")
                    .condition(Condition.NEW)
                    .costAmount(28171d)
                    .createdAt(OffsetDateTime.parse("2021-02-03T08:01:58.559Z"))
                    .currency("USD")
                    .description("2023 Citroën Silverado")
                    .exteriorColor("lavender")
                    .fuelType(FuelType.LPG)
                    .id("954f86ea-0fa9-4a60-a96d-dc1fc9198cd1")
                    .imageUrls(List.of(
                        "https://picsum.photos/seed/ltdtOU/497/577"))
                    .interiorColor("Gray")
                    .internetPriceAmount(29826d)
                    .isActive(true)
                    .isCertified(false)
                    .isInventory(true)
                    .isPublished(false)
                    .make("Citroën")
                    .metadata(List.of())
                    .model("Silverado")
                    .modelCode("PMU8KI")
                    .msrpAmount(33100d)
                    .odometer(23d)
                    .odometerUnit(DmsVehicleOdometerUnit.MILES)
                    .options(List.of(
                        DmsVehicleOption.builder()
                            .code("SXE")
                            .costAmount(350d)
                            .description("Navigation")
                            .priceAmount(350d)
                            .type(DmsVehicleOptionType.OTHER)
                            .build()))
                    .priceAmount(29926d)
                    .receivedAt(OffsetDateTime.parse("2021-02-03T08:01:58.559Z"))
                    .status(DmsVehicleStatus.OTHER)
                    .stockNumber("N12500")
                    .transmission("Automatic")
                    .type(DmsVehicleType.TRUCK)
                    .updatedAt(OffsetDateTime.parse("2023-01-21T20:38:41.248Z"))
                    .vin("C29ZDU474DDR70955")
                    .vinDecoded(PropertyDmsVehicleVinDecoded.builder()
                        .bodyStyle("Pickup")
                        .fuelType(PropertyDmsVehicleVinDecodedFuelType.LPG)
                        .make("CITROËN")
                        .model("Silverado")
                        .transmission("5-speed Automatic")
                        .trim("Base")
                        .year(2023d)
                        .build())
                    .warrantyExpiresAt(OffsetDateTime.parse("2022-03-28T09:10:09.889Z"))
                    .year(2023d)
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        UpdateDmsVehicleResponse res = sdk.vehicle().updateDmsVehicle()
                .request(req)
                .call();

        if (res.dmsVehicle().isPresent()) {
            System.out.println(res.dmsVehicle().get());
        }
    }
}
```

### Parameters

| Parameter                                                                     | Type                                                                          | Required                                                                      | Description                                                                   |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `request`                                                                     | [UpdateDmsVehicleRequest](../../models/operations/UpdateDmsVehicleRequest.md) | :heavy_check_mark:                                                            | The request object to use for the request.                                    |

### Response

**[UpdateDmsVehicleResponse](../../models/operations/UpdateDmsVehicleResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |