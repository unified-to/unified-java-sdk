# Unified

## Overview

### Available Operations

* [createUnifiedConnection](#createunifiedconnection) - Create connection
* [createUnifiedConnectionReauth](#createunifiedconnectionreauth) - Create a re-authorization token for a connection
* [createUnifiedEnvironment](#createunifiedenvironment) - Create new environments
* [createUnifiedFieldmapping](#createunifiedfieldmapping) - Create field mappings for an integration and object
* [createUnifiedSecretsmanager](#createunifiedsecretsmanager) - Create secrets manager
* [createUnifiedWebhook](#createunifiedwebhook) - Create webhook subscription
* [createUnifiedWorkspaceintegration](#createunifiedworkspaceintegration) - Create workspace integration
* [getUnifiedApicall](#getunifiedapicall) - Retrieve specific API Call by its ID
* [getUnifiedConnection](#getunifiedconnection) - Retrieve connection
* [getUnifiedFieldmapping](#getunifiedfieldmapping) - Retrieve field mappings
* [getUnifiedIntegrationAuth](#getunifiedintegrationauth) - Authorize or re-authorize a connection
* [getUnifiedIssue](#getunifiedissue) - Retrieve support issue
* [getUnifiedPerson](#getunifiedperson) - Retrieve a person by ID
* [getUnifiedSecretsmanager](#getunifiedsecretsmanager) - Retrieve secrets manager
* [getUnifiedWebhook](#getunifiedwebhook) - Retrieve webhook by its ID
* [getUnifiedWorkspaceintegration](#getunifiedworkspaceintegration) - Retrieve workspace integration
* [listUnifiedApicalls](#listunifiedapicalls) - Returns API Calls
* [listUnifiedApicallusages](#listunifiedapicallusages) - Returns API call usage
* [listUnifiedConnections](#listunifiedconnections) - List all connections
* [listUnifiedEnvironments](#listunifiedenvironments) - Returns all environments
* [listUnifiedFieldmappings](#listunifiedfieldmappings) - List field mappings
* [listUnifiedIntegrationWorkspaces](#listunifiedintegrationworkspaces) - Returns all activated integrations in a workspace
* [listUnifiedIntegrations](#listunifiedintegrations) - Returns all integrations
* [listUnifiedIssues](#listunifiedissues) - List support issues
* [listUnifiedNotifications](#listunifiednotifications) - List event notifications
* [listUnifiedPeople](#listunifiedpeople) - Search for persons by email addresses
* [listUnifiedSecretsmanagerInstructions](#listunifiedsecretsmanagerinstructions) - List secrets manager setup instructions
* [listUnifiedSecretsmanagerSecrets](#listunifiedsecretsmanagersecrets) - List secrets in a secrets manager
* [listUnifiedSecretsmanagers](#listunifiedsecretsmanagers) - List secrets managers
* [listUnifiedWebhooks](#listunifiedwebhooks) - Returns all registered webhooks
* [listUnifiedWorkspaceintegrations](#listunifiedworkspaceintegrations) - List workspace integrations
* [patchUnifiedConnection](#patchunifiedconnection) - Update connection
* [patchUnifiedFieldmapping](#patchunifiedfieldmapping) - Update field mappings
* [patchUnifiedSecretsmanager](#patchunifiedsecretsmanager) - Update secrets manager
* [patchUnifiedWebhook](#patchunifiedwebhook) - Update webhook subscription
* [patchUnifiedWebhookResume](#patchunifiedwebhookresume) - Resume an unhealthy webhook subscription
* [patchUnifiedWebhookTrigger](#patchunifiedwebhooktrigger) - Trigger webhook
* [patchUnifiedWorkspaceintegration](#patchunifiedworkspaceintegration) - Update workspace integration
* [removeUnifiedConnection](#removeunifiedconnection) - Remove connection
* [removeUnifiedEnvironment](#removeunifiedenvironment) - Remove an environment
* [removeUnifiedFieldmapping](#removeunifiedfieldmapping) - Remove field mappings
* [removeUnifiedPerson](#removeunifiedperson) - Erase email addresses from the unified persons
* [removeUnifiedSecretsmanager](#removeunifiedsecretsmanager) - Remove secrets manager
* [removeUnifiedWebhook](#removeunifiedwebhook) - Remove webhook subscription
* [removeUnifiedWorkspaceintegration](#removeunifiedworkspaceintegration) - Remove workspace integration
* [updateUnifiedConnection](#updateunifiedconnection) - Update connection
* [updateUnifiedFieldmapping](#updateunifiedfieldmapping) - Update field mappings
* [updateUnifiedSecretsmanager](#updateunifiedsecretsmanager) - Update secrets manager
* [updateUnifiedWebhook](#updateunifiedwebhook) - Update webhook subscription
* [updateUnifiedWebhookResume](#updateunifiedwebhookresume) - Resume an unhealthy webhook subscription
* [updateUnifiedWebhookTrigger](#updateunifiedwebhooktrigger) - Trigger webhook
* [updateUnifiedWorkspaceintegration](#updateunifiedworkspaceintegration) - Update workspace integration

## createUnifiedConnection

Used only to import existing customer credentials. To connect a new account, use the "Authorize or re-authorize a connection" auth URL instead. To change credentials on an existing connection, use "Update connection".

### Example Usage

<!-- UsageSnippet language="java" operationID="createUnifiedConnection" method="post" path="/unified/connection" -->
```java
package hello.world;

import java.lang.Exception;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreateUnifiedConnectionResponse;
import to.unified.unified_java_sdk.models.shared.Connection;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        Connection req = Connection.builder()
                .categories(List.of())
                .integrationType("<value>")
                .permissions(List.of())
                .build();

        CreateUnifiedConnectionResponse res = sdk.unified().createUnifiedConnection()
                .request(req)
                .call();

        if (res.connection().isPresent()) {
            System.out.println(res.connection().get());
        }
    }
}
```

### Parameters

| Parameter                                       | Type                                            | Required                                        | Description                                     |
| ----------------------------------------------- | ----------------------------------------------- | ----------------------------------------------- | ----------------------------------------------- |
| `request`                                       | [Connection](../../models/shared/Connection.md) | :heavy_check_mark:                              | The request object to use for the request.      |

### Response

**[CreateUnifiedConnectionResponse](../../models/operations/CreateUnifiedConnectionResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## createUnifiedConnectionReauth

Returns a short-lived, single-use token that lets your end-user re-authorize this existing connection in place via the "Authorize or re-authorize a connection" URL with connection_id and reauth_token.

### Example Usage

<!-- UsageSnippet language="java" operationID="createUnifiedConnectionReauth" method="post" path="/unified/connection/{id}/reauth" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreateUnifiedConnectionReauthRequest;
import to.unified.unified_java_sdk.models.operations.CreateUnifiedConnectionReauthResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        CreateUnifiedConnectionReauthRequest req = CreateUnifiedConnectionReauthRequest.builder()
                .id("<id>")
                .build();

        CreateUnifiedConnectionReauthResponse res = sdk.unified().createUnifiedConnectionReauth()
                .request(req)
                .call();

        if (res.connectionReauth().isPresent()) {
            System.out.println(res.connectionReauth().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                               | Type                                                                                                    | Required                                                                                                | Description                                                                                             |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `request`                                                                                               | [CreateUnifiedConnectionReauthRequest](../../models/operations/CreateUnifiedConnectionReauthRequest.md) | :heavy_check_mark:                                                                                      | The request object to use for the request.                                                              |

### Response

**[CreateUnifiedConnectionReauthResponse](../../models/operations/CreateUnifiedConnectionReauthResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## createUnifiedEnvironment

Create new environments

### Example Usage

<!-- UsageSnippet language="java" operationID="createUnifiedEnvironment" method="post" path="/unified/environment" -->
```java
package hello.world;

import java.lang.Exception;
import java.lang.String;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreateUnifiedEnvironmentResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        List<String> req = List.of();

        CreateUnifiedEnvironmentResponse res = sdk.unified().createUnifiedEnvironment()
                .request(req)
                .call();

        if (res.environments().isPresent()) {
            System.out.println(res.environments().get());
        }
    }
}
```

### Parameters

| Parameter                                  | Type                                       | Required                                   | Description                                |
| ------------------------------------------ | ------------------------------------------ | ------------------------------------------ | ------------------------------------------ |
| `request`                                  | [List<String>](../../models//.md)          | :heavy_check_mark:                         | The request object to use for the request. |

### Response

**[CreateUnifiedEnvironmentResponse](../../models/operations/CreateUnifiedEnvironmentResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## createUnifiedFieldmapping

Create field mappings for an integration and object

### Example Usage

<!-- UsageSnippet language="java" operationID="createUnifiedFieldmapping" method="post" path="/unified/fieldmapping" -->
```java
package hello.world;

import java.lang.Exception;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreateUnifiedFieldmappingResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        Fieldmapping req = Fieldmapping.builder()
                .integrationType("<value>")
                .mappings(List.of(
                    FieldmappingMapping.builder()
                        .name("<value>")
                        .source("<value>")
                        .build()))
                .objectType(FieldmappingObjectType.HRIS_EMPLOYEE)
                .build();

        CreateUnifiedFieldmappingResponse res = sdk.unified().createUnifiedFieldmapping()
                .request(req)
                .call();

        if (res.fieldmapping().isPresent()) {
            System.out.println(res.fieldmapping().get());
        }
    }
}
```

### Parameters

| Parameter                                           | Type                                                | Required                                            | Description                                         |
| --------------------------------------------------- | --------------------------------------------------- | --------------------------------------------------- | --------------------------------------------------- |
| `request`                                           | [Fieldmapping](../../models/shared/Fieldmapping.md) | :heavy_check_mark:                                  | The request object to use for the request.          |

### Response

**[CreateUnifiedFieldmappingResponse](../../models/operations/CreateUnifiedFieldmappingResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## createUnifiedSecretsmanager

Create secrets manager

### Example Usage

<!-- UsageSnippet language="java" operationID="createUnifiedSecretsmanager" method="post" path="/unified/secretsmanager" -->
```java
package hello.world;

import java.lang.Exception;
import java.util.Map;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreateUnifiedSecretsmanagerResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        SecretsManager req = SecretsManager.builder()
                .auth(Map.ofEntries(
                    Map.entry("key", "<value>"),
                    Map.entry("key1", "<value>")))
                .name("<value>")
                .type(SecretsManagerType.AKEYLESS)
                .build();

        CreateUnifiedSecretsmanagerResponse res = sdk.unified().createUnifiedSecretsmanager()
                .request(req)
                .call();

        if (res.secretsManager().isPresent()) {
            System.out.println(res.secretsManager().get());
        }
    }
}
```

### Parameters

| Parameter                                               | Type                                                    | Required                                                | Description                                             |
| ------------------------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------- |
| `request`                                               | [SecretsManager](../../models/shared/SecretsManager.md) | :heavy_check_mark:                                      | The request object to use for the request.              |

### Response

**[CreateUnifiedSecretsmanagerResponse](../../models/operations/CreateUnifiedSecretsmanagerResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## createUnifiedWebhook

The data payload received by your server is described at https://docs.unified.to/unified/overview. The `interval` field can be set as low as 1 minute for paid accounts, and 60 minutes for free accounts.

### Example Usage

<!-- UsageSnippet language="java" operationID="createUnifiedWebhook" method="post" path="/unified/webhook" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreateUnifiedWebhookRequest;
import to.unified.unified_java_sdk.models.operations.CreateUnifiedWebhookResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        CreateUnifiedWebhookRequest req = CreateUnifiedWebhookRequest.builder()
                .webhook(Webhook.builder()
                    .connectionId("<id>")
                    .event(WebhookEvent.CREATED)
                    .objectType(WebhookObjectType.ATS_SCORECARD)
                    .build())
                .build();

        CreateUnifiedWebhookResponse res = sdk.unified().createUnifiedWebhook()
                .request(req)
                .call();

        if (res.webhook().isPresent()) {
            System.out.println(res.webhook().get());
        }
    }
}
```

### Parameters

| Parameter                                                                             | Type                                                                                  | Required                                                                              | Description                                                                           |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `request`                                                                             | [CreateUnifiedWebhookRequest](../../models/operations/CreateUnifiedWebhookRequest.md) | :heavy_check_mark:                                                                    | The request object to use for the request.                                            |

### Response

**[CreateUnifiedWebhookResponse](../../models/operations/CreateUnifiedWebhookResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## createUnifiedWorkspaceintegration

Create workspace integration

### Example Usage

<!-- UsageSnippet language="java" operationID="createUnifiedWorkspaceintegration" method="post" path="/unified/workspaceintegration" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreateUnifiedWorkspaceintegrationResponse;
import to.unified.unified_java_sdk.models.shared.Security;
import to.unified.unified_java_sdk.models.shared.WorkspaceIntegration;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        WorkspaceIntegration req = WorkspaceIntegration.builder()
                .integrationType("<value>")
                .isActive(true)
                .build();

        CreateUnifiedWorkspaceintegrationResponse res = sdk.unified().createUnifiedWorkspaceintegration()
                .request(req)
                .call();

        if (res.workspaceIntegration().isPresent()) {
            System.out.println(res.workspaceIntegration().get());
        }
    }
}
```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `request`                                                           | [WorkspaceIntegration](../../models/shared/WorkspaceIntegration.md) | :heavy_check_mark:                                                  | The request object to use for the request.                          |

### Response

**[CreateUnifiedWorkspaceintegrationResponse](../../models/operations/CreateUnifiedWorkspaceintegrationResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getUnifiedApicall

Retrieve specific API Call by its ID

### Example Usage

<!-- UsageSnippet language="java" operationID="getUnifiedApicall" method="get" path="/unified/apicall/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetUnifiedApicallRequest;
import to.unified.unified_java_sdk.models.operations.GetUnifiedApicallResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetUnifiedApicallRequest req = GetUnifiedApicallRequest.builder()
                .id("<id>")
                .build();

        GetUnifiedApicallResponse res = sdk.unified().getUnifiedApicall()
                .request(req)
                .call();

        if (res.apiCall().isPresent()) {
            System.out.println(res.apiCall().get());
        }
    }
}
```

### Parameters

| Parameter                                                                       | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `request`                                                                       | [GetUnifiedApicallRequest](../../models/operations/GetUnifiedApicallRequest.md) | :heavy_check_mark:                                                              | The request object to use for the request.                                      |

### Response

**[GetUnifiedApicallResponse](../../models/operations/GetUnifiedApicallResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getUnifiedConnection

Retrieve connection

### Example Usage

<!-- UsageSnippet language="java" operationID="getUnifiedConnection" method="get" path="/unified/connection/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetUnifiedConnectionRequest;
import to.unified.unified_java_sdk.models.operations.GetUnifiedConnectionResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetUnifiedConnectionRequest req = GetUnifiedConnectionRequest.builder()
                .id("<id>")
                .build();

        GetUnifiedConnectionResponse res = sdk.unified().getUnifiedConnection()
                .request(req)
                .call();

        if (res.connection().isPresent()) {
            System.out.println(res.connection().get());
        }
    }
}
```

### Parameters

| Parameter                                                                             | Type                                                                                  | Required                                                                              | Description                                                                           |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `request`                                                                             | [GetUnifiedConnectionRequest](../../models/operations/GetUnifiedConnectionRequest.md) | :heavy_check_mark:                                                                    | The request object to use for the request.                                            |

### Response

**[GetUnifiedConnectionResponse](../../models/operations/GetUnifiedConnectionResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getUnifiedFieldmapping

Retrieve field mappings

### Example Usage

<!-- UsageSnippet language="java" operationID="getUnifiedFieldmapping" method="get" path="/unified/fieldmapping/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetUnifiedFieldmappingRequest;
import to.unified.unified_java_sdk.models.operations.GetUnifiedFieldmappingResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetUnifiedFieldmappingRequest req = GetUnifiedFieldmappingRequest.builder()
                .id("<id>")
                .build();

        GetUnifiedFieldmappingResponse res = sdk.unified().getUnifiedFieldmapping()
                .request(req)
                .call();

        if (res.fieldmapping().isPresent()) {
            System.out.println(res.fieldmapping().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [GetUnifiedFieldmappingRequest](../../models/operations/GetUnifiedFieldmappingRequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[GetUnifiedFieldmappingResponse](../../models/operations/GetUnifiedFieldmappingResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getUnifiedIntegrationAuth

Returns an authorization URL for the specified integration. After successful authorization, a new connection is created unless connection_id and reauth_token are provided, in which case the existing connection is updated in place.

### Example Usage

<!-- UsageSnippet language="java" operationID="getUnifiedIntegrationAuth" method="get" path="/unified/integration/auth/{workspace_id}/{integration_type}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetUnifiedIntegrationAuthRequest;
import to.unified.unified_java_sdk.models.operations.GetUnifiedIntegrationAuthResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetUnifiedIntegrationAuthRequest req = GetUnifiedIntegrationAuthRequest.builder()
                .integrationType("<value>")
                .workspaceId("<id>")
                .build();

        GetUnifiedIntegrationAuthResponse res = sdk.unified().getUnifiedIntegrationAuth()
                .request(req)
                .call();

        if (res.res().isPresent()) {
            System.out.println(res.res().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                       | Type                                                                                            | Required                                                                                        | Description                                                                                     |
| ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `request`                                                                                       | [GetUnifiedIntegrationAuthRequest](../../models/operations/GetUnifiedIntegrationAuthRequest.md) | :heavy_check_mark:                                                                              | The request object to use for the request.                                                      |

### Response

**[GetUnifiedIntegrationAuthResponse](../../models/operations/GetUnifiedIntegrationAuthResponse.md)**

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

        GetUnifiedIssueResponse res = sdk.unified().getUnifiedIssue()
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

## getUnifiedPerson

Retrieve a person by ID

### Example Usage

<!-- UsageSnippet language="java" operationID="getUnifiedPerson" method="get" path="/unified/person/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetUnifiedPersonRequest;
import to.unified.unified_java_sdk.models.operations.GetUnifiedPersonResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetUnifiedPersonRequest req = GetUnifiedPersonRequest.builder()
                .id("<id>")
                .build();

        GetUnifiedPersonResponse res = sdk.unified().getUnifiedPerson()
                .request(req)
                .call();

        if (res.person().isPresent()) {
            System.out.println(res.person().get());
        }
    }
}
```

### Parameters

| Parameter                                                                     | Type                                                                          | Required                                                                      | Description                                                                   |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `request`                                                                     | [GetUnifiedPersonRequest](../../models/operations/GetUnifiedPersonRequest.md) | :heavy_check_mark:                                                            | The request object to use for the request.                                    |

### Response

**[GetUnifiedPersonResponse](../../models/operations/GetUnifiedPersonResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getUnifiedSecretsmanager

Retrieve secrets manager

### Example Usage

<!-- UsageSnippet language="java" operationID="getUnifiedSecretsmanager" method="get" path="/unified/secretsmanager/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetUnifiedSecretsmanagerRequest;
import to.unified.unified_java_sdk.models.operations.GetUnifiedSecretsmanagerResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetUnifiedSecretsmanagerRequest req = GetUnifiedSecretsmanagerRequest.builder()
                .id("<id>")
                .build();

        GetUnifiedSecretsmanagerResponse res = sdk.unified().getUnifiedSecretsmanager()
                .request(req)
                .call();

        if (res.secretsManager().isPresent()) {
            System.out.println(res.secretsManager().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                     | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `request`                                                                                     | [GetUnifiedSecretsmanagerRequest](../../models/operations/GetUnifiedSecretsmanagerRequest.md) | :heavy_check_mark:                                                                            | The request object to use for the request.                                                    |

### Response

**[GetUnifiedSecretsmanagerResponse](../../models/operations/GetUnifiedSecretsmanagerResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getUnifiedWebhook

Retrieve webhook by its ID

### Example Usage

<!-- UsageSnippet language="java" operationID="getUnifiedWebhook" method="get" path="/unified/webhook/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetUnifiedWebhookRequest;
import to.unified.unified_java_sdk.models.operations.GetUnifiedWebhookResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetUnifiedWebhookRequest req = GetUnifiedWebhookRequest.builder()
                .id("<id>")
                .build();

        GetUnifiedWebhookResponse res = sdk.unified().getUnifiedWebhook()
                .request(req)
                .call();

        if (res.webhook().isPresent()) {
            System.out.println(res.webhook().get());
        }
    }
}
```

### Parameters

| Parameter                                                                       | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `request`                                                                       | [GetUnifiedWebhookRequest](../../models/operations/GetUnifiedWebhookRequest.md) | :heavy_check_mark:                                                              | The request object to use for the request.                                      |

### Response

**[GetUnifiedWebhookResponse](../../models/operations/GetUnifiedWebhookResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getUnifiedWorkspaceintegration

Retrieve workspace integration

### Example Usage

<!-- UsageSnippet language="java" operationID="getUnifiedWorkspaceintegration" method="get" path="/unified/workspaceintegration/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetUnifiedWorkspaceintegrationRequest;
import to.unified.unified_java_sdk.models.operations.GetUnifiedWorkspaceintegrationResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetUnifiedWorkspaceintegrationRequest req = GetUnifiedWorkspaceintegrationRequest.builder()
                .id("<id>")
                .build();

        GetUnifiedWorkspaceintegrationResponse res = sdk.unified().getUnifiedWorkspaceintegration()
                .request(req)
                .call();

        if (res.workspaceIntegration().isPresent()) {
            System.out.println(res.workspaceIntegration().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                                 | Type                                                                                                      | Required                                                                                                  | Description                                                                                               |
| --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                 | [GetUnifiedWorkspaceintegrationRequest](../../models/operations/GetUnifiedWorkspaceintegrationRequest.md) | :heavy_check_mark:                                                                                        | The request object to use for the request.                                                                |

### Response

**[GetUnifiedWorkspaceintegrationResponse](../../models/operations/GetUnifiedWorkspaceintegrationResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listUnifiedApicalls

Returns API Calls

### Example Usage

<!-- UsageSnippet language="java" operationID="listUnifiedApicalls" method="get" path="/unified/apicall" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListUnifiedApicallsResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListUnifiedApicallsResponse res = sdk.unified().listUnifiedApicalls()
                .call();

        if (res.apiCalls().isPresent()) {
            System.out.println(res.apiCalls().get());
        }
    }
}
```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `request`                                                                           | [ListUnifiedApicallsRequest](../../models/operations/ListUnifiedApicallsRequest.md) | :heavy_check_mark:                                                                  | The request object to use for the request.                                          |

### Response

**[ListUnifiedApicallsResponse](../../models/operations/ListUnifiedApicallsResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listUnifiedApicallusages

Counts the API calls of your workspace (billable, non-billable and total) between two dates, grouped by environment, by day or by both, for one environment or for every environment the API key can access. Use it to see, or bill for, the usage of each environment. Dates are counted as whole UTC days, and the response shows the days used (gte and lte). The range is limited to 92 days.

### Example Usage

<!-- UsageSnippet language="java" operationID="listUnifiedApicallusages" method="get" path="/unified/apicallusage" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListUnifiedApicallusagesRequest;
import to.unified.unified_java_sdk.models.operations.ListUnifiedApicallusagesResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListUnifiedApicallusagesRequest req = ListUnifiedApicallusagesRequest.builder()
                .gte("<value>")
                .lte("<value>")
                .build();

        ListUnifiedApicallusagesResponse res = sdk.unified().listUnifiedApicallusages()
                .request(req)
                .call();

        if (res.apiCallUsage().isPresent()) {
            System.out.println(res.apiCallUsage().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                     | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `request`                                                                                     | [ListUnifiedApicallusagesRequest](../../models/operations/ListUnifiedApicallusagesRequest.md) | :heavy_check_mark:                                                                            | The request object to use for the request.                                                    |

### Response

**[ListUnifiedApicallusagesResponse](../../models/operations/ListUnifiedApicallusagesResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listUnifiedConnections

List all connections

### Example Usage

<!-- UsageSnippet language="java" operationID="listUnifiedConnections" method="get" path="/unified/connection" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListUnifiedConnectionsResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListUnifiedConnectionsResponse res = sdk.unified().listUnifiedConnections()
                .call();

        if (res.connections().isPresent()) {
            System.out.println(res.connections().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [ListUnifiedConnectionsRequest](../../models/operations/ListUnifiedConnectionsRequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[ListUnifiedConnectionsResponse](../../models/operations/ListUnifiedConnectionsResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listUnifiedEnvironments

Returns all environments

### Example Usage

<!-- UsageSnippet language="java" operationID="listUnifiedEnvironments" method="get" path="/unified/environment" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListUnifiedEnvironmentsResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListUnifiedEnvironmentsResponse res = sdk.unified().listUnifiedEnvironments()
                .call();

        if (res.environments().isPresent()) {
            System.out.println(res.environments().get());
        }
    }
}
```

### Response

**[ListUnifiedEnvironmentsResponse](../../models/operations/ListUnifiedEnvironmentsResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listUnifiedFieldmappings

List field mappings

### Example Usage

<!-- UsageSnippet language="java" operationID="listUnifiedFieldmappings" method="get" path="/unified/fieldmapping" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListUnifiedFieldmappingsResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListUnifiedFieldmappingsResponse res = sdk.unified().listUnifiedFieldmappings()
                .call();

        if (res.fieldmappings().isPresent()) {
            System.out.println(res.fieldmappings().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                     | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `request`                                                                                     | [ListUnifiedFieldmappingsRequest](../../models/operations/ListUnifiedFieldmappingsRequest.md) | :heavy_check_mark:                                                                            | The request object to use for the request.                                                    |

### Response

**[ListUnifiedFieldmappingsResponse](../../models/operations/ListUnifiedFieldmappingsResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listUnifiedIntegrationWorkspaces

No authentication required as this is to be used by front-end interface

### Example Usage

<!-- UsageSnippet language="java" operationID="listUnifiedIntegrationWorkspaces" method="get" path="/unified/integration/workspace/{workspace_id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListUnifiedIntegrationWorkspacesRequest;
import to.unified.unified_java_sdk.models.operations.ListUnifiedIntegrationWorkspacesResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListUnifiedIntegrationWorkspacesRequest req = ListUnifiedIntegrationWorkspacesRequest.builder()
                .workspaceId("<id>")
                .build();

        ListUnifiedIntegrationWorkspacesResponse res = sdk.unified().listUnifiedIntegrationWorkspaces()
                .request(req)
                .call();

        if (res.integrations().isPresent()) {
            System.out.println(res.integrations().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                                     | Type                                                                                                          | Required                                                                                                      | Description                                                                                                   |
| ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                     | [ListUnifiedIntegrationWorkspacesRequest](../../models/operations/ListUnifiedIntegrationWorkspacesRequest.md) | :heavy_check_mark:                                                                                            | The request object to use for the request.                                                                    |

### Response

**[ListUnifiedIntegrationWorkspacesResponse](../../models/operations/ListUnifiedIntegrationWorkspacesResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listUnifiedIntegrations

Returns all integrations

### Example Usage

<!-- UsageSnippet language="java" operationID="listUnifiedIntegrations" method="get" path="/unified/integration" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListUnifiedIntegrationsResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListUnifiedIntegrationsResponse res = sdk.unified().listUnifiedIntegrations()
                .call();

        if (res.integrations().isPresent()) {
            System.out.println(res.integrations().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                   | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `request`                                                                                   | [ListUnifiedIntegrationsRequest](../../models/operations/ListUnifiedIntegrationsRequest.md) | :heavy_check_mark:                                                                          | The request object to use for the request.                                                  |

### Response

**[ListUnifiedIntegrationsResponse](../../models/operations/ListUnifiedIntegrationsResponse.md)**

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

        ListUnifiedIssuesResponse res = sdk.unified().listUnifiedIssues()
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

## listUnifiedNotifications

List event notifications

### Example Usage

<!-- UsageSnippet language="java" operationID="listUnifiedNotifications" method="get" path="/unified/notification" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListUnifiedNotificationsResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListUnifiedNotificationsResponse res = sdk.unified().listUnifiedNotifications()
                .call();

        if (res.notifications().isPresent()) {
            System.out.println(res.notifications().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                     | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `request`                                                                                     | [ListUnifiedNotificationsRequest](../../models/operations/ListUnifiedNotificationsRequest.md) | :heavy_check_mark:                                                                            | The request object to use for the request.                                                    |

### Response

**[ListUnifiedNotificationsResponse](../../models/operations/ListUnifiedNotificationsResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listUnifiedPeople

Search for persons by email addresses

### Example Usage

<!-- UsageSnippet language="java" operationID="listUnifiedPeople" method="get" path="/unified/person" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListUnifiedPeopleRequest;
import to.unified.unified_java_sdk.models.operations.ListUnifiedPeopleResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListUnifiedPeopleRequest req = ListUnifiedPeopleRequest.builder()
                .query("<value>")
                .build();

        ListUnifiedPeopleResponse res = sdk.unified().listUnifiedPeople()
                .request(req)
                .call();

        if (res.people().isPresent()) {
            System.out.println(res.people().get());
        }
    }
}
```

### Parameters

| Parameter                                                                       | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `request`                                                                       | [ListUnifiedPeopleRequest](../../models/operations/ListUnifiedPeopleRequest.md) | :heavy_check_mark:                                                              | The request object to use for the request.                                      |

### Response

**[ListUnifiedPeopleResponse](../../models/operations/ListUnifiedPeopleResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listUnifiedSecretsmanagerInstructions

List secrets manager setup instructions

### Example Usage

<!-- UsageSnippet language="java" operationID="listUnifiedSecretsmanagerInstructions" method="get" path="/unified/secretsmanager/instructions" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListUnifiedSecretsmanagerInstructionsResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListUnifiedSecretsmanagerInstructionsResponse res = sdk.unified().listUnifiedSecretsmanagerInstructions()
                .call();

        if (res.secretsManagerInstructionsList().isPresent()) {
            System.out.println(res.secretsManagerInstructionsList().get());
        }
    }
}
```

### Response

**[ListUnifiedSecretsmanagerInstructionsResponse](../../models/operations/ListUnifiedSecretsmanagerInstructionsResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listUnifiedSecretsmanagerSecrets

List secrets in a secrets manager

### Example Usage

<!-- UsageSnippet language="java" operationID="listUnifiedSecretsmanagerSecrets" method="get" path="/unified/secretsmanager/secrets" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListUnifiedSecretsmanagerSecretsRequest;
import to.unified.unified_java_sdk.models.operations.ListUnifiedSecretsmanagerSecretsResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListUnifiedSecretsmanagerSecretsRequest req = ListUnifiedSecretsmanagerSecretsRequest.builder()
                .secretsmanagerId("<id>")
                .build();

        ListUnifiedSecretsmanagerSecretsResponse res = sdk.unified().listUnifiedSecretsmanagerSecrets()
                .request(req)
                .call();

        if (res.secretsManagerSecrets().isPresent()) {
            System.out.println(res.secretsManagerSecrets().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                                     | Type                                                                                                          | Required                                                                                                      | Description                                                                                                   |
| ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                     | [ListUnifiedSecretsmanagerSecretsRequest](../../models/operations/ListUnifiedSecretsmanagerSecretsRequest.md) | :heavy_check_mark:                                                                                            | The request object to use for the request.                                                                    |

### Response

**[ListUnifiedSecretsmanagerSecretsResponse](../../models/operations/ListUnifiedSecretsmanagerSecretsResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listUnifiedSecretsmanagers

List secrets managers

### Example Usage

<!-- UsageSnippet language="java" operationID="listUnifiedSecretsmanagers" method="get" path="/unified/secretsmanager" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListUnifiedSecretsmanagersResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListUnifiedSecretsmanagersResponse res = sdk.unified().listUnifiedSecretsmanagers()
                .call();

        if (res.secretsManagers().isPresent()) {
            System.out.println(res.secretsManagers().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                         | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `request`                                                                                         | [ListUnifiedSecretsmanagersRequest](../../models/operations/ListUnifiedSecretsmanagersRequest.md) | :heavy_check_mark:                                                                                | The request object to use for the request.                                                        |

### Response

**[ListUnifiedSecretsmanagersResponse](../../models/operations/ListUnifiedSecretsmanagersResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listUnifiedWebhooks

Returns all registered webhooks

### Example Usage

<!-- UsageSnippet language="java" operationID="listUnifiedWebhooks" method="get" path="/unified/webhook" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListUnifiedWebhooksResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListUnifiedWebhooksResponse res = sdk.unified().listUnifiedWebhooks()
                .call();

        if (res.webhooks().isPresent()) {
            System.out.println(res.webhooks().get());
        }
    }
}
```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `request`                                                                           | [ListUnifiedWebhooksRequest](../../models/operations/ListUnifiedWebhooksRequest.md) | :heavy_check_mark:                                                                  | The request object to use for the request.                                          |

### Response

**[ListUnifiedWebhooksResponse](../../models/operations/ListUnifiedWebhooksResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listUnifiedWorkspaceintegrations

List workspace integrations

### Example Usage

<!-- UsageSnippet language="java" operationID="listUnifiedWorkspaceintegrations" method="get" path="/unified/workspaceintegration" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListUnifiedWorkspaceintegrationsResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListUnifiedWorkspaceintegrationsResponse res = sdk.unified().listUnifiedWorkspaceintegrations()
                .call();

        if (res.workspaceIntegrations().isPresent()) {
            System.out.println(res.workspaceIntegrations().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                                     | Type                                                                                                          | Required                                                                                                      | Description                                                                                                   |
| ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                     | [ListUnifiedWorkspaceintegrationsRequest](../../models/operations/ListUnifiedWorkspaceintegrationsRequest.md) | :heavy_check_mark:                                                                                            | The request object to use for the request.                                                                    |

### Response

**[ListUnifiedWorkspaceintegrationsResponse](../../models/operations/ListUnifiedWorkspaceintegrationsResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## patchUnifiedConnection

Update connection

### Example Usage

<!-- UsageSnippet language="java" operationID="patchUnifiedConnection" method="patch" path="/unified/connection/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.PatchUnifiedConnectionRequest;
import to.unified.unified_java_sdk.models.operations.PatchUnifiedConnectionResponse;
import to.unified.unified_java_sdk.models.shared.Connection;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        PatchUnifiedConnectionRequest req = PatchUnifiedConnectionRequest.builder()
                .connection(Connection.builder()
                    .categories(List.of())
                    .integrationType("<value>")
                    .permissions(List.of())
                    .build())
                .id("<id>")
                .build();

        PatchUnifiedConnectionResponse res = sdk.unified().patchUnifiedConnection()
                .request(req)
                .call();

        if (res.connection().isPresent()) {
            System.out.println(res.connection().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [PatchUnifiedConnectionRequest](../../models/operations/PatchUnifiedConnectionRequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[PatchUnifiedConnectionResponse](../../models/operations/PatchUnifiedConnectionResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## patchUnifiedFieldmapping

Update field mappings

### Example Usage

<!-- UsageSnippet language="java" operationID="patchUnifiedFieldmapping" method="patch" path="/unified/fieldmapping/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.PatchUnifiedFieldmappingRequest;
import to.unified.unified_java_sdk.models.operations.PatchUnifiedFieldmappingResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        PatchUnifiedFieldmappingRequest req = PatchUnifiedFieldmappingRequest.builder()
                .fieldmapping(Fieldmapping.builder()
                    .integrationType("<value>")
                    .mappings(List.of())
                    .objectType(FieldmappingObjectType.FORMS_FORM)
                    .build())
                .id("<id>")
                .build();

        PatchUnifiedFieldmappingResponse res = sdk.unified().patchUnifiedFieldmapping()
                .request(req)
                .call();

        if (res.fieldmapping().isPresent()) {
            System.out.println(res.fieldmapping().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                     | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `request`                                                                                     | [PatchUnifiedFieldmappingRequest](../../models/operations/PatchUnifiedFieldmappingRequest.md) | :heavy_check_mark:                                                                            | The request object to use for the request.                                                    |

### Response

**[PatchUnifiedFieldmappingResponse](../../models/operations/PatchUnifiedFieldmappingResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## patchUnifiedSecretsmanager

Update secrets manager

### Example Usage

<!-- UsageSnippet language="java" operationID="patchUnifiedSecretsmanager" method="patch" path="/unified/secretsmanager/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import java.util.Map;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.PatchUnifiedSecretsmanagerRequest;
import to.unified.unified_java_sdk.models.operations.PatchUnifiedSecretsmanagerResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        PatchUnifiedSecretsmanagerRequest req = PatchUnifiedSecretsmanagerRequest.builder()
                .secretsManager(SecretsManager.builder()
                    .auth(Map.ofEntries(
                        Map.entry("key", "<value>"),
                        Map.entry("key1", "<value>")))
                    .name("<value>")
                    .type(SecretsManagerType.AKEYLESS)
                    .build())
                .id("<id>")
                .build();

        PatchUnifiedSecretsmanagerResponse res = sdk.unified().patchUnifiedSecretsmanager()
                .request(req)
                .call();

        if (res.secretsManager().isPresent()) {
            System.out.println(res.secretsManager().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                         | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `request`                                                                                         | [PatchUnifiedSecretsmanagerRequest](../../models/operations/PatchUnifiedSecretsmanagerRequest.md) | :heavy_check_mark:                                                                                | The request object to use for the request.                                                        |

### Response

**[PatchUnifiedSecretsmanagerResponse](../../models/operations/PatchUnifiedSecretsmanagerResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## patchUnifiedWebhook

Update webhook subscription

### Example Usage

<!-- UsageSnippet language="java" operationID="patchUnifiedWebhook" method="patch" path="/unified/webhook/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.PatchUnifiedWebhookRequest;
import to.unified.unified_java_sdk.models.operations.PatchUnifiedWebhookResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        PatchUnifiedWebhookRequest req = PatchUnifiedWebhookRequest.builder()
                .webhook(Webhook.builder()
                    .connectionId("<id>")
                    .event(WebhookEvent.UPDATED)
                    .objectType(WebhookObjectType.TICKETING_TICKET)
                    .build())
                .id("<id>")
                .build();

        PatchUnifiedWebhookResponse res = sdk.unified().patchUnifiedWebhook()
                .request(req)
                .call();

        if (res.webhook().isPresent()) {
            System.out.println(res.webhook().get());
        }
    }
}
```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `request`                                                                           | [PatchUnifiedWebhookRequest](../../models/operations/PatchUnifiedWebhookRequest.md) | :heavy_check_mark:                                                                  | The request object to use for the request.                                          |

### Response

**[PatchUnifiedWebhookResponse](../../models/operations/PatchUnifiedWebhookResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## patchUnifiedWebhookResume

Sets is_healthy back to true and restarts the webhook. Fix the cause first (hook_url, connection auth); the connection must be healthy. Virtual: continues from where it stopped. A webhook that went unhealthy mid-initial-sync before resume was available restarts its initial sync, so deleting and recreating it is safer. Native: re-subscribes if the provider subscription is missing or expired. Events received while the webhook was unhealthy are not re-sent. Webhook sync (beta): continues from the stored sync token. Page cursors are not stored yet, so a resume can re-send some records. Virtual and initial-sync webhooks that have been unhealthy for more than 7 days cannot be resumed, because resuming would re-send every change since then; delete and recreate them instead. MCP Events subscriptions cannot be resumed; they are managed by their MCP client.

### Example Usage

<!-- UsageSnippet language="java" operationID="patchUnifiedWebhookResume" method="patch" path="/unified/webhook/{id}/resume" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.PatchUnifiedWebhookResumeRequest;
import to.unified.unified_java_sdk.models.operations.PatchUnifiedWebhookResumeResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        PatchUnifiedWebhookResumeRequest req = PatchUnifiedWebhookResumeRequest.builder()
                .id("<id>")
                .build();

        PatchUnifiedWebhookResumeResponse res = sdk.unified().patchUnifiedWebhookResume()
                .request(req)
                .call();

        if (res.webhook().isPresent()) {
            System.out.println(res.webhook().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                       | Type                                                                                            | Required                                                                                        | Description                                                                                     |
| ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `request`                                                                                       | [PatchUnifiedWebhookResumeRequest](../../models/operations/PatchUnifiedWebhookResumeRequest.md) | :heavy_check_mark:                                                                              | The request object to use for the request.                                                      |

### Response

**[PatchUnifiedWebhookResumeResponse](../../models/operations/PatchUnifiedWebhookResumeResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## patchUnifiedWebhookTrigger

Trigger webhook

### Example Usage

<!-- UsageSnippet language="java" operationID="patchUnifiedWebhookTrigger" method="patch" path="/unified/webhook/{id}/trigger" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.PatchUnifiedWebhookTriggerRequest;
import to.unified.unified_java_sdk.models.operations.PatchUnifiedWebhookTriggerResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        PatchUnifiedWebhookTriggerRequest req = PatchUnifiedWebhookTriggerRequest.builder()
                .id("<id>")
                .build();

        PatchUnifiedWebhookTriggerResponse res = sdk.unified().patchUnifiedWebhookTrigger()
                .request(req)
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                                         | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `request`                                                                                         | [PatchUnifiedWebhookTriggerRequest](../../models/operations/PatchUnifiedWebhookTriggerRequest.md) | :heavy_check_mark:                                                                                | The request object to use for the request.                                                        |

### Response

**[PatchUnifiedWebhookTriggerResponse](../../models/operations/PatchUnifiedWebhookTriggerResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## patchUnifiedWorkspaceintegration

Update workspace integration

### Example Usage

<!-- UsageSnippet language="java" operationID="patchUnifiedWorkspaceintegration" method="patch" path="/unified/workspaceintegration/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.PatchUnifiedWorkspaceintegrationRequest;
import to.unified.unified_java_sdk.models.operations.PatchUnifiedWorkspaceintegrationResponse;
import to.unified.unified_java_sdk.models.shared.Security;
import to.unified.unified_java_sdk.models.shared.WorkspaceIntegrationPatch;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        PatchUnifiedWorkspaceintegrationRequest req = PatchUnifiedWorkspaceintegrationRequest.builder()
                .workspaceIntegrationPatch(WorkspaceIntegrationPatch.builder()
                    .build())
                .id("<id>")
                .build();

        PatchUnifiedWorkspaceintegrationResponse res = sdk.unified().patchUnifiedWorkspaceintegration()
                .request(req)
                .call();

        if (res.workspaceIntegration().isPresent()) {
            System.out.println(res.workspaceIntegration().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                                     | Type                                                                                                          | Required                                                                                                      | Description                                                                                                   |
| ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                     | [PatchUnifiedWorkspaceintegrationRequest](../../models/operations/PatchUnifiedWorkspaceintegrationRequest.md) | :heavy_check_mark:                                                                                            | The request object to use for the request.                                                                    |

### Response

**[PatchUnifiedWorkspaceintegrationResponse](../../models/operations/PatchUnifiedWorkspaceintegrationResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## removeUnifiedConnection

Remove connection

### Example Usage

<!-- UsageSnippet language="java" operationID="removeUnifiedConnection" method="delete" path="/unified/connection/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.RemoveUnifiedConnectionRequest;
import to.unified.unified_java_sdk.models.operations.RemoveUnifiedConnectionResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        RemoveUnifiedConnectionRequest req = RemoveUnifiedConnectionRequest.builder()
                .id("<id>")
                .build();

        RemoveUnifiedConnectionResponse res = sdk.unified().removeUnifiedConnection()
                .request(req)
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                                   | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `request`                                                                                   | [RemoveUnifiedConnectionRequest](../../models/operations/RemoveUnifiedConnectionRequest.md) | :heavy_check_mark:                                                                          | The request object to use for the request.                                                  |

### Response

**[RemoveUnifiedConnectionResponse](../../models/operations/RemoveUnifiedConnectionResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## removeUnifiedEnvironment

Remove an environment

### Example Usage

<!-- UsageSnippet language="java" operationID="removeUnifiedEnvironment" method="delete" path="/unified/environment/{env}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.RemoveUnifiedEnvironmentRequest;
import to.unified.unified_java_sdk.models.operations.RemoveUnifiedEnvironmentResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        RemoveUnifiedEnvironmentRequest req = RemoveUnifiedEnvironmentRequest.builder()
                .env("<value>")
                .build();

        RemoveUnifiedEnvironmentResponse res = sdk.unified().removeUnifiedEnvironment()
                .request(req)
                .call();

        if (res.environments().isPresent()) {
            System.out.println(res.environments().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                     | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `request`                                                                                     | [RemoveUnifiedEnvironmentRequest](../../models/operations/RemoveUnifiedEnvironmentRequest.md) | :heavy_check_mark:                                                                            | The request object to use for the request.                                                    |

### Response

**[RemoveUnifiedEnvironmentResponse](../../models/operations/RemoveUnifiedEnvironmentResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## removeUnifiedFieldmapping

Remove field mappings

### Example Usage

<!-- UsageSnippet language="java" operationID="removeUnifiedFieldmapping" method="delete" path="/unified/fieldmapping/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.RemoveUnifiedFieldmappingRequest;
import to.unified.unified_java_sdk.models.operations.RemoveUnifiedFieldmappingResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        RemoveUnifiedFieldmappingRequest req = RemoveUnifiedFieldmappingRequest.builder()
                .id("<id>")
                .build();

        RemoveUnifiedFieldmappingResponse res = sdk.unified().removeUnifiedFieldmapping()
                .request(req)
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                                       | Type                                                                                            | Required                                                                                        | Description                                                                                     |
| ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `request`                                                                                       | [RemoveUnifiedFieldmappingRequest](../../models/operations/RemoveUnifiedFieldmappingRequest.md) | :heavy_check_mark:                                                                              | The request object to use for the request.                                                      |

### Response

**[RemoveUnifiedFieldmappingResponse](../../models/operations/RemoveUnifiedFieldmappingResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## removeUnifiedPerson

Erase email addresses from the unified persons

### Example Usage

<!-- UsageSnippet language="java" operationID="removeUnifiedPerson" method="delete" path="/unified/person" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.RemoveUnifiedPersonRequest;
import to.unified.unified_java_sdk.models.operations.RemoveUnifiedPersonResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        RemoveUnifiedPersonRequest req = RemoveUnifiedPersonRequest.builder()
                .query("<value>")
                .build();

        RemoveUnifiedPersonResponse res = sdk.unified().removeUnifiedPerson()
                .request(req)
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `request`                                                                           | [RemoveUnifiedPersonRequest](../../models/operations/RemoveUnifiedPersonRequest.md) | :heavy_check_mark:                                                                  | The request object to use for the request.                                          |

### Response

**[RemoveUnifiedPersonResponse](../../models/operations/RemoveUnifiedPersonResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## removeUnifiedSecretsmanager

Remove secrets manager

### Example Usage

<!-- UsageSnippet language="java" operationID="removeUnifiedSecretsmanager" method="delete" path="/unified/secretsmanager/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.RemoveUnifiedSecretsmanagerRequest;
import to.unified.unified_java_sdk.models.operations.RemoveUnifiedSecretsmanagerResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        RemoveUnifiedSecretsmanagerRequest req = RemoveUnifiedSecretsmanagerRequest.builder()
                .id("<id>")
                .build();

        RemoveUnifiedSecretsmanagerResponse res = sdk.unified().removeUnifiedSecretsmanager()
                .request(req)
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                                           | Type                                                                                                | Required                                                                                            | Description                                                                                         |
| --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `request`                                                                                           | [RemoveUnifiedSecretsmanagerRequest](../../models/operations/RemoveUnifiedSecretsmanagerRequest.md) | :heavy_check_mark:                                                                                  | The request object to use for the request.                                                          |

### Response

**[RemoveUnifiedSecretsmanagerResponse](../../models/operations/RemoveUnifiedSecretsmanagerResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## removeUnifiedWebhook

Remove webhook subscription

### Example Usage

<!-- UsageSnippet language="java" operationID="removeUnifiedWebhook" method="delete" path="/unified/webhook/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.RemoveUnifiedWebhookRequest;
import to.unified.unified_java_sdk.models.operations.RemoveUnifiedWebhookResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        RemoveUnifiedWebhookRequest req = RemoveUnifiedWebhookRequest.builder()
                .id("<id>")
                .build();

        RemoveUnifiedWebhookResponse res = sdk.unified().removeUnifiedWebhook()
                .request(req)
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                             | Type                                                                                  | Required                                                                              | Description                                                                           |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `request`                                                                             | [RemoveUnifiedWebhookRequest](../../models/operations/RemoveUnifiedWebhookRequest.md) | :heavy_check_mark:                                                                    | The request object to use for the request.                                            |

### Response

**[RemoveUnifiedWebhookResponse](../../models/operations/RemoveUnifiedWebhookResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## removeUnifiedWorkspaceintegration

Remove workspace integration

### Example Usage

<!-- UsageSnippet language="java" operationID="removeUnifiedWorkspaceintegration" method="delete" path="/unified/workspaceintegration/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.RemoveUnifiedWorkspaceintegrationRequest;
import to.unified.unified_java_sdk.models.operations.RemoveUnifiedWorkspaceintegrationResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        RemoveUnifiedWorkspaceintegrationRequest req = RemoveUnifiedWorkspaceintegrationRequest.builder()
                .id("<id>")
                .build();

        RemoveUnifiedWorkspaceintegrationResponse res = sdk.unified().removeUnifiedWorkspaceintegration()
                .request(req)
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                       | Type                                                                                                            | Required                                                                                                        | Description                                                                                                     |
| --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                       | [RemoveUnifiedWorkspaceintegrationRequest](../../models/operations/RemoveUnifiedWorkspaceintegrationRequest.md) | :heavy_check_mark:                                                                                              | The request object to use for the request.                                                                      |

### Response

**[RemoveUnifiedWorkspaceintegrationResponse](../../models/operations/RemoveUnifiedWorkspaceintegrationResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## updateUnifiedConnection

Update connection

### Example Usage

<!-- UsageSnippet language="java" operationID="updateUnifiedConnection" method="put" path="/unified/connection/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.UpdateUnifiedConnectionRequest;
import to.unified.unified_java_sdk.models.operations.UpdateUnifiedConnectionResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        UpdateUnifiedConnectionRequest req = UpdateUnifiedConnectionRequest.builder()
                .connection(Connection.builder()
                    .categories(List.of())
                    .integrationType("<value>")
                    .permissions(List.of(
                        PropertyConnectionPermissions.COMMERCE_REVIEW_WRITE))
                    .build())
                .id("<id>")
                .build();

        UpdateUnifiedConnectionResponse res = sdk.unified().updateUnifiedConnection()
                .request(req)
                .call();

        if (res.connection().isPresent()) {
            System.out.println(res.connection().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                   | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `request`                                                                                   | [UpdateUnifiedConnectionRequest](../../models/operations/UpdateUnifiedConnectionRequest.md) | :heavy_check_mark:                                                                          | The request object to use for the request.                                                  |

### Response

**[UpdateUnifiedConnectionResponse](../../models/operations/UpdateUnifiedConnectionResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## updateUnifiedFieldmapping

Update field mappings

### Example Usage

<!-- UsageSnippet language="java" operationID="updateUnifiedFieldmapping" method="put" path="/unified/fieldmapping/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.UpdateUnifiedFieldmappingRequest;
import to.unified.unified_java_sdk.models.operations.UpdateUnifiedFieldmappingResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        UpdateUnifiedFieldmappingRequest req = UpdateUnifiedFieldmappingRequest.builder()
                .fieldmapping(Fieldmapping.builder()
                    .integrationType("<value>")
                    .mappings(List.of())
                    .objectType(FieldmappingObjectType.GENAI_EMBEDDING)
                    .build())
                .id("<id>")
                .build();

        UpdateUnifiedFieldmappingResponse res = sdk.unified().updateUnifiedFieldmapping()
                .request(req)
                .call();

        if (res.fieldmapping().isPresent()) {
            System.out.println(res.fieldmapping().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                       | Type                                                                                            | Required                                                                                        | Description                                                                                     |
| ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `request`                                                                                       | [UpdateUnifiedFieldmappingRequest](../../models/operations/UpdateUnifiedFieldmappingRequest.md) | :heavy_check_mark:                                                                              | The request object to use for the request.                                                      |

### Response

**[UpdateUnifiedFieldmappingResponse](../../models/operations/UpdateUnifiedFieldmappingResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## updateUnifiedSecretsmanager

Update secrets manager

### Example Usage

<!-- UsageSnippet language="java" operationID="updateUnifiedSecretsmanager" method="put" path="/unified/secretsmanager/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import java.util.Map;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.UpdateUnifiedSecretsmanagerRequest;
import to.unified.unified_java_sdk.models.operations.UpdateUnifiedSecretsmanagerResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        UpdateUnifiedSecretsmanagerRequest req = UpdateUnifiedSecretsmanagerRequest.builder()
                .secretsManager(SecretsManager.builder()
                    .auth(Map.ofEntries(
                        Map.entry("key", "<value>")))
                    .name("<value>")
                    .type(SecretsManagerType.ALIBABACLOUD)
                    .build())
                .id("<id>")
                .build();

        UpdateUnifiedSecretsmanagerResponse res = sdk.unified().updateUnifiedSecretsmanager()
                .request(req)
                .call();

        if (res.secretsManager().isPresent()) {
            System.out.println(res.secretsManager().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                           | Type                                                                                                | Required                                                                                            | Description                                                                                         |
| --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `request`                                                                                           | [UpdateUnifiedSecretsmanagerRequest](../../models/operations/UpdateUnifiedSecretsmanagerRequest.md) | :heavy_check_mark:                                                                                  | The request object to use for the request.                                                          |

### Response

**[UpdateUnifiedSecretsmanagerResponse](../../models/operations/UpdateUnifiedSecretsmanagerResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## updateUnifiedWebhook

Update webhook subscription

### Example Usage

<!-- UsageSnippet language="java" operationID="updateUnifiedWebhook" method="put" path="/unified/webhook/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.UpdateUnifiedWebhookRequest;
import to.unified.unified_java_sdk.models.operations.UpdateUnifiedWebhookResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        UpdateUnifiedWebhookRequest req = UpdateUnifiedWebhookRequest.builder()
                .webhook(Webhook.builder()
                    .connectionId("<id>")
                    .event(WebhookEvent.DELETED)
                    .objectType(WebhookObjectType.MESSAGING_CHANNEL)
                    .build())
                .id("<id>")
                .build();

        UpdateUnifiedWebhookResponse res = sdk.unified().updateUnifiedWebhook()
                .request(req)
                .call();

        if (res.webhook().isPresent()) {
            System.out.println(res.webhook().get());
        }
    }
}
```

### Parameters

| Parameter                                                                             | Type                                                                                  | Required                                                                              | Description                                                                           |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `request`                                                                             | [UpdateUnifiedWebhookRequest](../../models/operations/UpdateUnifiedWebhookRequest.md) | :heavy_check_mark:                                                                    | The request object to use for the request.                                            |

### Response

**[UpdateUnifiedWebhookResponse](../../models/operations/UpdateUnifiedWebhookResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## updateUnifiedWebhookResume

Sets is_healthy back to true and restarts the webhook. Fix the cause first (hook_url, connection auth); the connection must be healthy. Virtual: continues from where it stopped. A webhook that went unhealthy mid-initial-sync before resume was available restarts its initial sync, so deleting and recreating it is safer. Native: re-subscribes if the provider subscription is missing or expired. Events received while the webhook was unhealthy are not re-sent. Webhook sync (beta): continues from the stored sync token. Page cursors are not stored yet, so a resume can re-send some records. Virtual and initial-sync webhooks that have been unhealthy for more than 7 days cannot be resumed, because resuming would re-send every change since then; delete and recreate them instead. MCP Events subscriptions cannot be resumed; they are managed by their MCP client.

### Example Usage

<!-- UsageSnippet language="java" operationID="updateUnifiedWebhookResume" method="put" path="/unified/webhook/{id}/resume" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.UpdateUnifiedWebhookResumeRequest;
import to.unified.unified_java_sdk.models.operations.UpdateUnifiedWebhookResumeResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        UpdateUnifiedWebhookResumeRequest req = UpdateUnifiedWebhookResumeRequest.builder()
                .id("<id>")
                .build();

        UpdateUnifiedWebhookResumeResponse res = sdk.unified().updateUnifiedWebhookResume()
                .request(req)
                .call();

        if (res.webhook().isPresent()) {
            System.out.println(res.webhook().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                         | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `request`                                                                                         | [UpdateUnifiedWebhookResumeRequest](../../models/operations/UpdateUnifiedWebhookResumeRequest.md) | :heavy_check_mark:                                                                                | The request object to use for the request.                                                        |

### Response

**[UpdateUnifiedWebhookResumeResponse](../../models/operations/UpdateUnifiedWebhookResumeResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## updateUnifiedWebhookTrigger

Trigger webhook

### Example Usage

<!-- UsageSnippet language="java" operationID="updateUnifiedWebhookTrigger" method="put" path="/unified/webhook/{id}/trigger" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.UpdateUnifiedWebhookTriggerRequest;
import to.unified.unified_java_sdk.models.operations.UpdateUnifiedWebhookTriggerResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        UpdateUnifiedWebhookTriggerRequest req = UpdateUnifiedWebhookTriggerRequest.builder()
                .id("<id>")
                .build();

        UpdateUnifiedWebhookTriggerResponse res = sdk.unified().updateUnifiedWebhookTrigger()
                .request(req)
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                                           | Type                                                                                                | Required                                                                                            | Description                                                                                         |
| --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `request`                                                                                           | [UpdateUnifiedWebhookTriggerRequest](../../models/operations/UpdateUnifiedWebhookTriggerRequest.md) | :heavy_check_mark:                                                                                  | The request object to use for the request.                                                          |

### Response

**[UpdateUnifiedWebhookTriggerResponse](../../models/operations/UpdateUnifiedWebhookTriggerResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## updateUnifiedWorkspaceintegration

Update workspace integration

### Example Usage

<!-- UsageSnippet language="java" operationID="updateUnifiedWorkspaceintegration" method="put" path="/unified/workspaceintegration/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.UpdateUnifiedWorkspaceintegrationRequest;
import to.unified.unified_java_sdk.models.operations.UpdateUnifiedWorkspaceintegrationResponse;
import to.unified.unified_java_sdk.models.shared.Security;
import to.unified.unified_java_sdk.models.shared.WorkspaceIntegration;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        UpdateUnifiedWorkspaceintegrationRequest req = UpdateUnifiedWorkspaceintegrationRequest.builder()
                .workspaceIntegration(WorkspaceIntegration.builder()
                    .integrationType("<value>")
                    .isActive(false)
                    .build())
                .id("<id>")
                .build();

        UpdateUnifiedWorkspaceintegrationResponse res = sdk.unified().updateUnifiedWorkspaceintegration()
                .request(req)
                .call();

        if (res.workspaceIntegration().isPresent()) {
            System.out.println(res.workspaceIntegration().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                                       | Type                                                                                                            | Required                                                                                                        | Description                                                                                                     |
| --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                       | [UpdateUnifiedWorkspaceintegrationRequest](../../models/operations/UpdateUnifiedWorkspaceintegrationRequest.md) | :heavy_check_mark:                                                                                              | The request object to use for the request.                                                                      |

### Response

**[UpdateUnifiedWorkspaceintegrationResponse](../../models/operations/UpdateUnifiedWorkspaceintegrationResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |