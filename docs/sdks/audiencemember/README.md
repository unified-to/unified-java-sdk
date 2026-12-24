# Audiencemember

## Overview

### Available Operations

* [createAdsAudiencemember](#createadsaudiencemember) - Create an audiencemember

## createAdsAudiencemember

Creates a AdsAudiencemember. Provide the unified AdsAudiencemember fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AdsAudiencemember.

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
                    .createdAt(OffsetDateTime.parse("2021-05-06T13:32:24.653Z"))
                    .id("0f4b777f-bd33-4836-b6f6-39b44a717017")
                    .isHashed(false)
                    .memberCount(4d)
                    .members(List.of(
                        AdsAudiencememberPerson.builder()
                            .adPersonalizationConsent(AdsAudiencememberPersonAdPersonalizationConsent.GRANTED)
                            .adUserDataConsent(AdsAudiencememberPersonAdUserDataConsent.GRANTED)
                            .companyName("Crist, Moen and Shanahan")
                            .country("US")
                            .emails(List.of(
                                "Dolly.Johnson30@gmail.com"))
                            .firstName("Amber")
                            .jobTitle("Chief Assurance Administrator")
                            .lastName("O'Reilly")
                            .postalCode("92677")
                            .build(),
                        AdsAudiencememberPerson.builder()
                            .adPersonalizationConsent(AdsAudiencememberPersonAdPersonalizationConsent.GRANTED)
                            .adUserDataConsent(AdsAudiencememberPersonAdUserDataConsent.GRANTED)
                            .country("US")
                            .emails(List.of(
                                "Isabell.Rowe@gmail.com"))
                            .firstName("Antoinette")
                            .jobTitle("Senior Mobility Officer")
                            .lastName("Grady")
                            .postalCode("59733")
                            .build(),
                        AdsAudiencememberPerson.builder()
                            .adPersonalizationConsent(AdsAudiencememberPersonAdPersonalizationConsent.GRANTED)
                            .adUserDataConsent(AdsAudiencememberPersonAdUserDataConsent.GRANTED)
                            .companyName("Considine, Hyatt and D'Amore")
                            .country("US")
                            .emails(List.of(
                                "Fannie_Veum@hotmail.com"))
                            .firstName("Nayeli")
                            .lastName("Hoeger")
                            .postalCode("86782")
                            .build(),
                        AdsAudiencememberPerson.builder()
                            .adPersonalizationConsent(AdsAudiencememberPersonAdPersonalizationConsent.GRANTED)
                            .adUserDataConsent(AdsAudiencememberPersonAdUserDataConsent.GRANTED)
                            .country("US")
                            .emails(List.of(
                                "Zelma_Wunsch@gmail.com"))
                            .firstName("Gloria")
                            .lastName("Bins")
                            .postalCode("23737")
                            .build()))
                    .metadata(List.of())
                    .updatedAt(OffsetDateTime.parse("2025-07-09T23:45:27.761Z"))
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