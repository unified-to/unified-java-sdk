# Affiliate

## Overview

### Available Operations

* [createAffiliatePartner](#createaffiliatepartner) - Create a partner
* [createAffiliateProgram](#createaffiliateprogram) - Create a program
* [getAffiliateConversion](#getaffiliateconversion) - Retrieve a conversion
* [getAffiliatePartner](#getaffiliatepartner) - Retrieve a partner
* [getAffiliateProgram](#getaffiliateprogram) - Retrieve a program
* [listAffiliateConversions](#listaffiliateconversions) - List all conversions
* [listAffiliatePartners](#listaffiliatepartners) - List all partners
* [listAffiliatePrograms](#listaffiliateprograms) - List all programs
* [listAffiliateReports](#listaffiliatereports) - List all reports
* [patchAffiliatePartner](#patchaffiliatepartner) - Update a partner
* [patchAffiliateProgram](#patchaffiliateprogram) - Update a program
* [removeAffiliatePartner](#removeaffiliatepartner) - Remove a partner
* [removeAffiliateProgram](#removeaffiliateprogram) - Remove a program
* [updateAffiliatePartner](#updateaffiliatepartner) - Update a partner
* [updateAffiliateProgram](#updateaffiliateprogram) - Update a program

## createAffiliatePartner

Creates a AffiliatePartner. Provide the unified AffiliatePartner fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AffiliatePartner.

### Example Usage

<!-- UsageSnippet language="java" operationID="createAffiliatePartner" method="post" path="/affiliate/{connection_id}/partner" example="affiliate_partner" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreateAffiliatePartnerRequest;
import to.unified.unified_java_sdk.models.operations.CreateAffiliatePartnerResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        CreateAffiliatePartnerRequest req = CreateAffiliatePartnerRequest.builder()
                .affiliatePartner(AffiliatePartner.builder()
                    .avatarUrl("https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/55.jpg")
                    .createdAt(OffsetDateTime.parse("2020-05-07T10:20:02.883Z"))
                    .description("Vaco corrumpo deleo censura soleo defaeco stillicidium eligendi.")
                    .hasCollaborated(false)
                    .id("70f1a191-c837-45eb-b16c-65b8997f2afa")
                    .metadata(List.of())
                    .metrics(List.of(
                        AffiliateMetric.builder()
                            .type(AffiliateMetricType.FOLLOWERS)
                            .value(1077486d)
                            .build(),
                        AffiliateMetric.builder()
                            .currency("USD")
                            .type(AffiliateMetricType.REVENUE)
                            .value(8212.79)
                            .build(),
                        AffiliateMetric.builder()
                            .type(AffiliateMetricType.UNITS_SOLD)
                            .value(25160d)
                            .build(),
                        AffiliateMetric.builder()
                            .type(AffiliateMetricType.ENGAGEMENT_RATE)
                            .value(13.37)
                            .build()))
                    .name("Harry Schumm")
                    .region("VN")
                    .updatedAt(OffsetDateTime.parse("2024-09-05T12:16:13.455Z"))
                    .username("harry.grant")
                    .build())
                .connectionId("<id>")
                .build();

        CreateAffiliatePartnerResponse res = sdk.affiliate().createAffiliatePartner()
                .request(req)
                .call();

        if (res.affiliatePartner().isPresent()) {
            System.out.println(res.affiliatePartner().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [CreateAffiliatePartnerRequest](../../models/operations/CreateAffiliatePartnerRequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[CreateAffiliatePartnerResponse](../../models/operations/CreateAffiliatePartnerResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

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
                    .endAt(OffsetDateTime.parse("2025-04-01T21:26:17.772Z"))
                    .hasFreeSample(true)
                    .id("ca59fcd2-a97b-4977-b8ce-0b72169609c2")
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
                    .startAt(OffsetDateTime.parse("2025-03-14T00:59:12.639Z"))
                    .status(AffiliateProgramStatus.ACTIVE)
                    .type(AffiliateProgramType.OTHER)
                    .updatedAt(OffsetDateTime.parse("2026-08-03T17:10:38.590Z"))
                    .build())
                .connectionId("<id>")
                .build();

        CreateAffiliateProgramResponse res = sdk.affiliate().createAffiliateProgram()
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

## getAffiliateConversion

Retrieves a single AffiliateConversion by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="java" operationID="getAffiliateConversion" method="get" path="/affiliate/{connection_id}/conversion/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetAffiliateConversionRequest;
import to.unified.unified_java_sdk.models.operations.GetAffiliateConversionResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetAffiliateConversionRequest req = GetAffiliateConversionRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        GetAffiliateConversionResponse res = sdk.affiliate().getAffiliateConversion()
                .request(req)
                .call();

        if (res.affiliateConversion().isPresent()) {
            System.out.println(res.affiliateConversion().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [GetAffiliateConversionRequest](../../models/operations/GetAffiliateConversionRequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[GetAffiliateConversionResponse](../../models/operations/GetAffiliateConversionResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getAffiliatePartner

Retrieves a single AffiliatePartner by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="java" operationID="getAffiliatePartner" method="get" path="/affiliate/{connection_id}/partner/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetAffiliatePartnerRequest;
import to.unified.unified_java_sdk.models.operations.GetAffiliatePartnerResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetAffiliatePartnerRequest req = GetAffiliatePartnerRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        GetAffiliatePartnerResponse res = sdk.affiliate().getAffiliatePartner()
                .request(req)
                .call();

        if (res.affiliatePartner().isPresent()) {
            System.out.println(res.affiliatePartner().get());
        }
    }
}
```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `request`                                                                           | [GetAffiliatePartnerRequest](../../models/operations/GetAffiliatePartnerRequest.md) | :heavy_check_mark:                                                                  | The request object to use for the request.                                          |

### Response

**[GetAffiliatePartnerResponse](../../models/operations/GetAffiliatePartnerResponse.md)**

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

        GetAffiliateProgramResponse res = sdk.affiliate().getAffiliateProgram()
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

## listAffiliateConversions

Returns a list of AffiliateConversions. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="java" operationID="listAffiliateConversions" method="get" path="/affiliate/{connection_id}/conversion" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListAffiliateConversionsRequest;
import to.unified.unified_java_sdk.models.operations.ListAffiliateConversionsResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListAffiliateConversionsRequest req = ListAffiliateConversionsRequest.builder()
                .connectionId("<id>")
                .build();

        ListAffiliateConversionsResponse res = sdk.affiliate().listAffiliateConversions()
                .request(req)
                .call();

        if (res.affiliateConversions().isPresent()) {
            System.out.println(res.affiliateConversions().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                     | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `request`                                                                                     | [ListAffiliateConversionsRequest](../../models/operations/ListAffiliateConversionsRequest.md) | :heavy_check_mark:                                                                            | The request object to use for the request.                                                    |

### Response

**[ListAffiliateConversionsResponse](../../models/operations/ListAffiliateConversionsResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listAffiliatePartners

Returns a list of AffiliatePartners. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="java" operationID="listAffiliatePartners" method="get" path="/affiliate/{connection_id}/partner" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListAffiliatePartnersRequest;
import to.unified.unified_java_sdk.models.operations.ListAffiliatePartnersResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListAffiliatePartnersRequest req = ListAffiliatePartnersRequest.builder()
                .connectionId("<id>")
                .build();

        ListAffiliatePartnersResponse res = sdk.affiliate().listAffiliatePartners()
                .request(req)
                .call();

        if (res.affiliatePartners().isPresent()) {
            System.out.println(res.affiliatePartners().get());
        }
    }
}
```

### Parameters

| Parameter                                                                               | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `request`                                                                               | [ListAffiliatePartnersRequest](../../models/operations/ListAffiliatePartnersRequest.md) | :heavy_check_mark:                                                                      | The request object to use for the request.                                              |

### Response

**[ListAffiliatePartnersResponse](../../models/operations/ListAffiliatePartnersResponse.md)**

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

        ListAffiliateProgramsResponse res = sdk.affiliate().listAffiliatePrograms()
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

## listAffiliateReports

Returns a list of AffiliateReports. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="java" operationID="listAffiliateReports" method="get" path="/affiliate/{connection_id}/report" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListAffiliateReportsRequest;
import to.unified.unified_java_sdk.models.operations.ListAffiliateReportsResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListAffiliateReportsRequest req = ListAffiliateReportsRequest.builder()
                .connectionId("<id>")
                .build();

        ListAffiliateReportsResponse res = sdk.affiliate().listAffiliateReports()
                .request(req)
                .call();

        if (res.affiliateReports().isPresent()) {
            System.out.println(res.affiliateReports().get());
        }
    }
}
```

### Parameters

| Parameter                                                                             | Type                                                                                  | Required                                                                              | Description                                                                           |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `request`                                                                             | [ListAffiliateReportsRequest](../../models/operations/ListAffiliateReportsRequest.md) | :heavy_check_mark:                                                                    | The request object to use for the request.                                            |

### Response

**[ListAffiliateReportsResponse](../../models/operations/ListAffiliateReportsResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## patchAffiliatePartner

Updates the AffiliatePartner identified by `id`. Provide the unified AffiliatePartner fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="patchAffiliatePartner" method="patch" path="/affiliate/{connection_id}/partner/{id}" example="affiliate_partner" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.PatchAffiliatePartnerRequest;
import to.unified.unified_java_sdk.models.operations.PatchAffiliatePartnerResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        PatchAffiliatePartnerRequest req = PatchAffiliatePartnerRequest.builder()
                .affiliatePartner(AffiliatePartner.builder()
                    .avatarUrl("https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/55.jpg")
                    .createdAt(OffsetDateTime.parse("2020-05-07T10:20:02.883Z"))
                    .description("Vaco corrumpo deleo censura soleo defaeco stillicidium eligendi.")
                    .hasCollaborated(false)
                    .id("3a0b5321-fa68-43fb-b107-799f21d9d895")
                    .metadata(List.of())
                    .metrics(List.of(
                        AffiliateMetric.builder()
                            .type(AffiliateMetricType.FOLLOWERS)
                            .value(1077486d)
                            .build(),
                        AffiliateMetric.builder()
                            .currency("USD")
                            .type(AffiliateMetricType.REVENUE)
                            .value(8212.79)
                            .build(),
                        AffiliateMetric.builder()
                            .type(AffiliateMetricType.UNITS_SOLD)
                            .value(25160d)
                            .build(),
                        AffiliateMetric.builder()
                            .type(AffiliateMetricType.ENGAGEMENT_RATE)
                            .value(13.37)
                            .build()))
                    .name("Harry Schumm")
                    .region("VN")
                    .updatedAt(OffsetDateTime.parse("2024-09-05T12:16:13.458Z"))
                    .username("harry.grant")
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        PatchAffiliatePartnerResponse res = sdk.affiliate().patchAffiliatePartner()
                .request(req)
                .call();

        if (res.affiliatePartner().isPresent()) {
            System.out.println(res.affiliatePartner().get());
        }
    }
}
```

### Parameters

| Parameter                                                                               | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `request`                                                                               | [PatchAffiliatePartnerRequest](../../models/operations/PatchAffiliatePartnerRequest.md) | :heavy_check_mark:                                                                      | The request object to use for the request.                                              |

### Response

**[PatchAffiliatePartnerResponse](../../models/operations/PatchAffiliatePartnerResponse.md)**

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
                    .endAt(OffsetDateTime.parse("2025-04-01T21:26:17.775Z"))
                    .hasFreeSample(true)
                    .id("b5637062-9a4c-4448-b80c-ada40d0ce699")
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
                    .startAt(OffsetDateTime.parse("2025-03-14T00:59:12.642Z"))
                    .status(AffiliateProgramStatus.ACTIVE)
                    .type(AffiliateProgramType.OTHER)
                    .updatedAt(OffsetDateTime.parse("2026-08-03T17:10:38.594Z"))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        PatchAffiliateProgramResponse res = sdk.affiliate().patchAffiliateProgram()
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

## removeAffiliatePartner

Deletes the AffiliatePartner identified by `id`.

### Example Usage

<!-- UsageSnippet language="java" operationID="removeAffiliatePartner" method="delete" path="/affiliate/{connection_id}/partner/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.RemoveAffiliatePartnerRequest;
import to.unified.unified_java_sdk.models.operations.RemoveAffiliatePartnerResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        RemoveAffiliatePartnerRequest req = RemoveAffiliatePartnerRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        RemoveAffiliatePartnerResponse res = sdk.affiliate().removeAffiliatePartner()
                .request(req)
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [RemoveAffiliatePartnerRequest](../../models/operations/RemoveAffiliatePartnerRequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[RemoveAffiliatePartnerResponse](../../models/operations/RemoveAffiliatePartnerResponse.md)**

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

        RemoveAffiliateProgramResponse res = sdk.affiliate().removeAffiliateProgram()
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

## updateAffiliatePartner

Updates the AffiliatePartner identified by `id`. Provide the unified AffiliatePartner fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="updateAffiliatePartner" method="put" path="/affiliate/{connection_id}/partner/{id}" example="affiliate_partner" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.UpdateAffiliatePartnerRequest;
import to.unified.unified_java_sdk.models.operations.UpdateAffiliatePartnerResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        UpdateAffiliatePartnerRequest req = UpdateAffiliatePartnerRequest.builder()
                .affiliatePartner(AffiliatePartner.builder()
                    .avatarUrl("https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/55.jpg")
                    .createdAt(OffsetDateTime.parse("2020-05-07T10:20:02.883Z"))
                    .description("Vaco corrumpo deleo censura soleo defaeco stillicidium eligendi.")
                    .hasCollaborated(false)
                    .id("3a0b5321-fa68-43fb-b107-799f21d9d895")
                    .metadata(List.of())
                    .metrics(List.of(
                        AffiliateMetric.builder()
                            .type(AffiliateMetricType.FOLLOWERS)
                            .value(1077486d)
                            .build(),
                        AffiliateMetric.builder()
                            .currency("USD")
                            .type(AffiliateMetricType.REVENUE)
                            .value(8212.79)
                            .build(),
                        AffiliateMetric.builder()
                            .type(AffiliateMetricType.UNITS_SOLD)
                            .value(25160d)
                            .build(),
                        AffiliateMetric.builder()
                            .type(AffiliateMetricType.ENGAGEMENT_RATE)
                            .value(13.37)
                            .build()))
                    .name("Harry Schumm")
                    .region("VN")
                    .updatedAt(OffsetDateTime.parse("2024-09-05T12:16:13.458Z"))
                    .username("harry.grant")
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        UpdateAffiliatePartnerResponse res = sdk.affiliate().updateAffiliatePartner()
                .request(req)
                .call();

        if (res.affiliatePartner().isPresent()) {
            System.out.println(res.affiliatePartner().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [UpdateAffiliatePartnerRequest](../../models/operations/UpdateAffiliatePartnerRequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[UpdateAffiliatePartnerResponse](../../models/operations/UpdateAffiliatePartnerResponse.md)**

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
                    .endAt(OffsetDateTime.parse("2025-04-01T21:26:17.775Z"))
                    .hasFreeSample(true)
                    .id("b5637062-9a4c-4448-b80c-ada40d0ce699")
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
                    .startAt(OffsetDateTime.parse("2025-03-14T00:59:12.642Z"))
                    .status(AffiliateProgramStatus.ACTIVE)
                    .type(AffiliateProgramType.OTHER)
                    .updatedAt(OffsetDateTime.parse("2026-08-03T17:10:38.594Z"))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        UpdateAffiliateProgramResponse res = sdk.affiliate().updateAffiliateProgram()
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