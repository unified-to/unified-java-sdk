# Issue

## Overview

### Available Operations

* [createQmsIssue](#createqmsissue) - Create an issue
* [getQmsIssue](#getqmsissue) - Retrieve an issue
* [getUnifiedIssue](#getunifiedissue) - Retrieve support issue
* [listQmsIssues](#listqmsissues) - List all issues
* [listUnifiedIssues](#listunifiedissues) - List support issues
* [patchQmsIssue](#patchqmsissue) - Update an issue
* [updateQmsIssue](#updateqmsissue) - Update an issue

## createQmsIssue

Creates a QmsIssue. Provide the unified QmsIssue fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created QmsIssue.

### Example Usage

<!-- UsageSnippet language="java" operationID="createQmsIssue" method="post" path="/qms/{connection_id}/issue" example="qms_issue" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreateQmsIssueRequest;
import to.unified.unified_java_sdk.models.operations.CreateQmsIssueResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        CreateQmsIssueRequest req = CreateQmsIssueRequest.builder()
                .qmsIssue(QmsIssue.builder()
                    .actionIds(List.of())
                    .affectedItems(List.of(
                        QmsAffectedItem.builder()
                            .partNumber("PRT-051260")
                            .quantity(27d)
                            .revision("B")
                            .serialNumber("SN-419784")
                            .build()))
                    .changeIds(List.of())
                    .createdAt(OffsetDateTime.parse("2020-06-10T05:10:42.904Z"))
                    .description("Contabesco convoco uxor avaritia volaticus dens casso.")
                    .dueAt(OffsetDateTime.parse("2024-08-12T06:24:29.806Z"))
                    .fileIds(List.of())
                    .id("6ff2d790-6019-4f01-b936-440171352b0b")
                    .lifecycleState("In Progress")
                    .metadata(List.of())
                    .name("Labeling error on individual")
                    .number("CMP-5154")
                    .openedAt(OffsetDateTime.parse("2024-08-02T01:02:39.777Z"))
                    .originalType("Customer Complaint")
                    .severity(Severity.MEDIUM)
                    .source(QmsIssueSource.CUSTOMER)
                    .status(QmsIssueStatus.IN_PROGRESS)
                    .type(QmsIssueType.COMPLAINT)
                    .updatedAt(OffsetDateTime.parse("2021-03-17T15:47:02.188Z"))
                    .url("https://edible-vicinity.com/")
                    .build())
                .connectionId("<id>")
                .build();

        CreateQmsIssueResponse res = sdk.issue().createQmsIssue()
                .request(req)
                .call();

        if (res.qmsIssue().isPresent()) {
            System.out.println(res.qmsIssue().get());
        }
    }
}
```

### Parameters

| Parameter                                                                 | Type                                                                      | Required                                                                  | Description                                                               |
| ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `request`                                                                 | [CreateQmsIssueRequest](../../models/operations/CreateQmsIssueRequest.md) | :heavy_check_mark:                                                        | The request object to use for the request.                                |

### Response

**[CreateQmsIssueResponse](../../models/operations/CreateQmsIssueResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getQmsIssue

Retrieves a single QmsIssue by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="java" operationID="getQmsIssue" method="get" path="/qms/{connection_id}/issue/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetQmsIssueRequest;
import to.unified.unified_java_sdk.models.operations.GetQmsIssueResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetQmsIssueRequest req = GetQmsIssueRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        GetQmsIssueResponse res = sdk.issue().getQmsIssue()
                .request(req)
                .call();

        if (res.qmsIssue().isPresent()) {
            System.out.println(res.qmsIssue().get());
        }
    }
}
```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `request`                                                           | [GetQmsIssueRequest](../../models/operations/GetQmsIssueRequest.md) | :heavy_check_mark:                                                  | The request object to use for the request.                          |

### Response

**[GetQmsIssueResponse](../../models/operations/GetQmsIssueResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getUnifiedIssue

Retrieve support issue

### Example Usage

<!-- UsageSnippet language="java" operationID="getUnifiedIssue" method="get" path="/unified/issue/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetUnifiedIssueRequest;
import to.unified.unified_java_sdk.models.operations.GetUnifiedIssueResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetUnifiedIssueRequest req = GetUnifiedIssueRequest.builder()
                .id("<id>")
                .build();

        GetUnifiedIssueResponse res = sdk.issue().getUnifiedIssue()
                .request(req)
                .call();

        if (res.issue().isPresent()) {
            System.out.println(res.issue().get());
        }
    }
}
```

### Parameters

| Parameter                                                                   | Type                                                                        | Required                                                                    | Description                                                                 |
| --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `request`                                                                   | [GetUnifiedIssueRequest](../../models/operations/GetUnifiedIssueRequest.md) | :heavy_check_mark:                                                          | The request object to use for the request.                                  |

### Response

**[GetUnifiedIssueResponse](../../models/operations/GetUnifiedIssueResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listQmsIssues

Returns a list of QmsIssues. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="java" operationID="listQmsIssues" method="get" path="/qms/{connection_id}/issue" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListQmsIssuesRequest;
import to.unified.unified_java_sdk.models.operations.ListQmsIssuesResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListQmsIssuesRequest req = ListQmsIssuesRequest.builder()
                .connectionId("<id>")
                .build();

        ListQmsIssuesResponse res = sdk.issue().listQmsIssues()
                .request(req)
                .call();

        if (res.qmsIssues().isPresent()) {
            System.out.println(res.qmsIssues().get());
        }
    }
}
```

### Parameters

| Parameter                                                               | Type                                                                    | Required                                                                | Description                                                             |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `request`                                                               | [ListQmsIssuesRequest](../../models/operations/ListQmsIssuesRequest.md) | :heavy_check_mark:                                                      | The request object to use for the request.                              |

### Response

**[ListQmsIssuesResponse](../../models/operations/ListQmsIssuesResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listUnifiedIssues

List support issues

### Example Usage

<!-- UsageSnippet language="java" operationID="listUnifiedIssues" method="get" path="/unified/issue" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListUnifiedIssuesResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListUnifiedIssuesResponse res = sdk.issue().listUnifiedIssues()
                .call();

        if (res.issues().isPresent()) {
            System.out.println(res.issues().get());
        }
    }
}
```

### Parameters

| Parameter                                                                       | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `request`                                                                       | [ListUnifiedIssuesRequest](../../models/operations/ListUnifiedIssuesRequest.md) | :heavy_check_mark:                                                              | The request object to use for the request.                                      |

### Response

**[ListUnifiedIssuesResponse](../../models/operations/ListUnifiedIssuesResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## patchQmsIssue

Updates the QmsIssue identified by `id`. Provide the unified QmsIssue fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="patchQmsIssue" method="patch" path="/qms/{connection_id}/issue/{id}" example="qms_issue" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.PatchQmsIssueRequest;
import to.unified.unified_java_sdk.models.operations.PatchQmsIssueResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        PatchQmsIssueRequest req = PatchQmsIssueRequest.builder()
                .qmsIssue(QmsIssue.builder()
                    .actionIds(List.of())
                    .affectedItems(List.of(
                        QmsAffectedItem.builder()
                            .partNumber("PRT-051260")
                            .quantity(27d)
                            .revision("B")
                            .serialNumber("SN-419784")
                            .build()))
                    .changeIds(List.of())
                    .createdAt(OffsetDateTime.parse("2020-06-10T05:10:42.904Z"))
                    .description("Contabesco convoco uxor avaritia volaticus dens casso.")
                    .dueAt(OffsetDateTime.parse("2024-08-12T06:24:29.812Z"))
                    .fileIds(List.of())
                    .id("24680073-7f86-467c-972d-418c2c924a6f")
                    .lifecycleState("In Progress")
                    .metadata(List.of())
                    .name("Labeling error on individual")
                    .number("CMP-5154")
                    .openedAt(OffsetDateTime.parse("2024-08-02T01:02:39.783Z"))
                    .originalType("Customer Complaint")
                    .severity(Severity.MEDIUM)
                    .source(QmsIssueSource.CUSTOMER)
                    .status(QmsIssueStatus.IN_PROGRESS)
                    .type(QmsIssueType.COMPLAINT)
                    .updatedAt(OffsetDateTime.parse("2021-03-17T15:47:02.189Z"))
                    .url("https://edible-vicinity.com/")
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        PatchQmsIssueResponse res = sdk.issue().patchQmsIssue()
                .request(req)
                .call();

        if (res.qmsIssue().isPresent()) {
            System.out.println(res.qmsIssue().get());
        }
    }
}
```

### Parameters

| Parameter                                                               | Type                                                                    | Required                                                                | Description                                                             |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `request`                                                               | [PatchQmsIssueRequest](../../models/operations/PatchQmsIssueRequest.md) | :heavy_check_mark:                                                      | The request object to use for the request.                              |

### Response

**[PatchQmsIssueResponse](../../models/operations/PatchQmsIssueResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## updateQmsIssue

Updates the QmsIssue identified by `id`. Provide the unified QmsIssue fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="updateQmsIssue" method="put" path="/qms/{connection_id}/issue/{id}" example="qms_issue" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.UpdateQmsIssueRequest;
import to.unified.unified_java_sdk.models.operations.UpdateQmsIssueResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        UpdateQmsIssueRequest req = UpdateQmsIssueRequest.builder()
                .qmsIssue(QmsIssue.builder()
                    .actionIds(List.of())
                    .affectedItems(List.of(
                        QmsAffectedItem.builder()
                            .partNumber("PRT-051260")
                            .quantity(27d)
                            .revision("B")
                            .serialNumber("SN-419784")
                            .build()))
                    .changeIds(List.of())
                    .createdAt(OffsetDateTime.parse("2020-06-10T05:10:42.904Z"))
                    .description("Contabesco convoco uxor avaritia volaticus dens casso.")
                    .dueAt(OffsetDateTime.parse("2024-08-12T06:24:29.812Z"))
                    .fileIds(List.of())
                    .id("24680073-7f86-467c-972d-418c2c924a6f")
                    .lifecycleState("In Progress")
                    .metadata(List.of())
                    .name("Labeling error on individual")
                    .number("CMP-5154")
                    .openedAt(OffsetDateTime.parse("2024-08-02T01:02:39.783Z"))
                    .originalType("Customer Complaint")
                    .severity(Severity.MEDIUM)
                    .source(QmsIssueSource.CUSTOMER)
                    .status(QmsIssueStatus.IN_PROGRESS)
                    .type(QmsIssueType.COMPLAINT)
                    .updatedAt(OffsetDateTime.parse("2021-03-17T15:47:02.189Z"))
                    .url("https://edible-vicinity.com/")
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        UpdateQmsIssueResponse res = sdk.issue().updateQmsIssue()
                .request(req)
                .call();

        if (res.qmsIssue().isPresent()) {
            System.out.println(res.qmsIssue().get());
        }
    }
}
```

### Parameters

| Parameter                                                                 | Type                                                                      | Required                                                                  | Description                                                               |
| ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `request`                                                                 | [UpdateQmsIssueRequest](../../models/operations/UpdateQmsIssueRequest.md) | :heavy_check_mark:                                                        | The request object to use for the request.                                |

### Response

**[UpdateQmsIssueResponse](../../models/operations/UpdateQmsIssueResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |