# Enrich

## Overview

### Available Operations

* [listEnrichCompanies](#listenrichcompanies) - Retrieve enrichment information for a company
* [listEnrichLocations](#listenrichlocations) - Retrieve geocoding information for a location
* [listEnrichPeople](#listenrichpeople) - Retrieve enrichment information for a person
* [searchEnrichCompanies](#searchenrichcompanies) - Search for companies
* [searchEnrichPeople](#searchenrichpeople) - Search for people

## listEnrichCompanies

Retrieve enrichment information for a company

### Example Usage

<!-- UsageSnippet language="java" operationID="listEnrichCompanies" method="get" path="/enrich/{connection_id}/company" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListEnrichCompaniesRequest;
import to.unified.unified_java_sdk.models.operations.ListEnrichCompaniesResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListEnrichCompaniesRequest req = ListEnrichCompaniesRequest.builder()
                .connectionId("<id>")
                .build();

        ListEnrichCompaniesResponse res = sdk.enrich().listEnrichCompanies()
                .request(req)
                .call();

        if (res.enrichCompany().isPresent()) {
            System.out.println(res.enrichCompany().get());
        }
    }
}
```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `request`                                                                           | [ListEnrichCompaniesRequest](../../models/operations/ListEnrichCompaniesRequest.md) | :heavy_check_mark:                                                                  | The request object to use for the request.                                          |

### Response

**[ListEnrichCompaniesResponse](../../models/operations/ListEnrichCompaniesResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listEnrichLocations

Forward geocoding: give an address as one line of text, or its parts. Reverse geocoding: give a latitude and longitude. Returns the best match.

### Example Usage

<!-- UsageSnippet language="java" operationID="listEnrichLocations" method="get" path="/enrich/{connection_id}/location" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListEnrichLocationsRequest;
import to.unified.unified_java_sdk.models.operations.ListEnrichLocationsResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListEnrichLocationsRequest req = ListEnrichLocationsRequest.builder()
                .connectionId("<id>")
                .build();

        ListEnrichLocationsResponse res = sdk.enrich().listEnrichLocations()
                .request(req)
                .call();

        if (res.enrichLocation().isPresent()) {
            System.out.println(res.enrichLocation().get());
        }
    }
}
```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `request`                                                                           | [ListEnrichLocationsRequest](../../models/operations/ListEnrichLocationsRequest.md) | :heavy_check_mark:                                                                  | The request object to use for the request.                                          |

### Response

**[ListEnrichLocationsResponse](../../models/operations/ListEnrichLocationsResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listEnrichPeople

Retrieve enrichment information for a person

### Example Usage

<!-- UsageSnippet language="java" operationID="listEnrichPeople" method="get" path="/enrich/{connection_id}/person" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListEnrichPeopleRequest;
import to.unified.unified_java_sdk.models.operations.ListEnrichPeopleResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListEnrichPeopleRequest req = ListEnrichPeopleRequest.builder()
                .connectionId("<id>")
                .build();

        ListEnrichPeopleResponse res = sdk.enrich().listEnrichPeople()
                .request(req)
                .call();

        if (res.enrichPerson().isPresent()) {
            System.out.println(res.enrichPerson().get());
        }
    }
}
```

### Parameters

| Parameter                                                                     | Type                                                                          | Required                                                                      | Description                                                                   |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `request`                                                                     | [ListEnrichPeopleRequest](../../models/operations/ListEnrichPeopleRequest.md) | :heavy_check_mark:                                                            | The request object to use for the request.                                    |

### Response

**[ListEnrichPeopleResponse](../../models/operations/ListEnrichPeopleResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## searchEnrichCompanies

Returns the companies matching the search parameters. Search results may hold fewer fields than a lookup; enrich a result by its domain for the rest.

### Example Usage

<!-- UsageSnippet language="java" operationID="searchEnrichCompanies" method="get" path="/enrich/{connection_id}/company/search" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.SearchEnrichCompaniesRequest;
import to.unified.unified_java_sdk.models.operations.SearchEnrichCompaniesResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        SearchEnrichCompaniesRequest req = SearchEnrichCompaniesRequest.builder()
                .connectionId("<id>")
                .build();

        SearchEnrichCompaniesResponse res = sdk.enrich().searchEnrichCompanies()
                .request(req)
                .call();

        if (res.enrichCompanies().isPresent()) {
            System.out.println(res.enrichCompanies().get());
        }
    }
}
```

### Parameters

| Parameter                                                                               | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `request`                                                                               | [SearchEnrichCompaniesRequest](../../models/operations/SearchEnrichCompaniesRequest.md) | :heavy_check_mark:                                                                      | The request object to use for the request.                                              |

### Response

**[SearchEnrichCompaniesResponse](../../models/operations/SearchEnrichCompaniesResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## searchEnrichPeople

Returns the people matching the search parameters. Search results may hold fewer fields than a lookup; enrich a result by its id for the rest.

### Example Usage

<!-- UsageSnippet language="java" operationID="searchEnrichPeople" method="get" path="/enrich/{connection_id}/person/search" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.SearchEnrichPeopleRequest;
import to.unified.unified_java_sdk.models.operations.SearchEnrichPeopleResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        SearchEnrichPeopleRequest req = SearchEnrichPeopleRequest.builder()
                .connectionId("<id>")
                .build();

        SearchEnrichPeopleResponse res = sdk.enrich().searchEnrichPeople()
                .request(req)
                .call();

        if (res.enrichPersons().isPresent()) {
            System.out.println(res.enrichPersons().get());
        }
    }
}
```

### Parameters

| Parameter                                                                         | Type                                                                              | Required                                                                          | Description                                                                       |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `request`                                                                         | [SearchEnrichPeopleRequest](../../models/operations/SearchEnrichPeopleRequest.md) | :heavy_check_mark:                                                                | The request object to use for the request.                                        |

### Response

**[SearchEnrichPeopleResponse](../../models/operations/SearchEnrichPeopleResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |