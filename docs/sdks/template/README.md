# Template

## Overview

### Available Operations

* [createComputeTemplate](#createcomputetemplate) - Create a template
* [getComputeTemplate](#getcomputetemplate) - Retrieve a template
* [getPrintingTemplate](#getprintingtemplate) - Retrieve a template
* [getSigningTemplate](#getsigningtemplate) - Retrieve a template
* [listComputeTemplates](#listcomputetemplates) - List all templates
* [listPrintingTemplates](#listprintingtemplates) - List all templates
* [listSigningTemplates](#listsigningtemplates) - List all templates
* [patchComputeTemplate](#patchcomputetemplate) - Update a template
* [removeComputeTemplate](#removecomputetemplate) - Remove a template
* [updateComputeTemplate](#updatecomputetemplate) - Update a template

## createComputeTemplate

Creates a ComputeTemplate. Provide the unified ComputeTemplate fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created ComputeTemplate.

### Example Usage

<!-- UsageSnippet language="java" operationID="createComputeTemplate" method="post" path="/compute/{connection_id}/template" example="compute_template" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreateComputeTemplateRequest;
import to.unified.unified_java_sdk.models.operations.CreateComputeTemplateResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        CreateComputeTemplateRequest req = CreateComputeTemplateRequest.builder()
                .computeTemplate(ComputeTemplate.builder()
                    .cpuCount(4d)
                    .createdAt(OffsetDateTime.parse("2023-02-23T03:28:59.864Z"))
                    .diskMb(10240d)
                    .dockerfile("FROM ubuntu:24.04\nRUN apt-get update")
                    .gpuCount(2d)
                    .gpuModel(ComputeTemplateGpuModel.NVIDIA_GH200)
                    .id("5acba5c4-8bff-442f-8592-a4c66d9c8bf9")
                    .image("jaunty-tarragon/demum:5.2")
                    .isPublic(false)
                    .lastUsedAt(OffsetDateTime.parse("2026-05-17T12:17:52.358Z"))
                    .memoryMb(8192d)
                    .metadata(List.of())
                    .name("online-matrix")
                    .ports(List.of(
                        8080d))
                    .status(ComputeTemplateStatus.OTHER)
                    .updatedAt(OffsetDateTime.parse("2025-03-19T19:10:58.790Z"))
                    .build())
                .connectionId("<id>")
                .build();

        CreateComputeTemplateResponse res = sdk.template().createComputeTemplate()
                .request(req)
                .call();

        if (res.computeTemplate().isPresent()) {
            System.out.println(res.computeTemplate().get());
        }
    }
}
```

### Parameters

| Parameter                                                                               | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `request`                                                                               | [CreateComputeTemplateRequest](../../models/operations/CreateComputeTemplateRequest.md) | :heavy_check_mark:                                                                      | The request object to use for the request.                                              |

### Response

**[CreateComputeTemplateResponse](../../models/operations/CreateComputeTemplateResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getComputeTemplate

Retrieves a single ComputeTemplate by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="java" operationID="getComputeTemplate" method="get" path="/compute/{connection_id}/template/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetComputeTemplateRequest;
import to.unified.unified_java_sdk.models.operations.GetComputeTemplateResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetComputeTemplateRequest req = GetComputeTemplateRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        GetComputeTemplateResponse res = sdk.template().getComputeTemplate()
                .request(req)
                .call();

        if (res.computeTemplate().isPresent()) {
            System.out.println(res.computeTemplate().get());
        }
    }
}
```

### Parameters

| Parameter                                                                         | Type                                                                              | Required                                                                          | Description                                                                       |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `request`                                                                         | [GetComputeTemplateRequest](../../models/operations/GetComputeTemplateRequest.md) | :heavy_check_mark:                                                                | The request object to use for the request.                                        |

### Response

**[GetComputeTemplateResponse](../../models/operations/GetComputeTemplateResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getPrintingTemplate

Retrieves a single PrintingTemplate by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="java" operationID="getPrintingTemplate" method="get" path="/printing/{connection_id}/template/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetPrintingTemplateRequest;
import to.unified.unified_java_sdk.models.operations.GetPrintingTemplateResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetPrintingTemplateRequest req = GetPrintingTemplateRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        GetPrintingTemplateResponse res = sdk.template().getPrintingTemplate()
                .request(req)
                .call();

        if (res.printingTemplate().isPresent()) {
            System.out.println(res.printingTemplate().get());
        }
    }
}
```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `request`                                                                           | [GetPrintingTemplateRequest](../../models/operations/GetPrintingTemplateRequest.md) | :heavy_check_mark:                                                                  | The request object to use for the request.                                          |

### Response

**[GetPrintingTemplateResponse](../../models/operations/GetPrintingTemplateResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getSigningTemplate

Retrieves a single SigningTemplate by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="java" operationID="getSigningTemplate" method="get" path="/signing/{connection_id}/template/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetSigningTemplateRequest;
import to.unified.unified_java_sdk.models.operations.GetSigningTemplateResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetSigningTemplateRequest req = GetSigningTemplateRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        GetSigningTemplateResponse res = sdk.template().getSigningTemplate()
                .request(req)
                .call();

        if (res.signingTemplate().isPresent()) {
            System.out.println(res.signingTemplate().get());
        }
    }
}
```

### Parameters

| Parameter                                                                         | Type                                                                              | Required                                                                          | Description                                                                       |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `request`                                                                         | [GetSigningTemplateRequest](../../models/operations/GetSigningTemplateRequest.md) | :heavy_check_mark:                                                                | The request object to use for the request.                                        |

### Response

**[GetSigningTemplateResponse](../../models/operations/GetSigningTemplateResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listComputeTemplates

Returns a list of ComputeTemplates. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="java" operationID="listComputeTemplates" method="get" path="/compute/{connection_id}/template" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListComputeTemplatesRequest;
import to.unified.unified_java_sdk.models.operations.ListComputeTemplatesResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListComputeTemplatesRequest req = ListComputeTemplatesRequest.builder()
                .connectionId("<id>")
                .build();

        ListComputeTemplatesResponse res = sdk.template().listComputeTemplates()
                .request(req)
                .call();

        if (res.computeTemplates().isPresent()) {
            System.out.println(res.computeTemplates().get());
        }
    }
}
```

### Parameters

| Parameter                                                                             | Type                                                                                  | Required                                                                              | Description                                                                           |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `request`                                                                             | [ListComputeTemplatesRequest](../../models/operations/ListComputeTemplatesRequest.md) | :heavy_check_mark:                                                                    | The request object to use for the request.                                            |

### Response

**[ListComputeTemplatesResponse](../../models/operations/ListComputeTemplatesResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listPrintingTemplates

Returns a list of PrintingTemplates. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="java" operationID="listPrintingTemplates" method="get" path="/printing/{connection_id}/template" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListPrintingTemplatesRequest;
import to.unified.unified_java_sdk.models.operations.ListPrintingTemplatesResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListPrintingTemplatesRequest req = ListPrintingTemplatesRequest.builder()
                .connectionId("<id>")
                .build();

        ListPrintingTemplatesResponse res = sdk.template().listPrintingTemplates()
                .request(req)
                .call();

        if (res.printingTemplates().isPresent()) {
            System.out.println(res.printingTemplates().get());
        }
    }
}
```

### Parameters

| Parameter                                                                               | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `request`                                                                               | [ListPrintingTemplatesRequest](../../models/operations/ListPrintingTemplatesRequest.md) | :heavy_check_mark:                                                                      | The request object to use for the request.                                              |

### Response

**[ListPrintingTemplatesResponse](../../models/operations/ListPrintingTemplatesResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listSigningTemplates

Returns a list of SigningTemplates. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="java" operationID="listSigningTemplates" method="get" path="/signing/{connection_id}/template" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListSigningTemplatesRequest;
import to.unified.unified_java_sdk.models.operations.ListSigningTemplatesResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListSigningTemplatesRequest req = ListSigningTemplatesRequest.builder()
                .connectionId("<id>")
                .build();

        ListSigningTemplatesResponse res = sdk.template().listSigningTemplates()
                .request(req)
                .call();

        if (res.signingTemplates().isPresent()) {
            System.out.println(res.signingTemplates().get());
        }
    }
}
```

### Parameters

| Parameter                                                                             | Type                                                                                  | Required                                                                              | Description                                                                           |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `request`                                                                             | [ListSigningTemplatesRequest](../../models/operations/ListSigningTemplatesRequest.md) | :heavy_check_mark:                                                                    | The request object to use for the request.                                            |

### Response

**[ListSigningTemplatesResponse](../../models/operations/ListSigningTemplatesResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## patchComputeTemplate

Updates the ComputeTemplate identified by `id`. Provide the unified ComputeTemplate fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="patchComputeTemplate" method="patch" path="/compute/{connection_id}/template/{id}" example="compute_template" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.PatchComputeTemplateRequest;
import to.unified.unified_java_sdk.models.operations.PatchComputeTemplateResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        PatchComputeTemplateRequest req = PatchComputeTemplateRequest.builder()
                .computeTemplate(ComputeTemplate.builder()
                    .cpuCount(4d)
                    .createdAt(OffsetDateTime.parse("2023-02-23T03:28:59.864Z"))
                    .diskMb(10240d)
                    .dockerfile("FROM ubuntu:24.04\nRUN apt-get update")
                    .gpuCount(2d)
                    .gpuModel(ComputeTemplateGpuModel.NVIDIA_GH200)
                    .id("aa056753-10c9-4817-b1bf-f013783b23df")
                    .image("jaunty-tarragon/demum:5.2")
                    .isPublic(false)
                    .lastUsedAt(OffsetDateTime.parse("2026-05-17T12:17:52.366Z"))
                    .memoryMb(8192d)
                    .metadata(List.of())
                    .name("online-matrix")
                    .ports(List.of(
                        8080d))
                    .status(ComputeTemplateStatus.OTHER)
                    .updatedAt(OffsetDateTime.parse("2025-03-19T19:10:58.795Z"))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        PatchComputeTemplateResponse res = sdk.template().patchComputeTemplate()
                .request(req)
                .call();

        if (res.computeTemplate().isPresent()) {
            System.out.println(res.computeTemplate().get());
        }
    }
}
```

### Parameters

| Parameter                                                                             | Type                                                                                  | Required                                                                              | Description                                                                           |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `request`                                                                             | [PatchComputeTemplateRequest](../../models/operations/PatchComputeTemplateRequest.md) | :heavy_check_mark:                                                                    | The request object to use for the request.                                            |

### Response

**[PatchComputeTemplateResponse](../../models/operations/PatchComputeTemplateResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## removeComputeTemplate

Deletes the ComputeTemplate identified by `id`.

### Example Usage

<!-- UsageSnippet language="java" operationID="removeComputeTemplate" method="delete" path="/compute/{connection_id}/template/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.RemoveComputeTemplateRequest;
import to.unified.unified_java_sdk.models.operations.RemoveComputeTemplateResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        RemoveComputeTemplateRequest req = RemoveComputeTemplateRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        RemoveComputeTemplateResponse res = sdk.template().removeComputeTemplate()
                .request(req)
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                               | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `request`                                                                               | [RemoveComputeTemplateRequest](../../models/operations/RemoveComputeTemplateRequest.md) | :heavy_check_mark:                                                                      | The request object to use for the request.                                              |

### Response

**[RemoveComputeTemplateResponse](../../models/operations/RemoveComputeTemplateResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## updateComputeTemplate

Updates the ComputeTemplate identified by `id`. Provide the unified ComputeTemplate fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="updateComputeTemplate" method="put" path="/compute/{connection_id}/template/{id}" example="compute_template" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.UpdateComputeTemplateRequest;
import to.unified.unified_java_sdk.models.operations.UpdateComputeTemplateResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        UpdateComputeTemplateRequest req = UpdateComputeTemplateRequest.builder()
                .computeTemplate(ComputeTemplate.builder()
                    .cpuCount(4d)
                    .createdAt(OffsetDateTime.parse("2023-02-23T03:28:59.864Z"))
                    .diskMb(10240d)
                    .dockerfile("FROM ubuntu:24.04\nRUN apt-get update")
                    .gpuCount(2d)
                    .gpuModel(ComputeTemplateGpuModel.NVIDIA_GH200)
                    .id("aa056753-10c9-4817-b1bf-f013783b23df")
                    .image("jaunty-tarragon/demum:5.2")
                    .isPublic(false)
                    .lastUsedAt(OffsetDateTime.parse("2026-05-17T12:17:52.366Z"))
                    .memoryMb(8192d)
                    .metadata(List.of())
                    .name("online-matrix")
                    .ports(List.of(
                        8080d))
                    .status(ComputeTemplateStatus.OTHER)
                    .updatedAt(OffsetDateTime.parse("2025-03-19T19:10:58.795Z"))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        UpdateComputeTemplateResponse res = sdk.template().updateComputeTemplate()
                .request(req)
                .call();

        if (res.computeTemplate().isPresent()) {
            System.out.println(res.computeTemplate().get());
        }
    }
}
```

### Parameters

| Parameter                                                                               | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `request`                                                                               | [UpdateComputeTemplateRequest](../../models/operations/UpdateComputeTemplateRequest.md) | :heavy_check_mark:                                                                      | The request object to use for the request.                                              |

### Response

**[UpdateComputeTemplateResponse](../../models/operations/UpdateComputeTemplateResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |