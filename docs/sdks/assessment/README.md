# Assessment

## Overview

### Available Operations

* [createAssessmentOrder](#createassessmentorder) - Create an order
* [createAssessmentPackage](#createassessmentpackage) - Create an assessment package
* [getAssessmentOrder](#getassessmentorder) - Retrieve an order
* [getAssessmentPackage](#getassessmentpackage) - Get an assessment package
* [listAssessmentPackages](#listassessmentpackages) - List assessment packages
* [patchAssessmentOrder](#patchassessmentorder) - Update an order
* [patchAssessmentPackage](#patchassessmentpackage) - Update an assessment package
* [removeAssessmentPackage](#removeassessmentpackage) - Delete an assessment package
* [updateAssessmentOrder](#updateassessmentorder) - Update an order
* [updateAssessmentPackage](#updateassessmentpackage) - Update an assessment package

## createAssessmentOrder

Creates a AssessmentOrder. Provide the unified AssessmentOrder fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AssessmentOrder.

### Example Usage

<!-- UsageSnippet language="java" operationID="createAssessmentOrder" method="post" path="/assessment/{connection_id}/order" example="assessment_order" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreateAssessmentOrderRequest;
import to.unified.unified_java_sdk.models.operations.CreateAssessmentOrderResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        CreateAssessmentOrderRequest req = CreateAssessmentOrderRequest.builder()
                .assessmentOrder(AssessmentOrder.builder()
                    .connectionId("")
                    .workspaceId("<id>")
                    .createdAt(OffsetDateTime.parse("2021-09-18T10:33:57.803Z"))
                    .id("39155b00-6ffc-4d69-8d62-50036f000789")
                    .metadata(List.of())
                    .parameters(List.of())
                    .profileAddresses(List.of())
                    .profileDateOfBirth("1989-07-22T16:18:37.650Z")
                    .profileEmails(List.of(
                        "jordan.braun@icloud.com"))
                    .profileFirstName("Jordan")
                    .profileGender(ProfileGender.NON_BINARY)
                    .profileLastName("Braun")
                    .profileName("Jordan Braun")
                    .profileResumeUrl("https://astonishing-bug.com/")
                    .profileSocialMediaUrls(List.of())
                    .profileTelephones(List.of(
                        "322.658.2806 x3159"))
                    .reference("calcar")
                    .responseAttributes(List.of())
                    .responseDetails(List.of())
                    .responseDownloadUrls(List.of())
                    .responseMaxScore(84d)
                    .responseScore(82d)
                    .responseStatus(ResponseStatus.REJECTED)
                    .responseUrl("https://nervous-daughter.info/")
                    .status(AssessmentOrderStatus.REJECTED)
                    .targetUrl("https://idolized-suv.info")
                    .updatedAt(OffsetDateTime.parse("2023-02-11T20:57:15.493Z"))
                    .build())
                .connectionId("<id>")
                .build();

        CreateAssessmentOrderResponse res = sdk.assessment().createAssessmentOrder()
                .request(req)
                .call();

        if (res.assessmentOrder().isPresent()) {
            System.out.println(res.assessmentOrder().get());
        }
    }
}
```

### Parameters

| Parameter                                                                               | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `request`                                                                               | [CreateAssessmentOrderRequest](../../models/operations/CreateAssessmentOrderRequest.md) | :heavy_check_mark:                                                                      | The request object to use for the request.                                              |

### Response

**[CreateAssessmentOrderResponse](../../models/operations/CreateAssessmentOrderResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## createAssessmentPackage

Create an assessment package

### Example Usage

<!-- UsageSnippet language="java" operationID="createAssessmentPackage" method="post" path="/assessment/{connection_id}/package" example="assessment_package" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreateAssessmentPackageRequest;
import to.unified.unified_java_sdk.models.operations.CreateAssessmentPackageResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        CreateAssessmentPackageRequest req = CreateAssessmentPackageRequest.builder()
                .assessmentPackage(AssessmentPackage.builder()
                    .type(AssessmentPackageType.VIDEO_INTERVIEW)
                    .aliases(List.of(
                        "ancilla"))
                    .createdAt(OffsetDateTime.parse("2022-11-18T19:48:39.433Z"))
                    .description("Urbs tergiversatio admitto summa accusator.")
                    .hasRedirectUrl(true)
                    .hasTargetUrl(false)
                    .id("3997e109-8b0e-4783-80e0-53a88cc11e1a")
                    .infoUrl("https://unkempt-habit.net")
                    .integrationTypes(List.of(
                        "tabesco"))
                    .maxScore(22d)
                    .metadata(List.of())
                    .name("Doloremque vigor surgo tabella cupiditas abduco clarus clamo consectetur averto.")
                    .needsIpAddress(true)
                    .parameters(List.of())
                    .regions(List.of())
                    .tags(List.of(
                        "eos"))
                    .updatedAt(OffsetDateTime.parse("2023-10-09T06:07:33.631Z"))
                    .build())
                .connectionId("<id>")
                .build();

        CreateAssessmentPackageResponse res = sdk.assessment().createAssessmentPackage()
                .request(req)
                .call();

        if (res.assessmentPackage().isPresent()) {
            System.out.println(res.assessmentPackage().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                   | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `request`                                                                                   | [CreateAssessmentPackageRequest](../../models/operations/CreateAssessmentPackageRequest.md) | :heavy_check_mark:                                                                          | The request object to use for the request.                                                  |

### Response

**[CreateAssessmentPackageResponse](../../models/operations/CreateAssessmentPackageResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getAssessmentOrder

Retrieves a single AssessmentOrder by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="java" operationID="getAssessmentOrder" method="get" path="/assessment/{connection_id}/order/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetAssessmentOrderRequest;
import to.unified.unified_java_sdk.models.operations.GetAssessmentOrderResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetAssessmentOrderRequest req = GetAssessmentOrderRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        GetAssessmentOrderResponse res = sdk.assessment().getAssessmentOrder()
                .request(req)
                .call();

        if (res.assessmentOrder().isPresent()) {
            System.out.println(res.assessmentOrder().get());
        }
    }
}
```

### Parameters

| Parameter                                                                         | Type                                                                              | Required                                                                          | Description                                                                       |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `request`                                                                         | [GetAssessmentOrderRequest](../../models/operations/GetAssessmentOrderRequest.md) | :heavy_check_mark:                                                                | The request object to use for the request.                                        |

### Response

**[GetAssessmentOrderResponse](../../models/operations/GetAssessmentOrderResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getAssessmentPackage

Get an assessment package

### Example Usage

<!-- UsageSnippet language="java" operationID="getAssessmentPackage" method="get" path="/assessment/{connection_id}/package/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetAssessmentPackageRequest;
import to.unified.unified_java_sdk.models.operations.GetAssessmentPackageResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetAssessmentPackageRequest req = GetAssessmentPackageRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        GetAssessmentPackageResponse res = sdk.assessment().getAssessmentPackage()
                .request(req)
                .call();

        if (res.assessmentPackage().isPresent()) {
            System.out.println(res.assessmentPackage().get());
        }
    }
}
```

### Parameters

| Parameter                                                                             | Type                                                                                  | Required                                                                              | Description                                                                           |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `request`                                                                             | [GetAssessmentPackageRequest](../../models/operations/GetAssessmentPackageRequest.md) | :heavy_check_mark:                                                                    | The request object to use for the request.                                            |

### Response

**[GetAssessmentPackageResponse](../../models/operations/GetAssessmentPackageResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listAssessmentPackages

List assessment packages

### Example Usage

<!-- UsageSnippet language="java" operationID="listAssessmentPackages" method="get" path="/assessment/{connection_id}/package" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListAssessmentPackagesRequest;
import to.unified.unified_java_sdk.models.operations.ListAssessmentPackagesResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListAssessmentPackagesRequest req = ListAssessmentPackagesRequest.builder()
                .connectionId("<id>")
                .build();

        ListAssessmentPackagesResponse res = sdk.assessment().listAssessmentPackages()
                .request(req)
                .call();

        if (res.assessmentPackages().isPresent()) {
            System.out.println(res.assessmentPackages().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [ListAssessmentPackagesRequest](../../models/operations/ListAssessmentPackagesRequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[ListAssessmentPackagesResponse](../../models/operations/ListAssessmentPackagesResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## patchAssessmentOrder

Updates the AssessmentOrder identified by `id`. Provide the unified AssessmentOrder fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="patchAssessmentOrder" method="patch" path="/assessment/{connection_id}/order/{id}" example="assessment_order" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.PatchAssessmentOrderRequest;
import to.unified.unified_java_sdk.models.operations.PatchAssessmentOrderResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        PatchAssessmentOrderRequest req = PatchAssessmentOrderRequest.builder()
                .assessmentOrder(AssessmentOrder.builder()
                    .connectionId("")
                    .workspaceId("<id>")
                    .createdAt(OffsetDateTime.parse("2021-09-18T10:33:57.803Z"))
                    .id("fb8a4f36-c4c2-4bb4-9075-dc07196df679")
                    .metadata(List.of())
                    .parameters(List.of())
                    .profileAddresses(List.of())
                    .profileDateOfBirth("1989-07-22T16:18:37.650Z")
                    .profileEmails(List.of(
                        "jordan.braun@icloud.com"))
                    .profileFirstName("Jordan")
                    .profileGender(ProfileGender.NON_BINARY)
                    .profileLastName("Braun")
                    .profileName("Jordan Braun")
                    .profileResumeUrl("https://astonishing-bug.com/")
                    .profileSocialMediaUrls(List.of())
                    .profileTelephones(List.of(
                        "322.658.2806 x3159"))
                    .reference("calcar")
                    .responseAttributes(List.of())
                    .responseDetails(List.of())
                    .responseDownloadUrls(List.of())
                    .responseMaxScore(84d)
                    .responseScore(82d)
                    .responseStatus(ResponseStatus.REJECTED)
                    .responseUrl("https://nervous-daughter.info/")
                    .status(AssessmentOrderStatus.REJECTED)
                    .targetUrl("https://idolized-suv.info")
                    .updatedAt(OffsetDateTime.parse("2023-02-11T20:57:15.496Z"))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        PatchAssessmentOrderResponse res = sdk.assessment().patchAssessmentOrder()
                .request(req)
                .call();

        if (res.assessmentOrder().isPresent()) {
            System.out.println(res.assessmentOrder().get());
        }
    }
}
```

### Parameters

| Parameter                                                                             | Type                                                                                  | Required                                                                              | Description                                                                           |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `request`                                                                             | [PatchAssessmentOrderRequest](../../models/operations/PatchAssessmentOrderRequest.md) | :heavy_check_mark:                                                                    | The request object to use for the request.                                            |

### Response

**[PatchAssessmentOrderResponse](../../models/operations/PatchAssessmentOrderResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## patchAssessmentPackage

Update an assessment package

### Example Usage

<!-- UsageSnippet language="java" operationID="patchAssessmentPackage" method="patch" path="/assessment/{connection_id}/package/{id}" example="assessment_package" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.PatchAssessmentPackageRequest;
import to.unified.unified_java_sdk.models.operations.PatchAssessmentPackageResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        PatchAssessmentPackageRequest req = PatchAssessmentPackageRequest.builder()
                .assessmentPackage(AssessmentPackage.builder()
                    .type(AssessmentPackageType.VIDEO_INTERVIEW)
                    .aliases(List.of(
                        "ancilla"))
                    .createdAt(OffsetDateTime.parse("2022-11-18T19:48:39.433Z"))
                    .description("Urbs tergiversatio admitto summa accusator.")
                    .hasRedirectUrl(true)
                    .hasTargetUrl(false)
                    .id("acdb112a-062a-4920-9180-a8f2365fd6a6")
                    .infoUrl("https://unkempt-habit.net")
                    .integrationTypes(List.of(
                        "tabesco"))
                    .maxScore(22d)
                    .metadata(List.of())
                    .name("Doloremque vigor surgo tabella cupiditas abduco clarus clamo consectetur averto.")
                    .needsIpAddress(true)
                    .parameters(List.of())
                    .regions(List.of())
                    .tags(List.of(
                        "eos"))
                    .updatedAt(OffsetDateTime.parse("2023-10-09T06:07:33.633Z"))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        PatchAssessmentPackageResponse res = sdk.assessment().patchAssessmentPackage()
                .request(req)
                .call();

        if (res.assessmentPackage().isPresent()) {
            System.out.println(res.assessmentPackage().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [PatchAssessmentPackageRequest](../../models/operations/PatchAssessmentPackageRequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[PatchAssessmentPackageResponse](../../models/operations/PatchAssessmentPackageResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## removeAssessmentPackage

Delete an assessment package

### Example Usage

<!-- UsageSnippet language="java" operationID="removeAssessmentPackage" method="delete" path="/assessment/{connection_id}/package/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.RemoveAssessmentPackageRequest;
import to.unified.unified_java_sdk.models.operations.RemoveAssessmentPackageResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        RemoveAssessmentPackageRequest req = RemoveAssessmentPackageRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        RemoveAssessmentPackageResponse res = sdk.assessment().removeAssessmentPackage()
                .request(req)
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                                   | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `request`                                                                                   | [RemoveAssessmentPackageRequest](../../models/operations/RemoveAssessmentPackageRequest.md) | :heavy_check_mark:                                                                          | The request object to use for the request.                                                  |

### Response

**[RemoveAssessmentPackageResponse](../../models/operations/RemoveAssessmentPackageResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## updateAssessmentOrder

Updates the AssessmentOrder identified by `id`. Provide the unified AssessmentOrder fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="updateAssessmentOrder" method="put" path="/assessment/{connection_id}/order/{id}" example="assessment_order" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.UpdateAssessmentOrderRequest;
import to.unified.unified_java_sdk.models.operations.UpdateAssessmentOrderResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        UpdateAssessmentOrderRequest req = UpdateAssessmentOrderRequest.builder()
                .assessmentOrder(AssessmentOrder.builder()
                    .connectionId("")
                    .workspaceId("<id>")
                    .createdAt(OffsetDateTime.parse("2021-09-18T10:33:57.803Z"))
                    .id("fb8a4f36-c4c2-4bb4-9075-dc07196df679")
                    .metadata(List.of())
                    .parameters(List.of())
                    .profileAddresses(List.of())
                    .profileDateOfBirth("1989-07-22T16:18:37.650Z")
                    .profileEmails(List.of(
                        "jordan.braun@icloud.com"))
                    .profileFirstName("Jordan")
                    .profileGender(ProfileGender.NON_BINARY)
                    .profileLastName("Braun")
                    .profileName("Jordan Braun")
                    .profileResumeUrl("https://astonishing-bug.com/")
                    .profileSocialMediaUrls(List.of())
                    .profileTelephones(List.of(
                        "322.658.2806 x3159"))
                    .reference("calcar")
                    .responseAttributes(List.of())
                    .responseDetails(List.of())
                    .responseDownloadUrls(List.of())
                    .responseMaxScore(84d)
                    .responseScore(82d)
                    .responseStatus(ResponseStatus.REJECTED)
                    .responseUrl("https://nervous-daughter.info/")
                    .status(AssessmentOrderStatus.REJECTED)
                    .targetUrl("https://idolized-suv.info")
                    .updatedAt(OffsetDateTime.parse("2023-02-11T20:57:15.496Z"))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        UpdateAssessmentOrderResponse res = sdk.assessment().updateAssessmentOrder()
                .request(req)
                .call();

        if (res.assessmentOrder().isPresent()) {
            System.out.println(res.assessmentOrder().get());
        }
    }
}
```

### Parameters

| Parameter                                                                               | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `request`                                                                               | [UpdateAssessmentOrderRequest](../../models/operations/UpdateAssessmentOrderRequest.md) | :heavy_check_mark:                                                                      | The request object to use for the request.                                              |

### Response

**[UpdateAssessmentOrderResponse](../../models/operations/UpdateAssessmentOrderResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## updateAssessmentPackage

Update an assessment package

### Example Usage

<!-- UsageSnippet language="java" operationID="updateAssessmentPackage" method="put" path="/assessment/{connection_id}/package/{id}" example="assessment_package" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.UpdateAssessmentPackageRequest;
import to.unified.unified_java_sdk.models.operations.UpdateAssessmentPackageResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        UpdateAssessmentPackageRequest req = UpdateAssessmentPackageRequest.builder()
                .assessmentPackage(AssessmentPackage.builder()
                    .type(AssessmentPackageType.VIDEO_INTERVIEW)
                    .aliases(List.of(
                        "ancilla"))
                    .createdAt(OffsetDateTime.parse("2022-11-18T19:48:39.433Z"))
                    .description("Urbs tergiversatio admitto summa accusator.")
                    .hasRedirectUrl(true)
                    .hasTargetUrl(false)
                    .id("acdb112a-062a-4920-9180-a8f2365fd6a6")
                    .infoUrl("https://unkempt-habit.net")
                    .integrationTypes(List.of(
                        "tabesco"))
                    .maxScore(22d)
                    .metadata(List.of())
                    .name("Doloremque vigor surgo tabella cupiditas abduco clarus clamo consectetur averto.")
                    .needsIpAddress(true)
                    .parameters(List.of())
                    .regions(List.of())
                    .tags(List.of(
                        "eos"))
                    .updatedAt(OffsetDateTime.parse("2023-10-09T06:07:33.633Z"))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        UpdateAssessmentPackageResponse res = sdk.assessment().updateAssessmentPackage()
                .request(req)
                .call();

        if (res.assessmentPackage().isPresent()) {
            System.out.println(res.assessmentPackage().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                   | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `request`                                                                                   | [UpdateAssessmentPackageRequest](../../models/operations/UpdateAssessmentPackageRequest.md) | :heavy_check_mark:                                                                          | The request object to use for the request.                                                  |

### Response

**[UpdateAssessmentPackageResponse](../../models/operations/UpdateAssessmentPackageResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |