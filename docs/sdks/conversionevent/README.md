# Conversionevent

## Overview

### Available Operations

* [createAdsConversionevent](#createadsconversionevent) - Create a conversionevent

## createAdsConversionevent

Creates a AdsConversionevent. Provide the unified AdsConversionevent fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AdsConversionevent.

### Example Usage

<!-- UsageSnippet language="java" operationID="createAdsConversionevent" method="post" path="/ads/{connection_id}/conversionevent" example="ads_conversionevent" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreateAdsConversioneventRequest;
import to.unified.unified_java_sdk.models.operations.CreateAdsConversioneventResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        CreateAdsConversioneventRequest req = CreateAdsConversioneventRequest.builder()
                .adsConversionevent(AdsConversionevent.builder()
                    .adUserDataConsent(AdsConversioneventAdUserDataConsent.GRANTED)
                    .category(AdsConversioneventCategory.PURCHASE)
                    .clickIdentifier("zP0SnlEAm31SxzqDwKN64seOZNbVauqmHxJ92aed")
                    .clickIdentifierType(ClickIdentifierType.GCLID)
                    .createdAt(OffsetDateTime.parse("2022-10-25T23:05:38.574Z"))
                    .currency("USD")
                    .emails(List.of(
                        "Giuseppe71@gmail.com"))
                    .eventIdentifier("43af85e4-db0e-4351-968f-8df92f480f7e")
                    .id("9de34393-ce21-41c4-983f-ac8318f9b485")
                    .items(List.of(
                        AdsConversioneventItem.builder()
                            .identifier("uVc1e9Ay")
                            .priceAmount(59.20555452397093)
                            .quantity(1d)
                            .build()))
                    .metadata(List.of())
                    .occurredAt(OffsetDateTime.parse("2022-10-25T23:05:38.574Z"))
                    .orderIdentifier("mkjGTPiZL0HX")
                    .source(Source.WEBSITE)
                    .sourceUrl("https://circular-mixture.name/")
                    .type(AdsConversioneventType.CONVERSION)
                    .updatedAt(OffsetDateTime.parse("2024-10-19T21:23:25.175Z"))
                    .userAgent("Mozilla/5.0 (compatible; MSIE 8.0; Windows NT 5.1; Trident/4.0)")
                    .valueAmount(23.588218060322106)
                    .build())
                .connectionId("<id>")
                .build();

        CreateAdsConversioneventResponse res = sdk.conversionevent().createAdsConversionevent()
                .request(req)
                .call();

        if (res.adsConversionevent().isPresent()) {
            System.out.println(res.adsConversionevent().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                     | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `request`                                                                                     | [CreateAdsConversioneventRequest](../../models/operations/CreateAdsConversioneventRequest.md) | :heavy_check_mark:                                                                            | The request object to use for the request.                                                    |

### Response

**[CreateAdsConversioneventResponse](../../models/operations/CreateAdsConversioneventResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |