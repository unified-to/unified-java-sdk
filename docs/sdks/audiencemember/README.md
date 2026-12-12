# Audiencemember

## Overview

### Available Operations

* [createAdsAudiencemember](#createadsaudiencemember) - Create an audiencemember

## createAdsAudiencemember

Creates a AdsAudiencemember. Provide the unified AdsAudiencemember fields in the request body; they are mapped to the provider's API. Returns the created AdsAudiencemember.

### Example Usage

<!-- UsageSnippet language="java" operationID="createAdsAudiencemember" method="post" path="/ads/{connection_id}/audiencemember" example="ads_audiencemember" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreateAdsAudiencememberRequest;
import to.unified.unified_java_sdk.models.operations.CreateAdsAudiencememberResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        CreateAdsAudiencememberRequest req = CreateAdsAudiencememberRequest.builder()
                .adsAudiencemember(AdsAudiencemember.builder()
                    .action(Action.ADD)
                    .adPersonalizationConsent(AdPersonalizationConsent.GRANTED)
                    .adUserDataConsent(AdUserDataConsent.GRANTED)
                    .companyName("Crist, Moen and Shanahan")
                    .country("US")
                    .createdAt(OffsetDateTime.parse("2021-05-06T13:32:24.653Z"))
                    .emails(List.of(
                        "Dolly.Johnson30@gmail.com"))
                    .firstName("Amber")
                    .id("c3707ad2-093d-42c4-8128-74269d38841e")
                    .jobTitle("Chief Assurance Administrator")
                    .lastName("O'Reilly")
                    .metadata(List.of())
                    .postalCode("92677")
                    .updatedAt(OffsetDateTime.parse("2025-09-06T05:24:24.416Z"))
                    .build())
                .connectionId("<id>")
                .build();

        CreateAdsAudiencememberResponse res = sdk.audiencemember().createAdsAudiencemember()
                .request(req)
                .call();

        if (res.adsAudiencemember().isPresent()) {
            System.out.println(res.adsAudiencemember().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                   | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `request`                                                                                   | [CreateAdsAudiencememberRequest](../../models/operations/CreateAdsAudiencememberRequest.md) | :heavy_check_mark:                                                                          | The request object to use for the request.                                                  |

### Response

**[CreateAdsAudiencememberResponse](../../models/operations/CreateAdsAudiencememberResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |