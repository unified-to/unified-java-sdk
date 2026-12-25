# Candidate

## Overview

### Available Operations

* [createAtsCandidate](#createatscandidate) - Create a candidate
* [getAtsCandidate](#getatscandidate) - Retrieve a candidate
* [listAtsCandidates](#listatscandidates) - List all candidates
* [patchAtsCandidate](#patchatscandidate) - Update a candidate
* [removeAtsCandidate](#removeatscandidate) - Remove a candidate
* [updateAtsCandidate](#updateatscandidate) - Update a candidate

## createAtsCandidate

Creates a AtsCandidate. Provide the unified AtsCandidate fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AtsCandidate.

### Example Usage

<!-- UsageSnippet language="java" operationID="createAtsCandidate" method="post" path="/ats/{connection_id}/candidate" example="ats_candidate" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import java.util.Map;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreateAtsCandidateRequest;
import to.unified.unified_java_sdk.models.operations.CreateAtsCandidateResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        CreateAtsCandidateRequest req = CreateAtsCandidateRequest.builder()
                .atsCandidate(AtsCandidate.builder()
                    .address(PropertyAtsCandidateAddress.builder()
                        .address1("699 Legros Falls")
                        .city("New Albertoboro")
                        .countryCode("US")
                        .postalCode("85550-0688")
                        .region("Minnesota")
                        .regionCode("WY")
                        .build())
                    .companyName("Doyle-Kutch LLC")
                    .createdAt(OffsetDateTime.parse("2023-10-16T05:42:56.049Z"))
                    .dateOfBirth(OffsetDateTime.parse("1994-07-05T19:48:57.631Z"))
                    .education(List.of(
                        AtsCandidateEducation.builder()
                            .degree("decide wise")
                            .endAt(OffsetDateTime.parse("1978-04-14T07:58:36.326Z"))
                            .fieldOfStudy("cui")
                            .institution("Kutch, Flatley and Schumm")
                            .level("phd")
                            .startAt(OffsetDateTime.parse("1994-06-09T13:31:39.059Z"))
                            .build(),
                        AtsCandidateEducation.builder()
                            .degree("ironclad where")
                            .endAt(OffsetDateTime.parse("1989-09-06T03:32:39.901Z"))
                            .fieldOfStudy("admiratio")
                            .institution("Hand Inc")
                            .level("highschool")
                            .startAt(OffsetDateTime.parse("1992-11-28T20:23:20.311Z"))
                            .build()))
                    .emails(List.of(
                        AtsEmail.builder()
                            .email("alyce.rempel@outlook.com")
                            .name("Alyce Rempel")
                            .type(AtsEmailType.HOME)
                            .build()))
                    .experiences(List.of(
                        AtsCandidateExperience.builder()
                            .companyName("Mayert - Rohan")
                            .description("Demonstro surgo sperno ustulo usitas curtus tactus consequuntur carpo.")
                            .endAt(OffsetDateTime.parse("1974-03-01T17:02:58.824Z"))
                            .isCurrent(false)
                            .startAt(OffsetDateTime.parse("1999-09-21T22:12:51.663Z"))
                            .title("Central Response Designer")
                            .build(),
                        AtsCandidateExperience.builder()
                            .companyName("Buckridge and Sons")
                            .description("Conscendo ipsa ara avaritia amplus.")
                            .endAt(OffsetDateTime.parse("2004-10-14T14:01:00.717Z"))
                            .isCurrent(true)
                            .startAt(OffsetDateTime.parse("1996-12-15T04:12:04.582Z"))
                            .title("Principal Brand Strategist")
                            .build()))
                    .firstName("Alyce")
                    .hasDoNotContact(true)
                    .id("3de74bd2-5794-4ef6-8ea3-81c7a8c39c70")
                    .imageUrl("https://avatars.githubusercontent.com/u/99913246")
                    .isPrivate(false)
                    .jobIds(List.of())
                    .lastName("Rempel")
                    .linkUrls(List.of(
                        "https://www.linkedin.com/in/alyce-rempel"))
                    .metadata(List.of(
                        AtsMetadata.builder()
                            .extraData(AtsMetadataExtraData.of(Map.ofEntries(
                            )))
                            .format(AtsMetadataFormat.TEXT)
                            .id("eb568dcb-9cb6-4105-98f4-b2042b54e525")
                            .namespace("custom")
                            .slug("custom_field")
                            .value(AtsMetadataValue.of("sperno"))
                            .build()))
                    .name("Alyce Rempel")
                    .origin(Origin.AGENCY)
                    .skills(List.of(
                        "vobis",
                        "acquiro"))
                    .sources(List.of(
                        "tripudio",
                        "volup"))
                    .summary("Laboriosam comitatus teres doloribus canonicus considero tersus adsuesco toties clam. Vulgo vesco venio absorbeo attonbitus complectus amor admitto occaecati. Curo deorsum conspergo ultio considero.")
                    .tags(List.of(
                        "alo"))
                    .telephones(List.of(
                        AtsTelephone.builder()
                            .telephone("(251) 489-6457")
                            .type(AtsTelephoneType.MOBILE)
                            .build()))
                    .title("Internal Paradigm Consultant")
                    .updatedAt(OffsetDateTime.parse("2024-05-10T06:31:37.358Z"))
                    .webUrl("https://light-meander.com/")
                    .build())
                .connectionId("<id>")
                .build();

        CreateAtsCandidateResponse res = sdk.candidate().createAtsCandidate()
                .request(req)
                .call();

        if (res.atsCandidate().isPresent()) {
            System.out.println(res.atsCandidate().get());
        }
    }
}
```

### Parameters

| Parameter                                                                         | Type                                                                              | Required                                                                          | Description                                                                       |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `request`                                                                         | [CreateAtsCandidateRequest](../../models/operations/CreateAtsCandidateRequest.md) | :heavy_check_mark:                                                                | The request object to use for the request.                                        |

### Response

**[CreateAtsCandidateResponse](../../models/operations/CreateAtsCandidateResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getAtsCandidate

Retrieves a single AtsCandidate by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="java" operationID="getAtsCandidate" method="get" path="/ats/{connection_id}/candidate/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetAtsCandidateRequest;
import to.unified.unified_java_sdk.models.operations.GetAtsCandidateResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetAtsCandidateRequest req = GetAtsCandidateRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        GetAtsCandidateResponse res = sdk.candidate().getAtsCandidate()
                .request(req)
                .call();

        if (res.atsCandidate().isPresent()) {
            System.out.println(res.atsCandidate().get());
        }
    }
}
```

### Parameters

| Parameter                                                                   | Type                                                                        | Required                                                                    | Description                                                                 |
| --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `request`                                                                   | [GetAtsCandidateRequest](../../models/operations/GetAtsCandidateRequest.md) | :heavy_check_mark:                                                          | The request object to use for the request.                                  |

### Response

**[GetAtsCandidateResponse](../../models/operations/GetAtsCandidateResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listAtsCandidates

Returns a list of AtsCandidates. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="java" operationID="listAtsCandidates" method="get" path="/ats/{connection_id}/candidate" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListAtsCandidatesRequest;
import to.unified.unified_java_sdk.models.operations.ListAtsCandidatesResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListAtsCandidatesRequest req = ListAtsCandidatesRequest.builder()
                .connectionId("<id>")
                .build();

        ListAtsCandidatesResponse res = sdk.candidate().listAtsCandidates()
                .request(req)
                .call();

        if (res.atsCandidates().isPresent()) {
            System.out.println(res.atsCandidates().get());
        }
    }
}
```

### Parameters

| Parameter                                                                       | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `request`                                                                       | [ListAtsCandidatesRequest](../../models/operations/ListAtsCandidatesRequest.md) | :heavy_check_mark:                                                              | The request object to use for the request.                                      |

### Response

**[ListAtsCandidatesResponse](../../models/operations/ListAtsCandidatesResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## patchAtsCandidate

Updates the AtsCandidate identified by `id`. Provide the unified AtsCandidate fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="patchAtsCandidate" method="patch" path="/ats/{connection_id}/candidate/{id}" example="ats_candidate" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import java.util.Map;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.PatchAtsCandidateRequest;
import to.unified.unified_java_sdk.models.operations.PatchAtsCandidateResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        PatchAtsCandidateRequest req = PatchAtsCandidateRequest.builder()
                .atsCandidate(AtsCandidate.builder()
                    .address(PropertyAtsCandidateAddress.builder()
                        .address1("699 Legros Falls")
                        .city("New Albertoboro")
                        .countryCode("US")
                        .postalCode("85550-0688")
                        .region("Minnesota")
                        .regionCode("WY")
                        .build())
                    .companyName("Doyle-Kutch LLC")
                    .createdAt(OffsetDateTime.parse("2023-10-16T05:42:56.049Z"))
                    .dateOfBirth(OffsetDateTime.parse("1994-07-05T19:48:57.631Z"))
                    .education(List.of(
                        AtsCandidateEducation.builder()
                            .degree("decide wise")
                            .endAt(OffsetDateTime.parse("1978-04-14T07:58:36.326Z"))
                            .fieldOfStudy("cui")
                            .institution("Kutch, Flatley and Schumm")
                            .level("phd")
                            .startAt(OffsetDateTime.parse("1994-06-09T13:31:39.059Z"))
                            .build(),
                        AtsCandidateEducation.builder()
                            .degree("ironclad where")
                            .endAt(OffsetDateTime.parse("1989-09-06T03:32:39.901Z"))
                            .fieldOfStudy("admiratio")
                            .institution("Hand Inc")
                            .level("highschool")
                            .startAt(OffsetDateTime.parse("1992-11-28T20:23:20.311Z"))
                            .build()))
                    .emails(List.of(
                        AtsEmail.builder()
                            .email("alyce.rempel@outlook.com")
                            .name("Alyce Rempel")
                            .type(AtsEmailType.HOME)
                            .build()))
                    .experiences(List.of(
                        AtsCandidateExperience.builder()
                            .companyName("Mayert - Rohan")
                            .description("Demonstro surgo sperno ustulo usitas curtus tactus consequuntur carpo.")
                            .endAt(OffsetDateTime.parse("1974-03-01T17:02:58.824Z"))
                            .isCurrent(false)
                            .startAt(OffsetDateTime.parse("1999-09-21T22:12:51.663Z"))
                            .title("Central Response Designer")
                            .build(),
                        AtsCandidateExperience.builder()
                            .companyName("Buckridge and Sons")
                            .description("Conscendo ipsa ara avaritia amplus.")
                            .endAt(OffsetDateTime.parse("2004-10-14T14:01:00.717Z"))
                            .isCurrent(true)
                            .startAt(OffsetDateTime.parse("1996-12-15T04:12:04.582Z"))
                            .title("Principal Brand Strategist")
                            .build()))
                    .firstName("Alyce")
                    .hasDoNotContact(true)
                    .id("ee859fa7-50e9-4a9a-86ec-cdb2b299da28")
                    .imageUrl("https://avatars.githubusercontent.com/u/99913246")
                    .isPrivate(false)
                    .jobIds(List.of())
                    .lastName("Rempel")
                    .linkUrls(List.of(
                        "https://www.linkedin.com/in/alyce-rempel"))
                    .metadata(List.of(
                        AtsMetadata.builder()
                            .extraData(AtsMetadataExtraData.of(Map.ofEntries(
                            )))
                            .format(AtsMetadataFormat.TEXT)
                            .id("e3950e3d-0c4b-4898-bfff-8fc5ec3e7ae1")
                            .namespace("custom")
                            .slug("custom_field")
                            .value(AtsMetadataValue.of("sperno"))
                            .build()))
                    .name("Alyce Rempel")
                    .origin(Origin.AGENCY)
                    .skills(List.of(
                        "vobis",
                        "acquiro"))
                    .sources(List.of(
                        "tripudio",
                        "volup"))
                    .summary("Laboriosam comitatus teres doloribus canonicus considero tersus adsuesco toties clam. Vulgo vesco venio absorbeo attonbitus complectus amor admitto occaecati. Curo deorsum conspergo ultio considero.")
                    .tags(List.of(
                        "alo"))
                    .telephones(List.of(
                        AtsTelephone.builder()
                            .telephone("(251) 489-6457")
                            .type(AtsTelephoneType.MOBILE)
                            .build()))
                    .title("Internal Paradigm Consultant")
                    .updatedAt(OffsetDateTime.parse("2024-05-10T06:31:37.361Z"))
                    .webUrl("https://light-meander.com/")
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        PatchAtsCandidateResponse res = sdk.candidate().patchAtsCandidate()
                .request(req)
                .call();

        if (res.atsCandidate().isPresent()) {
            System.out.println(res.atsCandidate().get());
        }
    }
}
```

### Parameters

| Parameter                                                                       | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `request`                                                                       | [PatchAtsCandidateRequest](../../models/operations/PatchAtsCandidateRequest.md) | :heavy_check_mark:                                                              | The request object to use for the request.                                      |

### Response

**[PatchAtsCandidateResponse](../../models/operations/PatchAtsCandidateResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## removeAtsCandidate

Deletes the AtsCandidate identified by `id`.

### Example Usage

<!-- UsageSnippet language="java" operationID="removeAtsCandidate" method="delete" path="/ats/{connection_id}/candidate/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.RemoveAtsCandidateRequest;
import to.unified.unified_java_sdk.models.operations.RemoveAtsCandidateResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        RemoveAtsCandidateRequest req = RemoveAtsCandidateRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        RemoveAtsCandidateResponse res = sdk.candidate().removeAtsCandidate()
                .request(req)
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                         | Type                                                                              | Required                                                                          | Description                                                                       |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `request`                                                                         | [RemoveAtsCandidateRequest](../../models/operations/RemoveAtsCandidateRequest.md) | :heavy_check_mark:                                                                | The request object to use for the request.                                        |

### Response

**[RemoveAtsCandidateResponse](../../models/operations/RemoveAtsCandidateResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## updateAtsCandidate

Updates the AtsCandidate identified by `id`. Provide the unified AtsCandidate fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="updateAtsCandidate" method="put" path="/ats/{connection_id}/candidate/{id}" example="ats_candidate" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import java.util.Map;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.UpdateAtsCandidateRequest;
import to.unified.unified_java_sdk.models.operations.UpdateAtsCandidateResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        UpdateAtsCandidateRequest req = UpdateAtsCandidateRequest.builder()
                .atsCandidate(AtsCandidate.builder()
                    .address(PropertyAtsCandidateAddress.builder()
                        .address1("699 Legros Falls")
                        .city("New Albertoboro")
                        .countryCode("US")
                        .postalCode("85550-0688")
                        .region("Minnesota")
                        .regionCode("WY")
                        .build())
                    .companyName("Doyle-Kutch LLC")
                    .createdAt(OffsetDateTime.parse("2023-10-16T05:42:56.049Z"))
                    .dateOfBirth(OffsetDateTime.parse("1994-07-05T19:48:57.631Z"))
                    .education(List.of(
                        AtsCandidateEducation.builder()
                            .degree("decide wise")
                            .endAt(OffsetDateTime.parse("1978-04-14T07:58:36.326Z"))
                            .fieldOfStudy("cui")
                            .institution("Kutch, Flatley and Schumm")
                            .level("phd")
                            .startAt(OffsetDateTime.parse("1994-06-09T13:31:39.059Z"))
                            .build(),
                        AtsCandidateEducation.builder()
                            .degree("ironclad where")
                            .endAt(OffsetDateTime.parse("1989-09-06T03:32:39.901Z"))
                            .fieldOfStudy("admiratio")
                            .institution("Hand Inc")
                            .level("highschool")
                            .startAt(OffsetDateTime.parse("1992-11-28T20:23:20.311Z"))
                            .build()))
                    .emails(List.of(
                        AtsEmail.builder()
                            .email("alyce.rempel@outlook.com")
                            .name("Alyce Rempel")
                            .type(AtsEmailType.HOME)
                            .build()))
                    .experiences(List.of(
                        AtsCandidateExperience.builder()
                            .companyName("Mayert - Rohan")
                            .description("Demonstro surgo sperno ustulo usitas curtus tactus consequuntur carpo.")
                            .endAt(OffsetDateTime.parse("1974-03-01T17:02:58.824Z"))
                            .isCurrent(false)
                            .startAt(OffsetDateTime.parse("1999-09-21T22:12:51.663Z"))
                            .title("Central Response Designer")
                            .build(),
                        AtsCandidateExperience.builder()
                            .companyName("Buckridge and Sons")
                            .description("Conscendo ipsa ara avaritia amplus.")
                            .endAt(OffsetDateTime.parse("2004-10-14T14:01:00.717Z"))
                            .isCurrent(true)
                            .startAt(OffsetDateTime.parse("1996-12-15T04:12:04.582Z"))
                            .title("Principal Brand Strategist")
                            .build()))
                    .firstName("Alyce")
                    .hasDoNotContact(true)
                    .id("ee859fa7-50e9-4a9a-86ec-cdb2b299da28")
                    .imageUrl("https://avatars.githubusercontent.com/u/99913246")
                    .isPrivate(false)
                    .jobIds(List.of())
                    .lastName("Rempel")
                    .linkUrls(List.of(
                        "https://www.linkedin.com/in/alyce-rempel"))
                    .metadata(List.of(
                        AtsMetadata.builder()
                            .extraData(AtsMetadataExtraData.of(Map.ofEntries(
                            )))
                            .format(AtsMetadataFormat.TEXT)
                            .id("e3950e3d-0c4b-4898-bfff-8fc5ec3e7ae1")
                            .namespace("custom")
                            .slug("custom_field")
                            .value(AtsMetadataValue.of("sperno"))
                            .build()))
                    .name("Alyce Rempel")
                    .origin(Origin.AGENCY)
                    .skills(List.of(
                        "vobis",
                        "acquiro"))
                    .sources(List.of(
                        "tripudio",
                        "volup"))
                    .summary("Laboriosam comitatus teres doloribus canonicus considero tersus adsuesco toties clam. Vulgo vesco venio absorbeo attonbitus complectus amor admitto occaecati. Curo deorsum conspergo ultio considero.")
                    .tags(List.of(
                        "alo"))
                    .telephones(List.of(
                        AtsTelephone.builder()
                            .telephone("(251) 489-6457")
                            .type(AtsTelephoneType.MOBILE)
                            .build()))
                    .title("Internal Paradigm Consultant")
                    .updatedAt(OffsetDateTime.parse("2024-05-10T06:31:37.361Z"))
                    .webUrl("https://light-meander.com/")
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        UpdateAtsCandidateResponse res = sdk.candidate().updateAtsCandidate()
                .request(req)
                .call();

        if (res.atsCandidate().isPresent()) {
            System.out.println(res.atsCandidate().get());
        }
    }
}
```

### Parameters

| Parameter                                                                         | Type                                                                              | Required                                                                          | Description                                                                       |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `request`                                                                         | [UpdateAtsCandidateRequest](../../models/operations/UpdateAtsCandidateRequest.md) | :heavy_check_mark:                                                                | The request object to use for the request.                                        |

### Response

**[UpdateAtsCandidateResponse](../../models/operations/UpdateAtsCandidateResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |