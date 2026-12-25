# Program

## Overview

### Available Operations

* [createAffiliateProgram](#createaffiliateprogram) - Create a program
* [getAffiliateProgram](#getaffiliateprogram) - Retrieve a program
* [listAffiliatePrograms](#listaffiliateprograms) - List all programs
* [patchAffiliateProgram](#patchaffiliateprogram) - Update a program
* [removeAffiliateProgram](#removeaffiliateprogram) - Remove a program
* [updateAffiliateProgram](#updateaffiliateprogram) - Update a program

## createAffiliateProgram

Creates a AffiliateProgram. Provide the unified AffiliateProgram fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AffiliateProgram.

### Example Usage

<!-- UsageSnippet language="java" operationID="createAffiliateProgram" method="post" path="/affiliate/{connection_id}/program" example="affiliate_program" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreateAffiliateProgramRequest;
import to.unified.unified_java_sdk.models.operations.CreateAffiliateProgramResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        CreateAffiliateProgramRequest req = CreateAffiliateProgramRequest.builder()
                .affiliateProgram(AffiliateProgram.builder()
                    .commissionRate(23.1)
                    .createdAt(OffsetDateTime.parse("2022-01-28T02:01:16.336Z"))
                    .description("Summopere acervus triumphus est necessitatibus.")
                    .endAt(OffsetDateTime.parse("2025-04-02T12:05:33.585Z"))
                    .hasFreeSample(true)
                    .id("abfe624c-de08-49b4-b76d-22def7fb6a41")
                    .itemIds(List.of())
                    .metadata(List.of())
                    .metrics(List.of(
                        AffiliateMetric.builder()
                            .type(AffiliateMetricType.INVITED_PARTNERS)
                            .value(0d)
                            .build(),
                        AffiliateMetric.builder()
                            .type(AffiliateMetricType.PRODUCTS)
                            .value(0d)
                            .build()))
                    .name("Handcrafted Baby collaboration")
                    .partnerIds(List.of())
                    .startAt(OffsetDateTime.parse("2025-03-14T15:38:28.452Z"))
                    .status(AffiliateProgramStatus.ACTIVE)
                    .type(AffiliateProgramType.OTHER)
                    .updatedAt(OffsetDateTime.parse("2026-08-04T14:21:08.372Z"))
                    .build())
                .connectionId("<id>")
                .build();

        CreateAffiliateProgramResponse res = sdk.program().createAffiliateProgram()
                .request(req)
                .call();

        if (res.affiliateProgram().isPresent()) {
            System.out.println(res.affiliateProgram().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [CreateAffiliateProgramRequest](../../models/operations/CreateAffiliateProgramRequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[CreateAffiliateProgramResponse](../../models/operations/CreateAffiliateProgramResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getAffiliateProgram

Retrieves a single AffiliateProgram by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="java" operationID="getAffiliateProgram" method="get" path="/affiliate/{connection_id}/program/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetAffiliateProgramRequest;
import to.unified.unified_java_sdk.models.operations.GetAffiliateProgramResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetAffiliateProgramRequest req = GetAffiliateProgramRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        GetAffiliateProgramResponse res = sdk.program().getAffiliateProgram()
                .request(req)
                .call();

        if (res.affiliateProgram().isPresent()) {
            System.out.println(res.affiliateProgram().get());
        }
    }
}
```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `request`                                                                           | [GetAffiliateProgramRequest](../../models/operations/GetAffiliateProgramRequest.md) | :heavy_check_mark:                                                                  | The request object to use for the request.                                          |

### Response

**[GetAffiliateProgramResponse](../../models/operations/GetAffiliateProgramResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listAffiliatePrograms

Returns a list of AffiliatePrograms. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="java" operationID="listAffiliatePrograms" method="get" path="/affiliate/{connection_id}/program" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListAffiliateProgramsRequest;
import to.unified.unified_java_sdk.models.operations.ListAffiliateProgramsResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListAffiliateProgramsRequest req = ListAffiliateProgramsRequest.builder()
                .connectionId("<id>")
                .build();

        ListAffiliateProgramsResponse res = sdk.program().listAffiliatePrograms()
                .request(req)
                .call();

        if (res.affiliatePrograms().isPresent()) {
            System.out.println(res.affiliatePrograms().get());
        }
    }
}
```

### Parameters

| Parameter                                                                               | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `request`                                                                               | [ListAffiliateProgramsRequest](../../models/operations/ListAffiliateProgramsRequest.md) | :heavy_check_mark:                                                                      | The request object to use for the request.                                              |

### Response

**[ListAffiliateProgramsResponse](../../models/operations/ListAffiliateProgramsResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## patchAffiliateProgram

Updates the AffiliateProgram identified by `id`. Provide the unified AffiliateProgram fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="patchAffiliateProgram" method="patch" path="/affiliate/{connection_id}/program/{id}" example="affiliate_program" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.PatchAffiliateProgramRequest;
import to.unified.unified_java_sdk.models.operations.PatchAffiliateProgramResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        PatchAffiliateProgramRequest req = PatchAffiliateProgramRequest.builder()
                .affiliateProgram(AffiliateProgram.builder()
                    .commissionRate(23.1)
                    .createdAt(OffsetDateTime.parse("2022-01-28T02:01:16.336Z"))
                    .description("Summopere acervus triumphus est necessitatibus.")
                    .endAt(OffsetDateTime.parse("2025-04-02T12:05:33.592Z"))
                    .hasFreeSample(true)
                    .id("b3ca968c-c1f9-42ce-8922-56be64d5762b")
                    .itemIds(List.of())
                    .metadata(List.of())
                    .metrics(List.of(
                        AffiliateMetric.builder()
                            .type(AffiliateMetricType.INVITED_PARTNERS)
                            .value(0d)
                            .build(),
                        AffiliateMetric.builder()
                            .type(AffiliateMetricType.PRODUCTS)
                            .value(0d)
                            .build()))
                    .name("Handcrafted Baby collaboration")
                    .partnerIds(List.of())
                    .startAt(OffsetDateTime.parse("2025-03-14T15:38:28.459Z"))
                    .status(AffiliateProgramStatus.ACTIVE)
                    .type(AffiliateProgramType.OTHER)
                    .updatedAt(OffsetDateTime.parse("2026-08-04T14:21:08.382Z"))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        PatchAffiliateProgramResponse res = sdk.program().patchAffiliateProgram()
                .request(req)
                .call();

        if (res.affiliateProgram().isPresent()) {
            System.out.println(res.affiliateProgram().get());
        }
    }
}
```

### Parameters

| Parameter                                                                               | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `request`                                                                               | [PatchAffiliateProgramRequest](../../models/operations/PatchAffiliateProgramRequest.md) | :heavy_check_mark:                                                                      | The request object to use for the request.                                              |

### Response

**[PatchAffiliateProgramResponse](../../models/operations/PatchAffiliateProgramResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## removeAffiliateProgram

Deletes the AffiliateProgram identified by `id`.

### Example Usage

<!-- UsageSnippet language="java" operationID="removeAffiliateProgram" method="delete" path="/affiliate/{connection_id}/program/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.RemoveAffiliateProgramRequest;
import to.unified.unified_java_sdk.models.operations.RemoveAffiliateProgramResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        RemoveAffiliateProgramRequest req = RemoveAffiliateProgramRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        RemoveAffiliateProgramResponse res = sdk.program().removeAffiliateProgram()
                .request(req)
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [RemoveAffiliateProgramRequest](../../models/operations/RemoveAffiliateProgramRequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[RemoveAffiliateProgramResponse](../../models/operations/RemoveAffiliateProgramResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## updateAffiliateProgram

Updates the AffiliateProgram identified by `id`. Provide the unified AffiliateProgram fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="updateAffiliateProgram" method="put" path="/affiliate/{connection_id}/program/{id}" example="affiliate_program" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.UpdateAffiliateProgramRequest;
import to.unified.unified_java_sdk.models.operations.UpdateAffiliateProgramResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        UpdateAffiliateProgramRequest req = UpdateAffiliateProgramRequest.builder()
                .affiliateProgram(AffiliateProgram.builder()
                    .commissionRate(23.1)
                    .createdAt(OffsetDateTime.parse("2022-01-28T02:01:16.336Z"))
                    .description("Summopere acervus triumphus est necessitatibus.")
                    .endAt(OffsetDateTime.parse("2025-04-02T12:05:33.592Z"))
                    .hasFreeSample(true)
                    .id("b3ca968c-c1f9-42ce-8922-56be64d5762b")
                    .itemIds(List.of())
                    .metadata(List.of())
                    .metrics(List.of(
                        AffiliateMetric.builder()
                            .type(AffiliateMetricType.INVITED_PARTNERS)
                            .value(0d)
                            .build(),
                        AffiliateMetric.builder()
                            .type(AffiliateMetricType.PRODUCTS)
                            .value(0d)
                            .build()))
                    .name("Handcrafted Baby collaboration")
                    .partnerIds(List.of())
                    .startAt(OffsetDateTime.parse("2025-03-14T15:38:28.459Z"))
                    .status(AffiliateProgramStatus.ACTIVE)
                    .type(AffiliateProgramType.OTHER)
                    .updatedAt(OffsetDateTime.parse("2026-08-04T14:21:08.382Z"))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        UpdateAffiliateProgramResponse res = sdk.program().updateAffiliateProgram()
                .request(req)
                .call();

        if (res.affiliateProgram().isPresent()) {
            System.out.println(res.affiliateProgram().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [UpdateAffiliateProgramRequest](../../models/operations/UpdateAffiliateProgramRequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[UpdateAffiliateProgramResponse](../../models/operations/UpdateAffiliateProgramResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |