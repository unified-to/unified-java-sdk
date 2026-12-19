# Partner

## Overview

### Available Operations

* [createAffiliatePartner](#createaffiliatepartner) - Create a partner
* [getAffiliatePartner](#getaffiliatepartner) - Retrieve a partner
* [listAffiliatePartners](#listaffiliatepartners) - List all partners
* [patchAffiliatePartner](#patchaffiliatepartner) - Update a partner
* [removeAffiliatePartner](#removeaffiliatepartner) - Remove a partner
* [updateAffiliatePartner](#updateaffiliatepartner) - Update a partner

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
                    .id("127e5422-55c8-487e-8bc7-dc480ac2cd57")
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
                    .updatedAt(OffsetDateTime.parse("2024-09-02T06:02:55.943Z"))
                    .username("harry.grant")
                    .build())
                .connectionId("<id>")
                .build();

        CreateAffiliatePartnerResponse res = sdk.partner().createAffiliatePartner()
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

        GetAffiliatePartnerResponse res = sdk.partner().getAffiliatePartner()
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

        ListAffiliatePartnersResponse res = sdk.partner().listAffiliatePartners()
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
                    .id("51d16c21-7cdb-44df-bb2b-442985581d2a")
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
                    .updatedAt(OffsetDateTime.parse("2024-09-02T06:02:55.947Z"))
                    .username("harry.grant")
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        PatchAffiliatePartnerResponse res = sdk.partner().patchAffiliatePartner()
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

        RemoveAffiliatePartnerResponse res = sdk.partner().removeAffiliatePartner()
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
                    .id("51d16c21-7cdb-44df-bb2b-442985581d2a")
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
                    .updatedAt(OffsetDateTime.parse("2024-09-02T06:02:55.947Z"))
                    .username("harry.grant")
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        UpdateAffiliatePartnerResponse res = sdk.partner().updateAffiliatePartner()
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