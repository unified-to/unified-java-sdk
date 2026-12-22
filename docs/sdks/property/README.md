# Property

## Overview

### Available Operations

* [createAnalyticsProperty](#createanalyticsproperty) - Create a property
* [createPropertyBuilding](#createpropertybuilding) - Create a building
* [createPropertyCharge](#createpropertycharge) - Create a charge
* [createPropertyConversation](#createpropertyconversation) - Create a conversation
* [createPropertyGuest](#createpropertyguest) - Create a guest
* [createPropertyLease](#createpropertylease) - Create a lease
* [createPropertyListing](#createpropertylisting) - Create a listing
* [createPropertyPayment](#createpropertypayment) - Create a payment
* [createPropertyProspect](#createpropertyprospect) - Create a prospect
* [createPropertyQuote](#createpropertyquote) - Create a quote
* [createPropertyReservation](#createpropertyreservation) - Create a reservation
* [createPropertyResident](#createpropertyresident) - Create a resident
* [createPropertyUnit](#createpropertyunit) - Create an unit
* [createPropertyWorkorder](#createpropertyworkorder) - Create a workorder
* [getAnalyticsProperty](#getanalyticsproperty) - Retrieve a property
* [getPropertyBuilding](#getpropertybuilding) - Retrieve a building
* [getPropertyCharge](#getpropertycharge) - Retrieve a charge
* [getPropertyConversation](#getpropertyconversation) - Retrieve a conversation
* [getPropertyGuest](#getpropertyguest) - Retrieve a guest
* [getPropertyLease](#getpropertylease) - Retrieve a lease
* [getPropertyListing](#getpropertylisting) - Retrieve a listing
* [getPropertyPayment](#getpropertypayment) - Retrieve a payment
* [getPropertyProspect](#getpropertyprospect) - Retrieve a prospect
* [getPropertyRateplan](#getpropertyrateplan) - Retrieve a rateplan
* [getPropertyReservation](#getpropertyreservation) - Retrieve a reservation
* [getPropertyResident](#getpropertyresident) - Retrieve a resident
* [getPropertyReview](#getpropertyreview) - Retrieve a review
* [getPropertyUnit](#getpropertyunit) - Retrieve an unit
* [getPropertyUnittype](#getpropertyunittype) - Retrieve an unittype
* [getPropertyWorkorder](#getpropertyworkorder) - Retrieve a workorder
* [listAnalyticsProperties](#listanalyticsproperties) - List all properties
* [listPropertyAvailabilities](#listpropertyavailabilities) - List all availabilities
* [listPropertyBuildings](#listpropertybuildings) - List all buildings
* [listPropertyCharges](#listpropertycharges) - List all charges
* [listPropertyConversations](#listpropertyconversations) - List all conversations
* [listPropertyGuests](#listpropertyguests) - List all guests
* [listPropertyLeases](#listpropertyleases) - List all leases
* [listPropertyListings](#listpropertylistings) - List all listings
* [listPropertyPayments](#listpropertypayments) - List all payments
* [listPropertyProspects](#listpropertyprospects) - List all prospects
* [listPropertyRateplans](#listpropertyrateplans) - List all rateplans
* [listPropertyReservations](#listpropertyreservations) - List all reservations
* [listPropertyResidents](#listpropertyresidents) - List all residents
* [listPropertyReviews](#listpropertyreviews) - List all reviews
* [listPropertyUnits](#listpropertyunits) - List all units
* [listPropertyUnittypes](#listpropertyunittypes) - List all unittypes
* [listPropertyWorkorders](#listpropertyworkorders) - List all workorders
* [patchAnalyticsProperty](#patchanalyticsproperty) - Update a property
* [patchPropertyBuilding](#patchpropertybuilding) - Update a building
* [patchPropertyCharge](#patchpropertycharge) - Update a charge
* [patchPropertyGuest](#patchpropertyguest) - Update a guest
* [patchPropertyLease](#patchpropertylease) - Update a lease
* [patchPropertyListing](#patchpropertylisting) - Update a listing
* [patchPropertyPayment](#patchpropertypayment) - Update a payment
* [patchPropertyProspect](#patchpropertyprospect) - Update a prospect
* [patchPropertyReservation](#patchpropertyreservation) - Update a reservation
* [patchPropertyResident](#patchpropertyresident) - Update a resident
* [patchPropertyReview](#patchpropertyreview) - Update a review
* [patchPropertyUnit](#patchpropertyunit) - Update an unit
* [patchPropertyWorkorder](#patchpropertyworkorder) - Update a workorder
* [removeAnalyticsProperty](#removeanalyticsproperty) - Remove a property
* [removePropertyBuilding](#removepropertybuilding) - Remove a building
* [removePropertyCharge](#removepropertycharge) - Remove a charge
* [removePropertyGuest](#removepropertyguest) - Remove a guest
* [removePropertyLease](#removepropertylease) - Remove a lease
* [removePropertyListing](#removepropertylisting) - Remove a listing
* [removePropertyPayment](#removepropertypayment) - Remove a payment
* [removePropertyProspect](#removepropertyprospect) - Remove a prospect
* [removePropertyReservation](#removepropertyreservation) - Remove a reservation
* [removePropertyResident](#removepropertyresident) - Remove a resident
* [removePropertyUnit](#removepropertyunit) - Remove an unit
* [removePropertyWorkorder](#removepropertyworkorder) - Remove a workorder
* [updateAnalyticsProperty](#updateanalyticsproperty) - Update a property
* [updatePropertyBuilding](#updatepropertybuilding) - Update a building
* [updatePropertyCharge](#updatepropertycharge) - Update a charge
* [updatePropertyGuest](#updatepropertyguest) - Update a guest
* [updatePropertyLease](#updatepropertylease) - Update a lease
* [updatePropertyListing](#updatepropertylisting) - Update a listing
* [updatePropertyPayment](#updatepropertypayment) - Update a payment
* [updatePropertyProspect](#updatepropertyprospect) - Update a prospect
* [updatePropertyReservation](#updatepropertyreservation) - Update a reservation
* [updatePropertyResident](#updatepropertyresident) - Update a resident
* [updatePropertyReview](#updatepropertyreview) - Update a review
* [updatePropertyUnit](#updatepropertyunit) - Update an unit
* [updatePropertyWorkorder](#updatepropertyworkorder) - Update a workorder

## createAnalyticsProperty

Creates a AnalyticsProperty. Provide the unified AnalyticsProperty fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AnalyticsProperty.

### Example Usage

<!-- UsageSnippet language="java" operationID="createAnalyticsProperty" method="post" path="/analytics/{connection_id}/property" example="analytics_property" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreateAnalyticsPropertyRequest;
import to.unified.unified_java_sdk.models.operations.CreateAnalyticsPropertyResponse;
import to.unified.unified_java_sdk.models.shared.AnalyticsProperty;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        CreateAnalyticsPropertyRequest req = CreateAnalyticsPropertyRequest.builder()
                .analyticsProperty(AnalyticsProperty.builder()
                    .createdAt(OffsetDateTime.parse("2021-09-05T19:04:58.430Z"))
                    .currency("USD")
                    .id("212c569c-dff8-4a19-a214-bf24cf3ab4c0")
                    .name("Graham - Glover")
                    .timezone("UTC")
                    .updatedAt(OffsetDateTime.parse("2021-09-15T03:37:34.665Z"))
                    .build())
                .connectionId("<id>")
                .build();

        CreateAnalyticsPropertyResponse res = sdk.property().createAnalyticsProperty()
                .request(req)
                .call();

        if (res.analyticsProperty().isPresent()) {
            System.out.println(res.analyticsProperty().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                   | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `request`                                                                                   | [CreateAnalyticsPropertyRequest](../../models/operations/CreateAnalyticsPropertyRequest.md) | :heavy_check_mark:                                                                          | The request object to use for the request.                                                  |

### Response

**[CreateAnalyticsPropertyResponse](../../models/operations/CreateAnalyticsPropertyResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## createPropertyBuilding

Creates a PropertyBuilding. Provide the unified PropertyBuilding fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyBuilding.

### Example Usage

<!-- UsageSnippet language="java" operationID="createPropertyBuilding" method="post" path="/property/{connection_id}/building" example="property_building" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreatePropertyBuildingRequest;
import to.unified.unified_java_sdk.models.operations.CreatePropertyBuildingResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        CreatePropertyBuildingRequest req = CreatePropertyBuildingRequest.builder()
                .propertyBuilding(PropertyBuilding.builder()
                    .address(PropertyPropertyBuildingAddress.builder()
                        .address1("29067 West Street")
                        .city("West Noemy")
                        .country("United States")
                        .countryCode("US")
                        .postalCode("72912-3359")
                        .region("Arkansas")
                        .regionCode("NJ")
                        .build())
                    .createdAt(OffsetDateTime.parse("2023-05-07T18:53:59.761Z"))
                    .description("Auctus asporto deserunt uredo vae adsidue mollitia laboriosam temeritas cerno. Venustas maiores consectetur. Cito somnus provident.")
                    .emails(List.of(
                        PropertyEmail.builder()
                            .email("Nathan_Walter@gmail.com")
                            .type(PropertyEmailType.WORK)
                            .build()))
                    .id("e76b7a19-9b6c-42cb-9474-e6e2bf685794")
                    .imageUrls(List.of(
                        "https://picsum.photos/seed/iKwTH/3933/54"))
                    .isActive(false)
                    .latitude(-57.9167)
                    .longitude(167.1389)
                    .metadata(List.of())
                    .name("Murphy Ways Lofts")
                    .telephones(List.of(
                        PropertyTelephone.builder()
                            .telephone("+19309710348")
                            .type(PropertyTelephoneType.WORK)
                            .build()))
                    .timezone("America/Los_Angeles")
                    .type(PropertyBuildingType.STUDENT)
                    .unitCount(132d)
                    .updatedAt(OffsetDateTime.parse("2026-10-06T14:51:23.253Z"))
                    .yearBuilt(1963d)
                    .build())
                .connectionId("<id>")
                .build();

        CreatePropertyBuildingResponse res = sdk.property().createPropertyBuilding()
                .request(req)
                .call();

        if (res.propertyBuilding().isPresent()) {
            System.out.println(res.propertyBuilding().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [CreatePropertyBuildingRequest](../../models/operations/CreatePropertyBuildingRequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[CreatePropertyBuildingResponse](../../models/operations/CreatePropertyBuildingResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## createPropertyCharge

Creates a PropertyCharge. Provide the unified PropertyCharge fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyCharge.

### Example Usage

<!-- UsageSnippet language="java" operationID="createPropertyCharge" method="post" path="/property/{connection_id}/charge" example="property_charge" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreatePropertyChargeRequest;
import to.unified.unified_java_sdk.models.operations.CreatePropertyChargeResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        CreatePropertyChargeRequest req = CreatePropertyChargeRequest.builder()
                .propertyCharge(PropertyCharge.builder()
                    .balanceAmount(2174d)
                    .createdAt(OffsetDateTime.parse("2020-02-13T15:06:35.052Z"))
                    .currency("USD")
                    .dueAt(OffsetDateTime.parse("2023-06-13T08:54:02.758Z"))
                    .id("016a70ca-1eed-4a94-a193-4f91387b5c57")
                    .isRecurring(true)
                    .metadata(List.of())
                    .name("Rent")
                    .postedAt(OffsetDateTime.parse("2023-06-13T08:54:02.758Z"))
                    .totalAmount(2174d)
                    .type(PropertyChargeType.RENT)
                    .updatedAt(OffsetDateTime.parse("2021-08-08T16:47:28.535Z"))
                    .build())
                .connectionId("<id>")
                .build();

        CreatePropertyChargeResponse res = sdk.property().createPropertyCharge()
                .request(req)
                .call();

        if (res.propertyCharge().isPresent()) {
            System.out.println(res.propertyCharge().get());
        }
    }
}
```

### Parameters

| Parameter                                                                             | Type                                                                                  | Required                                                                              | Description                                                                           |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `request`                                                                             | [CreatePropertyChargeRequest](../../models/operations/CreatePropertyChargeRequest.md) | :heavy_check_mark:                                                                    | The request object to use for the request.                                            |

### Response

**[CreatePropertyChargeResponse](../../models/operations/CreatePropertyChargeResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## createPropertyConversation

Creates a PropertyConversation. Provide the unified PropertyConversation fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyConversation.

### Example Usage

<!-- UsageSnippet language="java" operationID="createPropertyConversation" method="post" path="/property/{connection_id}/conversation" example="property_conversation" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreatePropertyConversationRequest;
import to.unified.unified_java_sdk.models.operations.CreatePropertyConversationResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        CreatePropertyConversationRequest req = CreatePropertyConversationRequest.builder()
                .propertyConversation(PropertyConversation.builder()
                    .createdAt(OffsetDateTime.parse("2022-06-20T00:02:46.530Z"))
                    .guestName("Maida Funk")
                    .id("71016f53-83a1-4ed2-93d1-a0dcd16fb176")
                    .isUnread(false)
                    .messages(List.of(
                        PropertyMessage.builder()
                            .attachments(List.of())
                            .createdAt(OffsetDateTime.parse("2025-05-26T19:57:00.862Z"))
                            .id("48c57558-06ca-45d7-8a95-67b0d98e2c57")
                            .isAutomatic(false)
                            .message("Sophismata admitto colo.")
                            .senderName("Maida Funk")
                            .senderType(SenderType.GUEST)
                            .build(),
                        PropertyMessage.builder()
                            .attachments(List.of())
                            .createdAt(OffsetDateTime.parse("2026-06-21T15:38:22.829Z"))
                            .id("059f83f3-98e7-4d7f-9f97-ecc288e10528")
                            .message("Aufero torrens tonsor aequitas torqueo curiositas cimentarius repellendus auditor.")
                            .senderName("Alysson Sanford")
                            .senderType(SenderType.HOST)
                            .build()))
                    .metadata(List.of())
                    .source("Airbnb")
                    .updatedAt(OffsetDateTime.parse("2026-06-21T15:38:22.829Z"))
                    .build())
                .connectionId("<id>")
                .build();

        CreatePropertyConversationResponse res = sdk.property().createPropertyConversation()
                .request(req)
                .call();

        if (res.propertyConversation().isPresent()) {
            System.out.println(res.propertyConversation().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                         | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `request`                                                                                         | [CreatePropertyConversationRequest](../../models/operations/CreatePropertyConversationRequest.md) | :heavy_check_mark:                                                                                | The request object to use for the request.                                                        |

### Response

**[CreatePropertyConversationResponse](../../models/operations/CreatePropertyConversationResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## createPropertyGuest

Creates a PropertyGuest. Provide the unified PropertyGuest fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyGuest.

### Example Usage

<!-- UsageSnippet language="java" operationID="createPropertyGuest" method="post" path="/property/{connection_id}/guest" example="property_guest" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreatePropertyGuestRequest;
import to.unified.unified_java_sdk.models.operations.CreatePropertyGuestResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        CreatePropertyGuestRequest req = CreatePropertyGuestRequest.builder()
                .propertyGuest(PropertyGuest.builder()
                    .address(PropertyPropertyGuestAddress.builder()
                        .address1("5781 Jules Rest")
                        .city("Brandiborough")
                        .country("Uruguay")
                        .countryCode("IS")
                        .postalCode("29167")
                        .region("Mississippi")
                        .build())
                    .companyName("Hettinger - Lockman")
                    .createdAt(OffsetDateTime.parse("2021-10-17T05:59:05.070Z"))
                    .emails(List.of(
                        PropertyEmail.builder()
                            .email("ed.pacocha@icloud.com")
                            .type(PropertyEmailType.HOME)
                            .build()))
                    .firstName("Ed")
                    .id("151b5b27-7f59-47cf-9294-356f521235cb")
                    .imageUrl("https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/48.jpg")
                    .language("es")
                    .lastName("Pacocha")
                    .metadata(List.of())
                    .name("Ed Pacocha")
                    .nationality("AW")
                    .notes("Officia cinis corrumpo conspergo delibero contra bos repellat.")
                    .telephones(List.of(
                        PropertyTelephone.builder()
                            .telephone("+14843285877")
                            .type(PropertyTelephoneType.MOBILE)
                            .build()))
                    .updatedAt(OffsetDateTime.parse("2025-08-11T12:33:49.325Z"))
                    .build())
                .connectionId("<id>")
                .build();

        CreatePropertyGuestResponse res = sdk.property().createPropertyGuest()
                .request(req)
                .call();

        if (res.propertyGuest().isPresent()) {
            System.out.println(res.propertyGuest().get());
        }
    }
}
```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `request`                                                                           | [CreatePropertyGuestRequest](../../models/operations/CreatePropertyGuestRequest.md) | :heavy_check_mark:                                                                  | The request object to use for the request.                                          |

### Response

**[CreatePropertyGuestResponse](../../models/operations/CreatePropertyGuestResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## createPropertyLease

Creates a PropertyLease. Provide the unified PropertyLease fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyLease.

### Example Usage

<!-- UsageSnippet language="java" operationID="createPropertyLease" method="post" path="/property/{connection_id}/lease" example="property_lease" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreatePropertyLeaseRequest;
import to.unified.unified_java_sdk.models.operations.CreatePropertyLeaseResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        CreatePropertyLeaseRequest req = CreatePropertyLeaseRequest.builder()
                .propertyLease(PropertyLease.builder()
                    .balanceAmount(0d)
                    .createdAt(OffsetDateTime.parse("2023-06-18T17:26:45.443Z"))
                    .currency("USD")
                    .endAt(OffsetDateTime.parse("2023-10-11T17:49:50.467Z"))
                    .id("b9e649df-ef87-47f9-b1a0-f8a4536518b6")
                    .isMonthToMonth(true)
                    .metadata(List.of())
                    .moveInAt(OffsetDateTime.parse("2022-10-11T17:49:50.467Z"))
                    .notes("Ascisco aliquam vulariter brevis amissio.")
                    .rentAmount(974d)
                    .startAt(OffsetDateTime.parse("2022-10-11T17:49:50.467Z"))
                    .status(PropertyLeaseStatus.ACTIVE)
                    .updatedAt(OffsetDateTime.parse("2024-01-27T03:41:29.098Z"))
                    .build())
                .connectionId("<id>")
                .build();

        CreatePropertyLeaseResponse res = sdk.property().createPropertyLease()
                .request(req)
                .call();

        if (res.propertyLease().isPresent()) {
            System.out.println(res.propertyLease().get());
        }
    }
}
```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `request`                                                                           | [CreatePropertyLeaseRequest](../../models/operations/CreatePropertyLeaseRequest.md) | :heavy_check_mark:                                                                  | The request object to use for the request.                                          |

### Response

**[CreatePropertyLeaseResponse](../../models/operations/CreatePropertyLeaseResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## createPropertyListing

Creates a PropertyListing. Provide the unified PropertyListing fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyListing.

### Example Usage

<!-- UsageSnippet language="java" operationID="createPropertyListing" method="post" path="/property/{connection_id}/listing" example="property_listing" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreatePropertyListingRequest;
import to.unified.unified_java_sdk.models.operations.CreatePropertyListingResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        CreatePropertyListingRequest req = CreatePropertyListingRequest.builder()
                .propertyListing(PropertyListing.builder()
                    .address(PropertyPropertyListingAddress.builder()
                        .address1("7424 1st Avenue")
                        .city("Porterville")
                        .country("United States")
                        .countryCode("US")
                        .postalCode("95594-3059")
                        .region("Louisiana")
                        .regionCode("ID")
                        .build())
                    .amenities(List.of(
                        "Wifi",
                        "Kitchen",
                        "Free parking"))
                    .bathrooms(1d)
                    .bedrooms(4d)
                    .beds(8d)
                    .channels(List.of(
                        PropertyChannel.builder()
                            .name("Booking.com")
                            .webUrl("https://gentle-flat.name")
                            .build()))
                    .checkInEndTime("22:00")
                    .checkInStartTime("15:00")
                    .checkOutTime("11:00")
                    .cleaningFeeAmount(134d)
                    .createdAt(OffsetDateTime.parse("2021-01-08T09:27:35.485Z"))
                    .currency("USD")
                    .description("Cruentus demoror censura caveo sponte statim. Cursim angulus arbitro barba summopere subnecto curto vulticulus comparo surgo. Carmen deputo defluo abscido conatus arbustum sequi abbas complectus demum.")
                    .houseRules("No smoking. No parties or events.")
                    .id("7658bfdb-cbed-45fc-bd11-2e38d56dfff0")
                    .imageUrls(List.of(
                        "https://picsum.photos/seed/cCdY57x3Vw/2822/2061",
                        "https://picsum.photos/seed/nH6zsBCr/1004/2259"))
                    .latitude(-73.4369)
                    .longitude(97.314)
                    .maxNights(15d)
                    .maxOccupancy(5d)
                    .metadata(List.of())
                    .minNights(1d)
                    .name("ironclad Loft")
                    .rating(4.9)
                    .reviewCount(343d)
                    .startPriceAmount(470d)
                    .timezone("America/Los_Angeles")
                    .type(PropertyListingType.ROOM)
                    .updatedAt(OffsetDateTime.parse("2026-10-28T10:04:29.950Z"))
                    .webUrl("https://oval-junior.info")
                    .build())
                .connectionId("<id>")
                .build();

        CreatePropertyListingResponse res = sdk.property().createPropertyListing()
                .request(req)
                .call();

        if (res.propertyListing().isPresent()) {
            System.out.println(res.propertyListing().get());
        }
    }
}
```

### Parameters

| Parameter                                                                               | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `request`                                                                               | [CreatePropertyListingRequest](../../models/operations/CreatePropertyListingRequest.md) | :heavy_check_mark:                                                                      | The request object to use for the request.                                              |

### Response

**[CreatePropertyListingResponse](../../models/operations/CreatePropertyListingResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## createPropertyPayment

Creates a PropertyPayment. Provide the unified PropertyPayment fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyPayment.

### Example Usage

<!-- UsageSnippet language="java" operationID="createPropertyPayment" method="post" path="/property/{connection_id}/payment" example="property_payment" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreatePropertyPaymentRequest;
import to.unified.unified_java_sdk.models.operations.CreatePropertyPaymentResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        CreatePropertyPaymentRequest req = CreatePropertyPaymentRequest.builder()
                .propertyPayment(PropertyPayment.builder()
                    .createdAt(OffsetDateTime.parse("2021-04-12T17:20:54.352Z"))
                    .currency("USD")
                    .id("a954e5ef-e500-4cd4-9b59-cd64e02a7ec1")
                    .metadata(List.of())
                    .method(Method.DEBIT_CARD)
                    .notes("Velum sequi sumptus acquiro totus cruciamentum conscendo dolor cruciamentum.")
                    .paidAt(OffsetDateTime.parse("2023-12-18T07:11:07.579Z"))
                    .status(PropertyPaymentStatus.OTHER)
                    .totalAmount(4484d)
                    .updatedAt(OffsetDateTime.parse("2021-12-23T23:00:47.020Z"))
                    .build())
                .connectionId("<id>")
                .build();

        CreatePropertyPaymentResponse res = sdk.property().createPropertyPayment()
                .request(req)
                .call();

        if (res.propertyPayment().isPresent()) {
            System.out.println(res.propertyPayment().get());
        }
    }
}
```

### Parameters

| Parameter                                                                               | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `request`                                                                               | [CreatePropertyPaymentRequest](../../models/operations/CreatePropertyPaymentRequest.md) | :heavy_check_mark:                                                                      | The request object to use for the request.                                              |

### Response

**[CreatePropertyPaymentResponse](../../models/operations/CreatePropertyPaymentResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## createPropertyProspect

Creates a PropertyProspect. Provide the unified PropertyProspect fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyProspect.

### Example Usage

<!-- UsageSnippet language="java" operationID="createPropertyProspect" method="post" path="/property/{connection_id}/prospect" example="property_prospect" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreatePropertyProspectRequest;
import to.unified.unified_java_sdk.models.operations.CreatePropertyProspectResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        CreatePropertyProspectRequest req = CreatePropertyProspectRequest.builder()
                .propertyProspect(PropertyProspect.builder()
                    .createdAt(OffsetDateTime.parse("2020-10-31T22:28:29.008Z"))
                    .currency("USD")
                    .desiredMoveInAt(OffsetDateTime.parse("2024-01-28T11:44:15.995Z"))
                    .emails(List.of(
                        PropertyEmail.builder()
                            .email("kristian.howe@outlook.com")
                            .type(PropertyEmailType.HOME)
                            .build()))
                    .firstName("Kristian")
                    .id("aa7f4573-7899-4370-b699-9520c406d1d4")
                    .lastName("Howe")
                    .maxRentAmount(1113d)
                    .metadata(List.of())
                    .name("Kristian Howe")
                    .source("Walk-in")
                    .status(PropertyProspectStatus.LEASED)
                    .telephones(List.of(
                        PropertyTelephone.builder()
                            .telephone("+12616412510")
                            .type(PropertyTelephoneType.MOBILE)
                            .build()))
                    .updatedAt(OffsetDateTime.parse("2026-11-16T15:34:52.516Z"))
                    .build())
                .connectionId("<id>")
                .build();

        CreatePropertyProspectResponse res = sdk.property().createPropertyProspect()
                .request(req)
                .call();

        if (res.propertyProspect().isPresent()) {
            System.out.println(res.propertyProspect().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [CreatePropertyProspectRequest](../../models/operations/CreatePropertyProspectRequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[CreatePropertyProspectResponse](../../models/operations/CreatePropertyProspectResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## createPropertyQuote

Creates a PropertyQuote. Provide the unified PropertyQuote fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyQuote.

### Example Usage

<!-- UsageSnippet language="java" operationID="createPropertyQuote" method="post" path="/property/{connection_id}/quote" example="property_quote" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreatePropertyQuoteRequest;
import to.unified.unified_java_sdk.models.operations.CreatePropertyQuoteResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        CreatePropertyQuoteRequest req = CreatePropertyQuoteRequest.builder()
                .propertyQuote(PropertyQuote.builder()
                    .adults(1d)
                    .children(1d)
                    .createdAt(OffsetDateTime.parse("2020-12-18T19:14:11.415Z"))
                    .currency("USD")
                    .depositAmount(594.54)
                    .endAt(OffsetDateTime.parse("2027-01-05"))
                    .guests(2d)
                    .id("3c0f905e-204b-45b9-86cc-94bc71737e9d")
                    .lineItems(List.of(
                        PropertyLineitem.builder()
                            .amount(1665d)
                            .description("9 nights")
                            .isMandatory(true)
                            .name("Accommodation")
                            .type(PropertyLineitemType.BASE)
                            .build(),
                        PropertyLineitem.builder()
                            .amount(117d)
                            .isMandatory(true)
                            .name("Cleaning fee")
                            .type(PropertyLineitemType.FEE)
                            .build(),
                        PropertyLineitem.builder()
                            .amount(199.8)
                            .isMandatory(true)
                            .name("Lodging tax")
                            .type(PropertyLineitemType.TAX)
                            .build()))
                    .startAt(OffsetDateTime.parse("2026-12-27"))
                    .totalAmount(1981.8)
                    .build())
                .connectionId("<id>")
                .build();

        CreatePropertyQuoteResponse res = sdk.property().createPropertyQuote()
                .request(req)
                .call();

        if (res.propertyQuote().isPresent()) {
            System.out.println(res.propertyQuote().get());
        }
    }
}
```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `request`                                                                           | [CreatePropertyQuoteRequest](../../models/operations/CreatePropertyQuoteRequest.md) | :heavy_check_mark:                                                                  | The request object to use for the request.                                          |

### Response

**[CreatePropertyQuoteResponse](../../models/operations/CreatePropertyQuoteResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## createPropertyReservation

Creates a PropertyReservation. Provide the unified PropertyReservation fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyReservation.

### Example Usage

<!-- UsageSnippet language="java" operationID="createPropertyReservation" method="post" path="/property/{connection_id}/reservation" example="property_reservation" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreatePropertyReservationRequest;
import to.unified.unified_java_sdk.models.operations.CreatePropertyReservationResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        CreatePropertyReservationRequest req = CreatePropertyReservationRequest.builder()
                .propertyReservation(PropertyReservation.builder()
                    .adults(4d)
                    .balanceAmount(2181.6)
                    .children(2d)
                    .confirmationCode("TDDQ88ZYCY")
                    .createdAt(OffsetDateTime.parse("2022-06-03T01:40:03.655Z"))
                    .currency("USD")
                    .endAt(OffsetDateTime.parse("2022-10-06T17:17:08.838Z"))
                    .estimatedDepartureTime("10:00")
                    .guestEmail("mariam.metz@hotmail.com")
                    .guestName("Mariam Metz")
                    .guests(6d)
                    .id("e1f40321-f350-44bd-bdd0-5db297bac775")
                    .lineItems(List.of(
                        PropertyLineitem.builder()
                            .amount(1980d)
                            .description("11 nights")
                            .isMandatory(true)
                            .name("Accommodation")
                            .type(PropertyLineitemType.BASE)
                            .build(),
                        PropertyLineitem.builder()
                            .amount(162d)
                            .isMandatory(true)
                            .name("Cleaning fee")
                            .type(PropertyLineitemType.FEE)
                            .build(),
                        PropertyLineitem.builder()
                            .amount(237.6)
                            .isMandatory(true)
                            .name("Lodging tax")
                            .type(PropertyLineitemType.TAX)
                            .build(),
                        PropertyLineitem.builder()
                            .amount(-198d)
                            .isMandatory(false)
                            .name("Weekly discount")
                            .type(PropertyLineitemType.DISCOUNT)
                            .build()))
                    .metadata(List.of())
                    .nights(11d)
                    .notes("Volva quas trepide vae earum temptatio tertius dedico adfectus veniam.")
                    .paidAmount(0d)
                    .pets(1d)
                    .source("Vrbo")
                    .startAt(OffsetDateTime.parse("2022-09-25T17:17:08.838Z"))
                    .status(PropertyReservationStatus.PENDING)
                    .totalAmount(2181.6)
                    .updatedAt(OffsetDateTime.parse("2022-11-21T21:53:08.013Z"))
                    .webUrl("https://winged-lox.name/")
                    .build())
                .connectionId("<id>")
                .build();

        CreatePropertyReservationResponse res = sdk.property().createPropertyReservation()
                .request(req)
                .call();

        if (res.propertyReservation().isPresent()) {
            System.out.println(res.propertyReservation().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                       | Type                                                                                            | Required                                                                                        | Description                                                                                     |
| ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `request`                                                                                       | [CreatePropertyReservationRequest](../../models/operations/CreatePropertyReservationRequest.md) | :heavy_check_mark:                                                                              | The request object to use for the request.                                                      |

### Response

**[CreatePropertyReservationResponse](../../models/operations/CreatePropertyReservationResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## createPropertyResident

Creates a PropertyResident. Provide the unified PropertyResident fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyResident.

### Example Usage

<!-- UsageSnippet language="java" operationID="createPropertyResident" method="post" path="/property/{connection_id}/resident" example="property_resident" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreatePropertyResidentRequest;
import to.unified.unified_java_sdk.models.operations.CreatePropertyResidentResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        CreatePropertyResidentRequest req = CreatePropertyResidentRequest.builder()
                .propertyResident(PropertyResident.builder()
                    .balanceAmount(1150d)
                    .createdAt(OffsetDateTime.parse("2020-07-09T03:49:17.269Z"))
                    .currency("USD")
                    .emails(List.of(
                        PropertyEmail.builder()
                            .email("sallie.daniel@hotmail.com")
                            .type(PropertyEmailType.HOME)
                            .build()))
                    .firstName("Sallie")
                    .id("9f253b00-4cb8-41af-89b8-27843a7ad1ce")
                    .lastName("Daniel")
                    .metadata(List.of())
                    .moveInAt(OffsetDateTime.parse("2022-12-15T17:17:10.101Z"))
                    .name("Sallie Daniel")
                    .notes("Ait canto arguo optio ventus adiuvo odio abeo.")
                    .status(PropertyResidentStatus.OTHER)
                    .telephones(List.of(
                        PropertyTelephone.builder()
                            .telephone("+13365370073")
                            .type(PropertyTelephoneType.MOBILE)
                            .build()))
                    .type(PropertyResidentType.CO_RESIDENT)
                    .updatedAt(OffsetDateTime.parse("2022-01-01T10:04:54.266Z"))
                    .build())
                .connectionId("<id>")
                .build();

        CreatePropertyResidentResponse res = sdk.property().createPropertyResident()
                .request(req)
                .call();

        if (res.propertyResident().isPresent()) {
            System.out.println(res.propertyResident().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [CreatePropertyResidentRequest](../../models/operations/CreatePropertyResidentRequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[CreatePropertyResidentResponse](../../models/operations/CreatePropertyResidentResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## createPropertyUnit

Creates a PropertyUnit. Provide the unified PropertyUnit fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyUnit.

### Example Usage

<!-- UsageSnippet language="java" operationID="createPropertyUnit" method="post" path="/property/{connection_id}/unit" example="property_unit" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreatePropertyUnitRequest;
import to.unified.unified_java_sdk.models.operations.CreatePropertyUnitResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        CreatePropertyUnitRequest req = CreatePropertyUnitRequest.builder()
                .propertyUnit(PropertyUnit.builder()
                    .amenities(List.of(
                        "Dishwasher",
                        "In-unit laundry",
                        "Balcony"))
                    .bathrooms(3d)
                    .bedrooms(2d)
                    .createdAt(OffsetDateTime.parse("2022-05-30T23:01:41.452Z"))
                    .currency("USD")
                    .description("Conqueror optio vix fuga voveo.")
                    .floor("2")
                    .id("49d95c0b-f59e-43b4-9192-ca50b12cf4d6")
                    .imageUrls(List.of())
                    .isAvailable(false)
                    .marketRentAmount(3829d)
                    .metadata(List.of())
                    .name("1946")
                    .squareFeet(598d)
                    .status(PropertyUnitStatus.UNAVAILABLE)
                    .updatedAt(OffsetDateTime.parse("2026-04-26T01:28:07.495Z"))
                    .build())
                .connectionId("<id>")
                .build();

        CreatePropertyUnitResponse res = sdk.property().createPropertyUnit()
                .request(req)
                .call();

        if (res.propertyUnit().isPresent()) {
            System.out.println(res.propertyUnit().get());
        }
    }
}
```

### Parameters

| Parameter                                                                         | Type                                                                              | Required                                                                          | Description                                                                       |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `request`                                                                         | [CreatePropertyUnitRequest](../../models/operations/CreatePropertyUnitRequest.md) | :heavy_check_mark:                                                                | The request object to use for the request.                                        |

### Response

**[CreatePropertyUnitResponse](../../models/operations/CreatePropertyUnitResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## createPropertyWorkorder

Creates a PropertyWorkorder. Provide the unified PropertyWorkorder fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyWorkorder.

### Example Usage

<!-- UsageSnippet language="java" operationID="createPropertyWorkorder" method="post" path="/property/{connection_id}/workorder" example="property_workorder" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreatePropertyWorkorderRequest;
import to.unified.unified_java_sdk.models.operations.CreatePropertyWorkorderResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        CreatePropertyWorkorderRequest req = CreatePropertyWorkorderRequest.builder()
                .propertyWorkorder(PropertyWorkorder.builder()
                    .category("General")
                    .completedAt(OffsetDateTime.parse("2021-12-16T00:43:28.216Z"))
                    .costAmount(1363d)
                    .createdAt(OffsetDateTime.parse("2020-02-29T13:01:14.602Z"))
                    .currency("USD")
                    .description("Substantia confido accommodo verumtamen valetudo numquam.")
                    .dueAt(OffsetDateTime.parse("2024-01-05T21:50:39.334Z"))
                    .id("251755b3-21fd-4ee1-99d8-9878699e95a8")
                    .isEntryPermitted(false)
                    .metadata(List.of())
                    .name("Broken dishwasher")
                    .priority(Priority.HIGH)
                    .scheduledAt(OffsetDateTime.parse("2024-01-02T03:43:37.840Z"))
                    .status(PropertyWorkorderStatus.COMPLETED)
                    .updatedAt(OffsetDateTime.parse("2020-11-29T05:03:16.052Z"))
                    .build())
                .connectionId("<id>")
                .build();

        CreatePropertyWorkorderResponse res = sdk.property().createPropertyWorkorder()
                .request(req)
                .call();

        if (res.propertyWorkorder().isPresent()) {
            System.out.println(res.propertyWorkorder().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                   | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `request`                                                                                   | [CreatePropertyWorkorderRequest](../../models/operations/CreatePropertyWorkorderRequest.md) | :heavy_check_mark:                                                                          | The request object to use for the request.                                                  |

### Response

**[CreatePropertyWorkorderResponse](../../models/operations/CreatePropertyWorkorderResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getAnalyticsProperty

Retrieves a single AnalyticsProperty by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="java" operationID="getAnalyticsProperty" method="get" path="/analytics/{connection_id}/property/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetAnalyticsPropertyRequest;
import to.unified.unified_java_sdk.models.operations.GetAnalyticsPropertyResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetAnalyticsPropertyRequest req = GetAnalyticsPropertyRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        GetAnalyticsPropertyResponse res = sdk.property().getAnalyticsProperty()
                .request(req)
                .call();

        if (res.analyticsProperty().isPresent()) {
            System.out.println(res.analyticsProperty().get());
        }
    }
}
```

### Parameters

| Parameter                                                                             | Type                                                                                  | Required                                                                              | Description                                                                           |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `request`                                                                             | [GetAnalyticsPropertyRequest](../../models/operations/GetAnalyticsPropertyRequest.md) | :heavy_check_mark:                                                                    | The request object to use for the request.                                            |

### Response

**[GetAnalyticsPropertyResponse](../../models/operations/GetAnalyticsPropertyResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getPropertyBuilding

Retrieves a single PropertyBuilding by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="java" operationID="getPropertyBuilding" method="get" path="/property/{connection_id}/building/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetPropertyBuildingRequest;
import to.unified.unified_java_sdk.models.operations.GetPropertyBuildingResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetPropertyBuildingRequest req = GetPropertyBuildingRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        GetPropertyBuildingResponse res = sdk.property().getPropertyBuilding()
                .request(req)
                .call();

        if (res.propertyBuilding().isPresent()) {
            System.out.println(res.propertyBuilding().get());
        }
    }
}
```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `request`                                                                           | [GetPropertyBuildingRequest](../../models/operations/GetPropertyBuildingRequest.md) | :heavy_check_mark:                                                                  | The request object to use for the request.                                          |

### Response

**[GetPropertyBuildingResponse](../../models/operations/GetPropertyBuildingResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getPropertyCharge

Retrieves a single PropertyCharge by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="java" operationID="getPropertyCharge" method="get" path="/property/{connection_id}/charge/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetPropertyChargeRequest;
import to.unified.unified_java_sdk.models.operations.GetPropertyChargeResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetPropertyChargeRequest req = GetPropertyChargeRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        GetPropertyChargeResponse res = sdk.property().getPropertyCharge()
                .request(req)
                .call();

        if (res.propertyCharge().isPresent()) {
            System.out.println(res.propertyCharge().get());
        }
    }
}
```

### Parameters

| Parameter                                                                       | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `request`                                                                       | [GetPropertyChargeRequest](../../models/operations/GetPropertyChargeRequest.md) | :heavy_check_mark:                                                              | The request object to use for the request.                                      |

### Response

**[GetPropertyChargeResponse](../../models/operations/GetPropertyChargeResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getPropertyConversation

Retrieves a single PropertyConversation by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="java" operationID="getPropertyConversation" method="get" path="/property/{connection_id}/conversation/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetPropertyConversationRequest;
import to.unified.unified_java_sdk.models.operations.GetPropertyConversationResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetPropertyConversationRequest req = GetPropertyConversationRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        GetPropertyConversationResponse res = sdk.property().getPropertyConversation()
                .request(req)
                .call();

        if (res.propertyConversation().isPresent()) {
            System.out.println(res.propertyConversation().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                   | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `request`                                                                                   | [GetPropertyConversationRequest](../../models/operations/GetPropertyConversationRequest.md) | :heavy_check_mark:                                                                          | The request object to use for the request.                                                  |

### Response

**[GetPropertyConversationResponse](../../models/operations/GetPropertyConversationResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getPropertyGuest

Retrieves a single PropertyGuest by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="java" operationID="getPropertyGuest" method="get" path="/property/{connection_id}/guest/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetPropertyGuestRequest;
import to.unified.unified_java_sdk.models.operations.GetPropertyGuestResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetPropertyGuestRequest req = GetPropertyGuestRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        GetPropertyGuestResponse res = sdk.property().getPropertyGuest()
                .request(req)
                .call();

        if (res.propertyGuest().isPresent()) {
            System.out.println(res.propertyGuest().get());
        }
    }
}
```

### Parameters

| Parameter                                                                     | Type                                                                          | Required                                                                      | Description                                                                   |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `request`                                                                     | [GetPropertyGuestRequest](../../models/operations/GetPropertyGuestRequest.md) | :heavy_check_mark:                                                            | The request object to use for the request.                                    |

### Response

**[GetPropertyGuestResponse](../../models/operations/GetPropertyGuestResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getPropertyLease

Retrieves a single PropertyLease by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="java" operationID="getPropertyLease" method="get" path="/property/{connection_id}/lease/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetPropertyLeaseRequest;
import to.unified.unified_java_sdk.models.operations.GetPropertyLeaseResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetPropertyLeaseRequest req = GetPropertyLeaseRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        GetPropertyLeaseResponse res = sdk.property().getPropertyLease()
                .request(req)
                .call();

        if (res.propertyLease().isPresent()) {
            System.out.println(res.propertyLease().get());
        }
    }
}
```

### Parameters

| Parameter                                                                     | Type                                                                          | Required                                                                      | Description                                                                   |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `request`                                                                     | [GetPropertyLeaseRequest](../../models/operations/GetPropertyLeaseRequest.md) | :heavy_check_mark:                                                            | The request object to use for the request.                                    |

### Response

**[GetPropertyLeaseResponse](../../models/operations/GetPropertyLeaseResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getPropertyListing

Retrieves a single PropertyListing by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="java" operationID="getPropertyListing" method="get" path="/property/{connection_id}/listing/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetPropertyListingRequest;
import to.unified.unified_java_sdk.models.operations.GetPropertyListingResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetPropertyListingRequest req = GetPropertyListingRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        GetPropertyListingResponse res = sdk.property().getPropertyListing()
                .request(req)
                .call();

        if (res.propertyListing().isPresent()) {
            System.out.println(res.propertyListing().get());
        }
    }
}
```

### Parameters

| Parameter                                                                         | Type                                                                              | Required                                                                          | Description                                                                       |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `request`                                                                         | [GetPropertyListingRequest](../../models/operations/GetPropertyListingRequest.md) | :heavy_check_mark:                                                                | The request object to use for the request.                                        |

### Response

**[GetPropertyListingResponse](../../models/operations/GetPropertyListingResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getPropertyPayment

Retrieves a single PropertyPayment by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="java" operationID="getPropertyPayment" method="get" path="/property/{connection_id}/payment/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetPropertyPaymentRequest;
import to.unified.unified_java_sdk.models.operations.GetPropertyPaymentResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetPropertyPaymentRequest req = GetPropertyPaymentRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        GetPropertyPaymentResponse res = sdk.property().getPropertyPayment()
                .request(req)
                .call();

        if (res.propertyPayment().isPresent()) {
            System.out.println(res.propertyPayment().get());
        }
    }
}
```

### Parameters

| Parameter                                                                         | Type                                                                              | Required                                                                          | Description                                                                       |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `request`                                                                         | [GetPropertyPaymentRequest](../../models/operations/GetPropertyPaymentRequest.md) | :heavy_check_mark:                                                                | The request object to use for the request.                                        |

### Response

**[GetPropertyPaymentResponse](../../models/operations/GetPropertyPaymentResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getPropertyProspect

Retrieves a single PropertyProspect by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="java" operationID="getPropertyProspect" method="get" path="/property/{connection_id}/prospect/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetPropertyProspectRequest;
import to.unified.unified_java_sdk.models.operations.GetPropertyProspectResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetPropertyProspectRequest req = GetPropertyProspectRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        GetPropertyProspectResponse res = sdk.property().getPropertyProspect()
                .request(req)
                .call();

        if (res.propertyProspect().isPresent()) {
            System.out.println(res.propertyProspect().get());
        }
    }
}
```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `request`                                                                           | [GetPropertyProspectRequest](../../models/operations/GetPropertyProspectRequest.md) | :heavy_check_mark:                                                                  | The request object to use for the request.                                          |

### Response

**[GetPropertyProspectResponse](../../models/operations/GetPropertyProspectResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getPropertyRateplan

Retrieves a single PropertyRateplan by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="java" operationID="getPropertyRateplan" method="get" path="/property/{connection_id}/rateplan/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetPropertyRateplanRequest;
import to.unified.unified_java_sdk.models.operations.GetPropertyRateplanResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetPropertyRateplanRequest req = GetPropertyRateplanRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        GetPropertyRateplanResponse res = sdk.property().getPropertyRateplan()
                .request(req)
                .call();

        if (res.propertyRateplan().isPresent()) {
            System.out.println(res.propertyRateplan().get());
        }
    }
}
```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `request`                                                                           | [GetPropertyRateplanRequest](../../models/operations/GetPropertyRateplanRequest.md) | :heavy_check_mark:                                                                  | The request object to use for the request.                                          |

### Response

**[GetPropertyRateplanResponse](../../models/operations/GetPropertyRateplanResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getPropertyReservation

Retrieves a single PropertyReservation by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="java" operationID="getPropertyReservation" method="get" path="/property/{connection_id}/reservation/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetPropertyReservationRequest;
import to.unified.unified_java_sdk.models.operations.GetPropertyReservationResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetPropertyReservationRequest req = GetPropertyReservationRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        GetPropertyReservationResponse res = sdk.property().getPropertyReservation()
                .request(req)
                .call();

        if (res.propertyReservation().isPresent()) {
            System.out.println(res.propertyReservation().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [GetPropertyReservationRequest](../../models/operations/GetPropertyReservationRequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[GetPropertyReservationResponse](../../models/operations/GetPropertyReservationResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getPropertyResident

Retrieves a single PropertyResident by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="java" operationID="getPropertyResident" method="get" path="/property/{connection_id}/resident/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetPropertyResidentRequest;
import to.unified.unified_java_sdk.models.operations.GetPropertyResidentResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetPropertyResidentRequest req = GetPropertyResidentRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        GetPropertyResidentResponse res = sdk.property().getPropertyResident()
                .request(req)
                .call();

        if (res.propertyResident().isPresent()) {
            System.out.println(res.propertyResident().get());
        }
    }
}
```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `request`                                                                           | [GetPropertyResidentRequest](../../models/operations/GetPropertyResidentRequest.md) | :heavy_check_mark:                                                                  | The request object to use for the request.                                          |

### Response

**[GetPropertyResidentResponse](../../models/operations/GetPropertyResidentResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getPropertyReview

Retrieves a single PropertyReview by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="java" operationID="getPropertyReview" method="get" path="/property/{connection_id}/review/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetPropertyReviewRequest;
import to.unified.unified_java_sdk.models.operations.GetPropertyReviewResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetPropertyReviewRequest req = GetPropertyReviewRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        GetPropertyReviewResponse res = sdk.property().getPropertyReview()
                .request(req)
                .call();

        if (res.propertyReview().isPresent()) {
            System.out.println(res.propertyReview().get());
        }
    }
}
```

### Parameters

| Parameter                                                                       | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `request`                                                                       | [GetPropertyReviewRequest](../../models/operations/GetPropertyReviewRequest.md) | :heavy_check_mark:                                                              | The request object to use for the request.                                      |

### Response

**[GetPropertyReviewResponse](../../models/operations/GetPropertyReviewResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getPropertyUnit

Retrieves a single PropertyUnit by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="java" operationID="getPropertyUnit" method="get" path="/property/{connection_id}/unit/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetPropertyUnitRequest;
import to.unified.unified_java_sdk.models.operations.GetPropertyUnitResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetPropertyUnitRequest req = GetPropertyUnitRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        GetPropertyUnitResponse res = sdk.property().getPropertyUnit()
                .request(req)
                .call();

        if (res.propertyUnit().isPresent()) {
            System.out.println(res.propertyUnit().get());
        }
    }
}
```

### Parameters

| Parameter                                                                   | Type                                                                        | Required                                                                    | Description                                                                 |
| --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `request`                                                                   | [GetPropertyUnitRequest](../../models/operations/GetPropertyUnitRequest.md) | :heavy_check_mark:                                                          | The request object to use for the request.                                  |

### Response

**[GetPropertyUnitResponse](../../models/operations/GetPropertyUnitResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getPropertyUnittype

Retrieves a single PropertyUnittype by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="java" operationID="getPropertyUnittype" method="get" path="/property/{connection_id}/unittype/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetPropertyUnittypeRequest;
import to.unified.unified_java_sdk.models.operations.GetPropertyUnittypeResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetPropertyUnittypeRequest req = GetPropertyUnittypeRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        GetPropertyUnittypeResponse res = sdk.property().getPropertyUnittype()
                .request(req)
                .call();

        if (res.propertyUnittype().isPresent()) {
            System.out.println(res.propertyUnittype().get());
        }
    }
}
```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `request`                                                                           | [GetPropertyUnittypeRequest](../../models/operations/GetPropertyUnittypeRequest.md) | :heavy_check_mark:                                                                  | The request object to use for the request.                                          |

### Response

**[GetPropertyUnittypeResponse](../../models/operations/GetPropertyUnittypeResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## getPropertyWorkorder

Retrieves a single PropertyWorkorder by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="java" operationID="getPropertyWorkorder" method="get" path="/property/{connection_id}/workorder/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.GetPropertyWorkorderRequest;
import to.unified.unified_java_sdk.models.operations.GetPropertyWorkorderResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        GetPropertyWorkorderRequest req = GetPropertyWorkorderRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        GetPropertyWorkorderResponse res = sdk.property().getPropertyWorkorder()
                .request(req)
                .call();

        if (res.propertyWorkorder().isPresent()) {
            System.out.println(res.propertyWorkorder().get());
        }
    }
}
```

### Parameters

| Parameter                                                                             | Type                                                                                  | Required                                                                              | Description                                                                           |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `request`                                                                             | [GetPropertyWorkorderRequest](../../models/operations/GetPropertyWorkorderRequest.md) | :heavy_check_mark:                                                                    | The request object to use for the request.                                            |

### Response

**[GetPropertyWorkorderResponse](../../models/operations/GetPropertyWorkorderResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listAnalyticsProperties

Returns a list of AnalyticsProperties. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="java" operationID="listAnalyticsProperties" method="get" path="/analytics/{connection_id}/property" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListAnalyticsPropertiesRequest;
import to.unified.unified_java_sdk.models.operations.ListAnalyticsPropertiesResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListAnalyticsPropertiesRequest req = ListAnalyticsPropertiesRequest.builder()
                .connectionId("<id>")
                .build();

        ListAnalyticsPropertiesResponse res = sdk.property().listAnalyticsProperties()
                .request(req)
                .call();

        if (res.analyticsProperties().isPresent()) {
            System.out.println(res.analyticsProperties().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                   | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `request`                                                                                   | [ListAnalyticsPropertiesRequest](../../models/operations/ListAnalyticsPropertiesRequest.md) | :heavy_check_mark:                                                                          | The request object to use for the request.                                                  |

### Response

**[ListAnalyticsPropertiesResponse](../../models/operations/ListAnalyticsPropertiesResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listPropertyAvailabilities

Returns a list of PropertyAvailabilities. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="java" operationID="listPropertyAvailabilities" method="get" path="/property/{connection_id}/availability" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListPropertyAvailabilitiesRequest;
import to.unified.unified_java_sdk.models.operations.ListPropertyAvailabilitiesResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListPropertyAvailabilitiesRequest req = ListPropertyAvailabilitiesRequest.builder()
                .connectionId("<id>")
                .build();

        ListPropertyAvailabilitiesResponse res = sdk.property().listPropertyAvailabilities()
                .request(req)
                .call();

        if (res.propertyAvailabilities().isPresent()) {
            System.out.println(res.propertyAvailabilities().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                         | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `request`                                                                                         | [ListPropertyAvailabilitiesRequest](../../models/operations/ListPropertyAvailabilitiesRequest.md) | :heavy_check_mark:                                                                                | The request object to use for the request.                                                        |

### Response

**[ListPropertyAvailabilitiesResponse](../../models/operations/ListPropertyAvailabilitiesResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listPropertyBuildings

Returns a list of PropertyBuildings. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="java" operationID="listPropertyBuildings" method="get" path="/property/{connection_id}/building" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListPropertyBuildingsRequest;
import to.unified.unified_java_sdk.models.operations.ListPropertyBuildingsResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListPropertyBuildingsRequest req = ListPropertyBuildingsRequest.builder()
                .connectionId("<id>")
                .build();

        ListPropertyBuildingsResponse res = sdk.property().listPropertyBuildings()
                .request(req)
                .call();

        if (res.propertyBuildings().isPresent()) {
            System.out.println(res.propertyBuildings().get());
        }
    }
}
```

### Parameters

| Parameter                                                                               | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `request`                                                                               | [ListPropertyBuildingsRequest](../../models/operations/ListPropertyBuildingsRequest.md) | :heavy_check_mark:                                                                      | The request object to use for the request.                                              |

### Response

**[ListPropertyBuildingsResponse](../../models/operations/ListPropertyBuildingsResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listPropertyCharges

Returns a list of PropertyCharges. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="java" operationID="listPropertyCharges" method="get" path="/property/{connection_id}/charge" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListPropertyChargesRequest;
import to.unified.unified_java_sdk.models.operations.ListPropertyChargesResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListPropertyChargesRequest req = ListPropertyChargesRequest.builder()
                .connectionId("<id>")
                .build();

        ListPropertyChargesResponse res = sdk.property().listPropertyCharges()
                .request(req)
                .call();

        if (res.propertyCharges().isPresent()) {
            System.out.println(res.propertyCharges().get());
        }
    }
}
```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `request`                                                                           | [ListPropertyChargesRequest](../../models/operations/ListPropertyChargesRequest.md) | :heavy_check_mark:                                                                  | The request object to use for the request.                                          |

### Response

**[ListPropertyChargesResponse](../../models/operations/ListPropertyChargesResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listPropertyConversations

Returns a list of PropertyConversations. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="java" operationID="listPropertyConversations" method="get" path="/property/{connection_id}/conversation" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListPropertyConversationsRequest;
import to.unified.unified_java_sdk.models.operations.ListPropertyConversationsResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListPropertyConversationsRequest req = ListPropertyConversationsRequest.builder()
                .connectionId("<id>")
                .build();

        ListPropertyConversationsResponse res = sdk.property().listPropertyConversations()
                .request(req)
                .call();

        if (res.propertyConversations().isPresent()) {
            System.out.println(res.propertyConversations().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                       | Type                                                                                            | Required                                                                                        | Description                                                                                     |
| ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `request`                                                                                       | [ListPropertyConversationsRequest](../../models/operations/ListPropertyConversationsRequest.md) | :heavy_check_mark:                                                                              | The request object to use for the request.                                                      |

### Response

**[ListPropertyConversationsResponse](../../models/operations/ListPropertyConversationsResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listPropertyGuests

Returns a list of PropertyGuests. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="java" operationID="listPropertyGuests" method="get" path="/property/{connection_id}/guest" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListPropertyGuestsRequest;
import to.unified.unified_java_sdk.models.operations.ListPropertyGuestsResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListPropertyGuestsRequest req = ListPropertyGuestsRequest.builder()
                .connectionId("<id>")
                .build();

        ListPropertyGuestsResponse res = sdk.property().listPropertyGuests()
                .request(req)
                .call();

        if (res.propertyGuests().isPresent()) {
            System.out.println(res.propertyGuests().get());
        }
    }
}
```

### Parameters

| Parameter                                                                         | Type                                                                              | Required                                                                          | Description                                                                       |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `request`                                                                         | [ListPropertyGuestsRequest](../../models/operations/ListPropertyGuestsRequest.md) | :heavy_check_mark:                                                                | The request object to use for the request.                                        |

### Response

**[ListPropertyGuestsResponse](../../models/operations/ListPropertyGuestsResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listPropertyLeases

Returns a list of PropertyLeases. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="java" operationID="listPropertyLeases" method="get" path="/property/{connection_id}/lease" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListPropertyLeasesRequest;
import to.unified.unified_java_sdk.models.operations.ListPropertyLeasesResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListPropertyLeasesRequest req = ListPropertyLeasesRequest.builder()
                .connectionId("<id>")
                .build();

        ListPropertyLeasesResponse res = sdk.property().listPropertyLeases()
                .request(req)
                .call();

        if (res.propertyLeases().isPresent()) {
            System.out.println(res.propertyLeases().get());
        }
    }
}
```

### Parameters

| Parameter                                                                         | Type                                                                              | Required                                                                          | Description                                                                       |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `request`                                                                         | [ListPropertyLeasesRequest](../../models/operations/ListPropertyLeasesRequest.md) | :heavy_check_mark:                                                                | The request object to use for the request.                                        |

### Response

**[ListPropertyLeasesResponse](../../models/operations/ListPropertyLeasesResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listPropertyListings

Returns a list of PropertyListings. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="java" operationID="listPropertyListings" method="get" path="/property/{connection_id}/listing" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListPropertyListingsRequest;
import to.unified.unified_java_sdk.models.operations.ListPropertyListingsResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListPropertyListingsRequest req = ListPropertyListingsRequest.builder()
                .connectionId("<id>")
                .build();

        ListPropertyListingsResponse res = sdk.property().listPropertyListings()
                .request(req)
                .call();

        if (res.propertyListings().isPresent()) {
            System.out.println(res.propertyListings().get());
        }
    }
}
```

### Parameters

| Parameter                                                                             | Type                                                                                  | Required                                                                              | Description                                                                           |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `request`                                                                             | [ListPropertyListingsRequest](../../models/operations/ListPropertyListingsRequest.md) | :heavy_check_mark:                                                                    | The request object to use for the request.                                            |

### Response

**[ListPropertyListingsResponse](../../models/operations/ListPropertyListingsResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listPropertyPayments

Returns a list of PropertyPayments. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="java" operationID="listPropertyPayments" method="get" path="/property/{connection_id}/payment" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListPropertyPaymentsRequest;
import to.unified.unified_java_sdk.models.operations.ListPropertyPaymentsResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListPropertyPaymentsRequest req = ListPropertyPaymentsRequest.builder()
                .connectionId("<id>")
                .build();

        ListPropertyPaymentsResponse res = sdk.property().listPropertyPayments()
                .request(req)
                .call();

        if (res.propertyPayments().isPresent()) {
            System.out.println(res.propertyPayments().get());
        }
    }
}
```

### Parameters

| Parameter                                                                             | Type                                                                                  | Required                                                                              | Description                                                                           |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `request`                                                                             | [ListPropertyPaymentsRequest](../../models/operations/ListPropertyPaymentsRequest.md) | :heavy_check_mark:                                                                    | The request object to use for the request.                                            |

### Response

**[ListPropertyPaymentsResponse](../../models/operations/ListPropertyPaymentsResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listPropertyProspects

Returns a list of PropertyProspects. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="java" operationID="listPropertyProspects" method="get" path="/property/{connection_id}/prospect" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListPropertyProspectsRequest;
import to.unified.unified_java_sdk.models.operations.ListPropertyProspectsResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListPropertyProspectsRequest req = ListPropertyProspectsRequest.builder()
                .connectionId("<id>")
                .build();

        ListPropertyProspectsResponse res = sdk.property().listPropertyProspects()
                .request(req)
                .call();

        if (res.propertyProspects().isPresent()) {
            System.out.println(res.propertyProspects().get());
        }
    }
}
```

### Parameters

| Parameter                                                                               | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `request`                                                                               | [ListPropertyProspectsRequest](../../models/operations/ListPropertyProspectsRequest.md) | :heavy_check_mark:                                                                      | The request object to use for the request.                                              |

### Response

**[ListPropertyProspectsResponse](../../models/operations/ListPropertyProspectsResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listPropertyRateplans

Returns a list of PropertyRateplans. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="java" operationID="listPropertyRateplans" method="get" path="/property/{connection_id}/rateplan" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListPropertyRateplansRequest;
import to.unified.unified_java_sdk.models.operations.ListPropertyRateplansResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListPropertyRateplansRequest req = ListPropertyRateplansRequest.builder()
                .connectionId("<id>")
                .build();

        ListPropertyRateplansResponse res = sdk.property().listPropertyRateplans()
                .request(req)
                .call();

        if (res.propertyRateplans().isPresent()) {
            System.out.println(res.propertyRateplans().get());
        }
    }
}
```

### Parameters

| Parameter                                                                               | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `request`                                                                               | [ListPropertyRateplansRequest](../../models/operations/ListPropertyRateplansRequest.md) | :heavy_check_mark:                                                                      | The request object to use for the request.                                              |

### Response

**[ListPropertyRateplansResponse](../../models/operations/ListPropertyRateplansResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listPropertyReservations

Returns a list of PropertyReservations. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="java" operationID="listPropertyReservations" method="get" path="/property/{connection_id}/reservation" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListPropertyReservationsRequest;
import to.unified.unified_java_sdk.models.operations.ListPropertyReservationsResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListPropertyReservationsRequest req = ListPropertyReservationsRequest.builder()
                .connectionId("<id>")
                .build();

        ListPropertyReservationsResponse res = sdk.property().listPropertyReservations()
                .request(req)
                .call();

        if (res.propertyReservations().isPresent()) {
            System.out.println(res.propertyReservations().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                     | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `request`                                                                                     | [ListPropertyReservationsRequest](../../models/operations/ListPropertyReservationsRequest.md) | :heavy_check_mark:                                                                            | The request object to use for the request.                                                    |

### Response

**[ListPropertyReservationsResponse](../../models/operations/ListPropertyReservationsResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listPropertyResidents

Returns a list of PropertyResidents. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="java" operationID="listPropertyResidents" method="get" path="/property/{connection_id}/resident" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListPropertyResidentsRequest;
import to.unified.unified_java_sdk.models.operations.ListPropertyResidentsResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListPropertyResidentsRequest req = ListPropertyResidentsRequest.builder()
                .connectionId("<id>")
                .build();

        ListPropertyResidentsResponse res = sdk.property().listPropertyResidents()
                .request(req)
                .call();

        if (res.propertyResidents().isPresent()) {
            System.out.println(res.propertyResidents().get());
        }
    }
}
```

### Parameters

| Parameter                                                                               | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `request`                                                                               | [ListPropertyResidentsRequest](../../models/operations/ListPropertyResidentsRequest.md) | :heavy_check_mark:                                                                      | The request object to use for the request.                                              |

### Response

**[ListPropertyResidentsResponse](../../models/operations/ListPropertyResidentsResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listPropertyReviews

Returns a list of PropertyReviews. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="java" operationID="listPropertyReviews" method="get" path="/property/{connection_id}/review" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListPropertyReviewsRequest;
import to.unified.unified_java_sdk.models.operations.ListPropertyReviewsResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListPropertyReviewsRequest req = ListPropertyReviewsRequest.builder()
                .connectionId("<id>")
                .build();

        ListPropertyReviewsResponse res = sdk.property().listPropertyReviews()
                .request(req)
                .call();

        if (res.propertyReviews().isPresent()) {
            System.out.println(res.propertyReviews().get());
        }
    }
}
```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `request`                                                                           | [ListPropertyReviewsRequest](../../models/operations/ListPropertyReviewsRequest.md) | :heavy_check_mark:                                                                  | The request object to use for the request.                                          |

### Response

**[ListPropertyReviewsResponse](../../models/operations/ListPropertyReviewsResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listPropertyUnits

Returns a list of PropertyUnits. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="java" operationID="listPropertyUnits" method="get" path="/property/{connection_id}/unit" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListPropertyUnitsRequest;
import to.unified.unified_java_sdk.models.operations.ListPropertyUnitsResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListPropertyUnitsRequest req = ListPropertyUnitsRequest.builder()
                .connectionId("<id>")
                .build();

        ListPropertyUnitsResponse res = sdk.property().listPropertyUnits()
                .request(req)
                .call();

        if (res.propertyUnits().isPresent()) {
            System.out.println(res.propertyUnits().get());
        }
    }
}
```

### Parameters

| Parameter                                                                       | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `request`                                                                       | [ListPropertyUnitsRequest](../../models/operations/ListPropertyUnitsRequest.md) | :heavy_check_mark:                                                              | The request object to use for the request.                                      |

### Response

**[ListPropertyUnitsResponse](../../models/operations/ListPropertyUnitsResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listPropertyUnittypes

Returns a list of PropertyUnittypes. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="java" operationID="listPropertyUnittypes" method="get" path="/property/{connection_id}/unittype" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListPropertyUnittypesRequest;
import to.unified.unified_java_sdk.models.operations.ListPropertyUnittypesResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListPropertyUnittypesRequest req = ListPropertyUnittypesRequest.builder()
                .connectionId("<id>")
                .build();

        ListPropertyUnittypesResponse res = sdk.property().listPropertyUnittypes()
                .request(req)
                .call();

        if (res.propertyUnittypes().isPresent()) {
            System.out.println(res.propertyUnittypes().get());
        }
    }
}
```

### Parameters

| Parameter                                                                               | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `request`                                                                               | [ListPropertyUnittypesRequest](../../models/operations/ListPropertyUnittypesRequest.md) | :heavy_check_mark:                                                                      | The request object to use for the request.                                              |

### Response

**[ListPropertyUnittypesResponse](../../models/operations/ListPropertyUnittypesResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## listPropertyWorkorders

Returns a list of PropertyWorkorders. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="java" operationID="listPropertyWorkorders" method="get" path="/property/{connection_id}/workorder" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.ListPropertyWorkordersRequest;
import to.unified.unified_java_sdk.models.operations.ListPropertyWorkordersResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        ListPropertyWorkordersRequest req = ListPropertyWorkordersRequest.builder()
                .connectionId("<id>")
                .build();

        ListPropertyWorkordersResponse res = sdk.property().listPropertyWorkorders()
                .request(req)
                .call();

        if (res.propertyWorkorders().isPresent()) {
            System.out.println(res.propertyWorkorders().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [ListPropertyWorkordersRequest](../../models/operations/ListPropertyWorkordersRequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[ListPropertyWorkordersResponse](../../models/operations/ListPropertyWorkordersResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## patchAnalyticsProperty

Updates the AnalyticsProperty identified by `id`. Provide the unified AnalyticsProperty fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="patchAnalyticsProperty" method="patch" path="/analytics/{connection_id}/property/{id}" example="analytics_property" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.PatchAnalyticsPropertyRequest;
import to.unified.unified_java_sdk.models.operations.PatchAnalyticsPropertyResponse;
import to.unified.unified_java_sdk.models.shared.AnalyticsProperty;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        PatchAnalyticsPropertyRequest req = PatchAnalyticsPropertyRequest.builder()
                .analyticsProperty(AnalyticsProperty.builder()
                    .createdAt(OffsetDateTime.parse("2021-09-05T19:04:58.430Z"))
                    .currency("USD")
                    .id("7d3ed48f-fff6-4637-b348-cf178b148e1a")
                    .name("Graham - Glover")
                    .timezone("UTC")
                    .updatedAt(OffsetDateTime.parse("2021-09-15T03:37:34.665Z"))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        PatchAnalyticsPropertyResponse res = sdk.property().patchAnalyticsProperty()
                .request(req)
                .call();

        if (res.analyticsProperty().isPresent()) {
            System.out.println(res.analyticsProperty().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [PatchAnalyticsPropertyRequest](../../models/operations/PatchAnalyticsPropertyRequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[PatchAnalyticsPropertyResponse](../../models/operations/PatchAnalyticsPropertyResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## patchPropertyBuilding

Updates the PropertyBuilding identified by `id`. Provide the unified PropertyBuilding fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="patchPropertyBuilding" method="patch" path="/property/{connection_id}/building/{id}" example="property_building" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.PatchPropertyBuildingRequest;
import to.unified.unified_java_sdk.models.operations.PatchPropertyBuildingResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        PatchPropertyBuildingRequest req = PatchPropertyBuildingRequest.builder()
                .propertyBuilding(PropertyBuilding.builder()
                    .address(PropertyPropertyBuildingAddress.builder()
                        .address1("29067 West Street")
                        .city("West Noemy")
                        .country("United States")
                        .countryCode("US")
                        .postalCode("72912-3359")
                        .region("Arkansas")
                        .regionCode("NJ")
                        .build())
                    .createdAt(OffsetDateTime.parse("2023-05-07T18:53:59.761Z"))
                    .description("Auctus asporto deserunt uredo vae adsidue mollitia laboriosam temeritas cerno. Venustas maiores consectetur. Cito somnus provident.")
                    .emails(List.of(
                        PropertyEmail.builder()
                            .email("Nathan_Walter@gmail.com")
                            .type(PropertyEmailType.WORK)
                            .build()))
                    .id("f10fbbeb-7242-4e9d-9b2f-cda16e3c10c5")
                    .imageUrls(List.of(
                        "https://picsum.photos/seed/iKwTH/3933/54"))
                    .isActive(false)
                    .latitude(-57.9167)
                    .longitude(167.1389)
                    .metadata(List.of())
                    .name("Murphy Ways Lofts")
                    .telephones(List.of(
                        PropertyTelephone.builder()
                            .telephone("+19309710348")
                            .type(PropertyTelephoneType.WORK)
                            .build()))
                    .timezone("America/Los_Angeles")
                    .type(PropertyBuildingType.STUDENT)
                    .unitCount(132d)
                    .updatedAt(OffsetDateTime.parse("2026-10-06T14:51:23.260Z"))
                    .yearBuilt(1963d)
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        PatchPropertyBuildingResponse res = sdk.property().patchPropertyBuilding()
                .request(req)
                .call();

        if (res.propertyBuilding().isPresent()) {
            System.out.println(res.propertyBuilding().get());
        }
    }
}
```

### Parameters

| Parameter                                                                               | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `request`                                                                               | [PatchPropertyBuildingRequest](../../models/operations/PatchPropertyBuildingRequest.md) | :heavy_check_mark:                                                                      | The request object to use for the request.                                              |

### Response

**[PatchPropertyBuildingResponse](../../models/operations/PatchPropertyBuildingResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## patchPropertyCharge

Updates the PropertyCharge identified by `id`. Provide the unified PropertyCharge fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="patchPropertyCharge" method="patch" path="/property/{connection_id}/charge/{id}" example="property_charge" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.PatchPropertyChargeRequest;
import to.unified.unified_java_sdk.models.operations.PatchPropertyChargeResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        PatchPropertyChargeRequest req = PatchPropertyChargeRequest.builder()
                .propertyCharge(PropertyCharge.builder()
                    .balanceAmount(2174d)
                    .createdAt(OffsetDateTime.parse("2020-02-13T15:06:35.052Z"))
                    .currency("USD")
                    .dueAt(OffsetDateTime.parse("2023-06-13T08:54:02.758Z"))
                    .id("6af03ed4-7b00-4247-9c8a-17acd8dd99b0")
                    .isRecurring(true)
                    .metadata(List.of())
                    .name("Rent")
                    .postedAt(OffsetDateTime.parse("2023-06-13T08:54:02.758Z"))
                    .totalAmount(2174d)
                    .type(PropertyChargeType.RENT)
                    .updatedAt(OffsetDateTime.parse("2021-08-08T16:47:28.536Z"))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        PatchPropertyChargeResponse res = sdk.property().patchPropertyCharge()
                .request(req)
                .call();

        if (res.propertyCharge().isPresent()) {
            System.out.println(res.propertyCharge().get());
        }
    }
}
```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `request`                                                                           | [PatchPropertyChargeRequest](../../models/operations/PatchPropertyChargeRequest.md) | :heavy_check_mark:                                                                  | The request object to use for the request.                                          |

### Response

**[PatchPropertyChargeResponse](../../models/operations/PatchPropertyChargeResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## patchPropertyGuest

Updates the PropertyGuest identified by `id`. Provide the unified PropertyGuest fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="patchPropertyGuest" method="patch" path="/property/{connection_id}/guest/{id}" example="property_guest" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.PatchPropertyGuestRequest;
import to.unified.unified_java_sdk.models.operations.PatchPropertyGuestResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        PatchPropertyGuestRequest req = PatchPropertyGuestRequest.builder()
                .propertyGuest(PropertyGuest.builder()
                    .address(PropertyPropertyGuestAddress.builder()
                        .address1("5781 Jules Rest")
                        .city("Brandiborough")
                        .country("Uruguay")
                        .countryCode("IS")
                        .postalCode("29167")
                        .region("Mississippi")
                        .build())
                    .companyName("Hettinger - Lockman")
                    .createdAt(OffsetDateTime.parse("2021-10-17T05:59:05.070Z"))
                    .emails(List.of(
                        PropertyEmail.builder()
                            .email("ed.pacocha@icloud.com")
                            .type(PropertyEmailType.HOME)
                            .build()))
                    .firstName("Ed")
                    .id("96e19777-9b56-43df-b7d9-ff28624633e5")
                    .imageUrl("https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/48.jpg")
                    .language("es")
                    .lastName("Pacocha")
                    .metadata(List.of())
                    .name("Ed Pacocha")
                    .nationality("AW")
                    .notes("Officia cinis corrumpo conspergo delibero contra bos repellat.")
                    .telephones(List.of(
                        PropertyTelephone.builder()
                            .telephone("+14843285877")
                            .type(PropertyTelephoneType.MOBILE)
                            .build()))
                    .updatedAt(OffsetDateTime.parse("2025-08-11T12:33:49.330Z"))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        PatchPropertyGuestResponse res = sdk.property().patchPropertyGuest()
                .request(req)
                .call();

        if (res.propertyGuest().isPresent()) {
            System.out.println(res.propertyGuest().get());
        }
    }
}
```

### Parameters

| Parameter                                                                         | Type                                                                              | Required                                                                          | Description                                                                       |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `request`                                                                         | [PatchPropertyGuestRequest](../../models/operations/PatchPropertyGuestRequest.md) | :heavy_check_mark:                                                                | The request object to use for the request.                                        |

### Response

**[PatchPropertyGuestResponse](../../models/operations/PatchPropertyGuestResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## patchPropertyLease

Updates the PropertyLease identified by `id`. Provide the unified PropertyLease fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="patchPropertyLease" method="patch" path="/property/{connection_id}/lease/{id}" example="property_lease" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.PatchPropertyLeaseRequest;
import to.unified.unified_java_sdk.models.operations.PatchPropertyLeaseResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        PatchPropertyLeaseRequest req = PatchPropertyLeaseRequest.builder()
                .propertyLease(PropertyLease.builder()
                    .balanceAmount(0d)
                    .createdAt(OffsetDateTime.parse("2023-06-18T17:26:45.443Z"))
                    .currency("USD")
                    .endAt(OffsetDateTime.parse("2023-10-11T17:49:50.467Z"))
                    .id("8b6dd66c-004d-431e-acfd-4ce6b8c411c0")
                    .isMonthToMonth(true)
                    .metadata(List.of())
                    .moveInAt(OffsetDateTime.parse("2022-10-11T17:49:50.467Z"))
                    .notes("Ascisco aliquam vulariter brevis amissio.")
                    .rentAmount(974d)
                    .startAt(OffsetDateTime.parse("2022-10-11T17:49:50.467Z"))
                    .status(PropertyLeaseStatus.ACTIVE)
                    .updatedAt(OffsetDateTime.parse("2024-01-27T03:41:29.099Z"))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        PatchPropertyLeaseResponse res = sdk.property().patchPropertyLease()
                .request(req)
                .call();

        if (res.propertyLease().isPresent()) {
            System.out.println(res.propertyLease().get());
        }
    }
}
```

### Parameters

| Parameter                                                                         | Type                                                                              | Required                                                                          | Description                                                                       |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `request`                                                                         | [PatchPropertyLeaseRequest](../../models/operations/PatchPropertyLeaseRequest.md) | :heavy_check_mark:                                                                | The request object to use for the request.                                        |

### Response

**[PatchPropertyLeaseResponse](../../models/operations/PatchPropertyLeaseResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## patchPropertyListing

Updates the PropertyListing identified by `id`. Provide the unified PropertyListing fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="patchPropertyListing" method="patch" path="/property/{connection_id}/listing/{id}" example="property_listing" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.PatchPropertyListingRequest;
import to.unified.unified_java_sdk.models.operations.PatchPropertyListingResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        PatchPropertyListingRequest req = PatchPropertyListingRequest.builder()
                .propertyListing(PropertyListing.builder()
                    .address(PropertyPropertyListingAddress.builder()
                        .address1("7424 1st Avenue")
                        .city("Porterville")
                        .country("United States")
                        .countryCode("US")
                        .postalCode("95594-3059")
                        .region("Louisiana")
                        .regionCode("ID")
                        .build())
                    .amenities(List.of(
                        "Wifi",
                        "Kitchen",
                        "Free parking"))
                    .bathrooms(1d)
                    .bedrooms(4d)
                    .beds(8d)
                    .channels(List.of(
                        PropertyChannel.builder()
                            .name("Booking.com")
                            .webUrl("https://gentle-flat.name")
                            .build()))
                    .checkInEndTime("22:00")
                    .checkInStartTime("15:00")
                    .checkOutTime("11:00")
                    .cleaningFeeAmount(134d)
                    .createdAt(OffsetDateTime.parse("2021-01-08T09:27:35.485Z"))
                    .currency("USD")
                    .description("Cruentus demoror censura caveo sponte statim. Cursim angulus arbitro barba summopere subnecto curto vulticulus comparo surgo. Carmen deputo defluo abscido conatus arbustum sequi abbas complectus demum.")
                    .houseRules("No smoking. No parties or events.")
                    .id("cc4dcf6b-02b4-410a-be37-7a64ee6df2cf")
                    .imageUrls(List.of(
                        "https://picsum.photos/seed/cCdY57x3Vw/2822/2061",
                        "https://picsum.photos/seed/nH6zsBCr/1004/2259"))
                    .latitude(-73.4369)
                    .longitude(97.314)
                    .maxNights(15d)
                    .maxOccupancy(5d)
                    .metadata(List.of())
                    .minNights(1d)
                    .name("ironclad Loft")
                    .rating(4.9)
                    .reviewCount(343d)
                    .startPriceAmount(470d)
                    .timezone("America/Los_Angeles")
                    .type(PropertyListingType.ROOM)
                    .updatedAt(OffsetDateTime.parse("2026-10-28T10:04:29.962Z"))
                    .webUrl("https://oval-junior.info")
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        PatchPropertyListingResponse res = sdk.property().patchPropertyListing()
                .request(req)
                .call();

        if (res.propertyListing().isPresent()) {
            System.out.println(res.propertyListing().get());
        }
    }
}
```

### Parameters

| Parameter                                                                             | Type                                                                                  | Required                                                                              | Description                                                                           |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `request`                                                                             | [PatchPropertyListingRequest](../../models/operations/PatchPropertyListingRequest.md) | :heavy_check_mark:                                                                    | The request object to use for the request.                                            |

### Response

**[PatchPropertyListingResponse](../../models/operations/PatchPropertyListingResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## patchPropertyPayment

Updates the PropertyPayment identified by `id`. Provide the unified PropertyPayment fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="patchPropertyPayment" method="patch" path="/property/{connection_id}/payment/{id}" example="property_payment" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.PatchPropertyPaymentRequest;
import to.unified.unified_java_sdk.models.operations.PatchPropertyPaymentResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        PatchPropertyPaymentRequest req = PatchPropertyPaymentRequest.builder()
                .propertyPayment(PropertyPayment.builder()
                    .createdAt(OffsetDateTime.parse("2021-04-12T17:20:54.352Z"))
                    .currency("USD")
                    .id("d4656018-31d0-44ad-8f0e-414d4f493b08")
                    .metadata(List.of())
                    .method(Method.DEBIT_CARD)
                    .notes("Velum sequi sumptus acquiro totus cruciamentum conscendo dolor cruciamentum.")
                    .paidAt(OffsetDateTime.parse("2023-12-18T07:11:07.579Z"))
                    .status(PropertyPaymentStatus.OTHER)
                    .totalAmount(4484d)
                    .updatedAt(OffsetDateTime.parse("2021-12-23T23:00:47.020Z"))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        PatchPropertyPaymentResponse res = sdk.property().patchPropertyPayment()
                .request(req)
                .call();

        if (res.propertyPayment().isPresent()) {
            System.out.println(res.propertyPayment().get());
        }
    }
}
```

### Parameters

| Parameter                                                                             | Type                                                                                  | Required                                                                              | Description                                                                           |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `request`                                                                             | [PatchPropertyPaymentRequest](../../models/operations/PatchPropertyPaymentRequest.md) | :heavy_check_mark:                                                                    | The request object to use for the request.                                            |

### Response

**[PatchPropertyPaymentResponse](../../models/operations/PatchPropertyPaymentResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## patchPropertyProspect

Updates the PropertyProspect identified by `id`. Provide the unified PropertyProspect fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="patchPropertyProspect" method="patch" path="/property/{connection_id}/prospect/{id}" example="property_prospect" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.PatchPropertyProspectRequest;
import to.unified.unified_java_sdk.models.operations.PatchPropertyProspectResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        PatchPropertyProspectRequest req = PatchPropertyProspectRequest.builder()
                .propertyProspect(PropertyProspect.builder()
                    .createdAt(OffsetDateTime.parse("2020-10-31T22:28:29.008Z"))
                    .currency("USD")
                    .desiredMoveInAt(OffsetDateTime.parse("2024-01-28T11:44:15.995Z"))
                    .emails(List.of(
                        PropertyEmail.builder()
                            .email("kristian.howe@outlook.com")
                            .type(PropertyEmailType.HOME)
                            .build()))
                    .firstName("Kristian")
                    .id("69084f82-88c1-410a-b777-d7d2cadf7300")
                    .lastName("Howe")
                    .maxRentAmount(1113d)
                    .metadata(List.of())
                    .name("Kristian Howe")
                    .source("Walk-in")
                    .status(PropertyProspectStatus.LEASED)
                    .telephones(List.of(
                        PropertyTelephone.builder()
                            .telephone("+12616412510")
                            .type(PropertyTelephoneType.MOBILE)
                            .build()))
                    .updatedAt(OffsetDateTime.parse("2026-11-16T15:34:52.522Z"))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        PatchPropertyProspectResponse res = sdk.property().patchPropertyProspect()
                .request(req)
                .call();

        if (res.propertyProspect().isPresent()) {
            System.out.println(res.propertyProspect().get());
        }
    }
}
```

### Parameters

| Parameter                                                                               | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `request`                                                                               | [PatchPropertyProspectRequest](../../models/operations/PatchPropertyProspectRequest.md) | :heavy_check_mark:                                                                      | The request object to use for the request.                                              |

### Response

**[PatchPropertyProspectResponse](../../models/operations/PatchPropertyProspectResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## patchPropertyReservation

Updates the PropertyReservation identified by `id`. Provide the unified PropertyReservation fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="patchPropertyReservation" method="patch" path="/property/{connection_id}/reservation/{id}" example="property_reservation" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.PatchPropertyReservationRequest;
import to.unified.unified_java_sdk.models.operations.PatchPropertyReservationResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        PatchPropertyReservationRequest req = PatchPropertyReservationRequest.builder()
                .propertyReservation(PropertyReservation.builder()
                    .adults(4d)
                    .balanceAmount(2181.6)
                    .children(2d)
                    .confirmationCode("TDDQ88ZYCY")
                    .createdAt(OffsetDateTime.parse("2022-06-03T01:40:03.655Z"))
                    .currency("USD")
                    .endAt(OffsetDateTime.parse("2022-10-06T17:17:08.838Z"))
                    .estimatedDepartureTime("10:00")
                    .guestEmail("mariam.metz@hotmail.com")
                    .guestName("Mariam Metz")
                    .guests(6d)
                    .id("0d0e4ea9-fde4-4fb0-92ee-86b55393d498")
                    .lineItems(List.of(
                        PropertyLineitem.builder()
                            .amount(1980d)
                            .description("11 nights")
                            .isMandatory(true)
                            .name("Accommodation")
                            .type(PropertyLineitemType.BASE)
                            .build(),
                        PropertyLineitem.builder()
                            .amount(162d)
                            .isMandatory(true)
                            .name("Cleaning fee")
                            .type(PropertyLineitemType.FEE)
                            .build(),
                        PropertyLineitem.builder()
                            .amount(237.6)
                            .isMandatory(true)
                            .name("Lodging tax")
                            .type(PropertyLineitemType.TAX)
                            .build(),
                        PropertyLineitem.builder()
                            .amount(-198d)
                            .isMandatory(false)
                            .name("Weekly discount")
                            .type(PropertyLineitemType.DISCOUNT)
                            .build()))
                    .metadata(List.of())
                    .nights(11d)
                    .notes("Volva quas trepide vae earum temptatio tertius dedico adfectus veniam.")
                    .paidAmount(0d)
                    .pets(1d)
                    .source("Vrbo")
                    .startAt(OffsetDateTime.parse("2022-09-25T17:17:08.838Z"))
                    .status(PropertyReservationStatus.PENDING)
                    .totalAmount(2181.6)
                    .updatedAt(OffsetDateTime.parse("2022-11-21T21:53:08.014Z"))
                    .webUrl("https://winged-lox.name/")
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        PatchPropertyReservationResponse res = sdk.property().patchPropertyReservation()
                .request(req)
                .call();

        if (res.propertyReservation().isPresent()) {
            System.out.println(res.propertyReservation().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                     | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `request`                                                                                     | [PatchPropertyReservationRequest](../../models/operations/PatchPropertyReservationRequest.md) | :heavy_check_mark:                                                                            | The request object to use for the request.                                                    |

### Response

**[PatchPropertyReservationResponse](../../models/operations/PatchPropertyReservationResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## patchPropertyResident

Updates the PropertyResident identified by `id`. Provide the unified PropertyResident fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="patchPropertyResident" method="patch" path="/property/{connection_id}/resident/{id}" example="property_resident" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.PatchPropertyResidentRequest;
import to.unified.unified_java_sdk.models.operations.PatchPropertyResidentResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        PatchPropertyResidentRequest req = PatchPropertyResidentRequest.builder()
                .propertyResident(PropertyResident.builder()
                    .balanceAmount(1150d)
                    .createdAt(OffsetDateTime.parse("2020-07-09T03:49:17.269Z"))
                    .currency("USD")
                    .emails(List.of(
                        PropertyEmail.builder()
                            .email("sallie.daniel@hotmail.com")
                            .type(PropertyEmailType.HOME)
                            .build()))
                    .firstName("Sallie")
                    .id("0ef1c5b7-cacf-4c93-b0d0-98418d04d609")
                    .lastName("Daniel")
                    .metadata(List.of())
                    .moveInAt(OffsetDateTime.parse("2022-12-15T17:17:10.101Z"))
                    .name("Sallie Daniel")
                    .notes("Ait canto arguo optio ventus adiuvo odio abeo.")
                    .status(PropertyResidentStatus.OTHER)
                    .telephones(List.of(
                        PropertyTelephone.builder()
                            .telephone("+13365370073")
                            .type(PropertyTelephoneType.MOBILE)
                            .build()))
                    .type(PropertyResidentType.CO_RESIDENT)
                    .updatedAt(OffsetDateTime.parse("2022-01-01T10:04:54.268Z"))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        PatchPropertyResidentResponse res = sdk.property().patchPropertyResident()
                .request(req)
                .call();

        if (res.propertyResident().isPresent()) {
            System.out.println(res.propertyResident().get());
        }
    }
}
```

### Parameters

| Parameter                                                                               | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `request`                                                                               | [PatchPropertyResidentRequest](../../models/operations/PatchPropertyResidentRequest.md) | :heavy_check_mark:                                                                      | The request object to use for the request.                                              |

### Response

**[PatchPropertyResidentResponse](../../models/operations/PatchPropertyResidentResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## patchPropertyReview

Updates the PropertyReview identified by `id`. Provide the unified PropertyReview fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="patchPropertyReview" method="patch" path="/property/{connection_id}/review/{id}" example="property_review" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.PatchPropertyReviewRequest;
import to.unified.unified_java_sdk.models.operations.PatchPropertyReviewResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        PatchPropertyReviewRequest req = PatchPropertyReviewRequest.builder()
                .propertyReview(PropertyReview.builder()
                    .authorName("Hilma Volkman")
                    .categoryRatings(List.of(
                        PropertyCategoryrating.builder()
                            .category(PropertyCategoryratingCategory.CLEANLINESS)
                            .comment("Sum blanditiis terreo adinventitias capitulus dolorem verus studio voluptates temperantia.")
                            .rating(5d)
                            .build(),
                        PropertyCategoryrating.builder()
                            .category(PropertyCategoryratingCategory.ACCURACY)
                            .comment("Avarus caelum curvo utor odit arcesso quisquam.")
                            .rating(4d)
                            .build(),
                        PropertyCategoryrating.builder()
                            .category(PropertyCategoryratingCategory.COMMUNICATION)
                            .rating(1d)
                            .build(),
                        PropertyCategoryrating.builder()
                            .category(PropertyCategoryratingCategory.CHECKIN)
                            .rating(1d)
                            .build(),
                        PropertyCategoryrating.builder()
                            .category(PropertyCategoryratingCategory.LOCATION)
                            .rating(2d)
                            .build(),
                        PropertyCategoryrating.builder()
                            .category(PropertyCategoryratingCategory.VALUE)
                            .comment("Iusto artificiose odit nemo sui.")
                            .rating(5d)
                            .build()))
                    .content("Attonbitus comitatus auditor. Tergo nostrum deleo vomica comprehendo tertius summopere. Apparatus incidunt tabula pauci confido colo fugiat umquam perferendis amitto.")
                    .createdAt(OffsetDateTime.parse("2022-10-17T11:17:07.682Z"))
                    .id("0dfe5847-fc00-4809-8f93-a1587239c277")
                    .isPublic(true)
                    .metadata(List.of())
                    .privateFeedback("Patria stella magni.")
                    .rating(3d)
                    .source("Airbnb")
                    .updatedAt(OffsetDateTime.parse("2026-04-03T03:45:09.298Z"))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        PatchPropertyReviewResponse res = sdk.property().patchPropertyReview()
                .request(req)
                .call();

        if (res.propertyReview().isPresent()) {
            System.out.println(res.propertyReview().get());
        }
    }
}
```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `request`                                                                           | [PatchPropertyReviewRequest](../../models/operations/PatchPropertyReviewRequest.md) | :heavy_check_mark:                                                                  | The request object to use for the request.                                          |

### Response

**[PatchPropertyReviewResponse](../../models/operations/PatchPropertyReviewResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## patchPropertyUnit

Updates the PropertyUnit identified by `id`. Provide the unified PropertyUnit fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="patchPropertyUnit" method="patch" path="/property/{connection_id}/unit/{id}" example="property_unit" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.PatchPropertyUnitRequest;
import to.unified.unified_java_sdk.models.operations.PatchPropertyUnitResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        PatchPropertyUnitRequest req = PatchPropertyUnitRequest.builder()
                .propertyUnit(PropertyUnit.builder()
                    .amenities(List.of(
                        "Dishwasher",
                        "In-unit laundry",
                        "Balcony"))
                    .bathrooms(3d)
                    .bedrooms(2d)
                    .createdAt(OffsetDateTime.parse("2022-05-30T23:01:41.452Z"))
                    .currency("USD")
                    .description("Conqueror optio vix fuga voveo.")
                    .floor("2")
                    .id("8268caab-f94b-4fd9-a809-46d436ea1e57")
                    .imageUrls(List.of())
                    .isAvailable(false)
                    .marketRentAmount(3829d)
                    .metadata(List.of())
                    .name("1946")
                    .squareFeet(598d)
                    .status(PropertyUnitStatus.UNAVAILABLE)
                    .updatedAt(OffsetDateTime.parse("2026-04-26T01:28:07.500Z"))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        PatchPropertyUnitResponse res = sdk.property().patchPropertyUnit()
                .request(req)
                .call();

        if (res.propertyUnit().isPresent()) {
            System.out.println(res.propertyUnit().get());
        }
    }
}
```

### Parameters

| Parameter                                                                       | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `request`                                                                       | [PatchPropertyUnitRequest](../../models/operations/PatchPropertyUnitRequest.md) | :heavy_check_mark:                                                              | The request object to use for the request.                                      |

### Response

**[PatchPropertyUnitResponse](../../models/operations/PatchPropertyUnitResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## patchPropertyWorkorder

Updates the PropertyWorkorder identified by `id`. Provide the unified PropertyWorkorder fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="patchPropertyWorkorder" method="patch" path="/property/{connection_id}/workorder/{id}" example="property_workorder" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.PatchPropertyWorkorderRequest;
import to.unified.unified_java_sdk.models.operations.PatchPropertyWorkorderResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        PatchPropertyWorkorderRequest req = PatchPropertyWorkorderRequest.builder()
                .propertyWorkorder(PropertyWorkorder.builder()
                    .category("General")
                    .completedAt(OffsetDateTime.parse("2021-12-16T00:43:28.217Z"))
                    .costAmount(1363d)
                    .createdAt(OffsetDateTime.parse("2020-02-29T13:01:14.602Z"))
                    .currency("USD")
                    .description("Substantia confido accommodo verumtamen valetudo numquam.")
                    .dueAt(OffsetDateTime.parse("2024-01-05T21:50:39.334Z"))
                    .id("323448ab-eca8-4bf4-a05d-7f27800a8f85")
                    .isEntryPermitted(false)
                    .metadata(List.of())
                    .name("Broken dishwasher")
                    .priority(Priority.HIGH)
                    .scheduledAt(OffsetDateTime.parse("2024-01-02T03:43:37.840Z"))
                    .status(PropertyWorkorderStatus.COMPLETED)
                    .updatedAt(OffsetDateTime.parse("2020-11-29T05:03:16.053Z"))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        PatchPropertyWorkorderResponse res = sdk.property().patchPropertyWorkorder()
                .request(req)
                .call();

        if (res.propertyWorkorder().isPresent()) {
            System.out.println(res.propertyWorkorder().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [PatchPropertyWorkorderRequest](../../models/operations/PatchPropertyWorkorderRequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[PatchPropertyWorkorderResponse](../../models/operations/PatchPropertyWorkorderResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## removeAnalyticsProperty

Deletes the AnalyticsProperty identified by `id`.

### Example Usage

<!-- UsageSnippet language="java" operationID="removeAnalyticsProperty" method="delete" path="/analytics/{connection_id}/property/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.RemoveAnalyticsPropertyRequest;
import to.unified.unified_java_sdk.models.operations.RemoveAnalyticsPropertyResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        RemoveAnalyticsPropertyRequest req = RemoveAnalyticsPropertyRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        RemoveAnalyticsPropertyResponse res = sdk.property().removeAnalyticsProperty()
                .request(req)
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                                   | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `request`                                                                                   | [RemoveAnalyticsPropertyRequest](../../models/operations/RemoveAnalyticsPropertyRequest.md) | :heavy_check_mark:                                                                          | The request object to use for the request.                                                  |

### Response

**[RemoveAnalyticsPropertyResponse](../../models/operations/RemoveAnalyticsPropertyResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## removePropertyBuilding

Deletes the PropertyBuilding identified by `id`.

### Example Usage

<!-- UsageSnippet language="java" operationID="removePropertyBuilding" method="delete" path="/property/{connection_id}/building/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.RemovePropertyBuildingRequest;
import to.unified.unified_java_sdk.models.operations.RemovePropertyBuildingResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        RemovePropertyBuildingRequest req = RemovePropertyBuildingRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        RemovePropertyBuildingResponse res = sdk.property().removePropertyBuilding()
                .request(req)
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [RemovePropertyBuildingRequest](../../models/operations/RemovePropertyBuildingRequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[RemovePropertyBuildingResponse](../../models/operations/RemovePropertyBuildingResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## removePropertyCharge

Deletes the PropertyCharge identified by `id`.

### Example Usage

<!-- UsageSnippet language="java" operationID="removePropertyCharge" method="delete" path="/property/{connection_id}/charge/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.RemovePropertyChargeRequest;
import to.unified.unified_java_sdk.models.operations.RemovePropertyChargeResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        RemovePropertyChargeRequest req = RemovePropertyChargeRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        RemovePropertyChargeResponse res = sdk.property().removePropertyCharge()
                .request(req)
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                             | Type                                                                                  | Required                                                                              | Description                                                                           |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `request`                                                                             | [RemovePropertyChargeRequest](../../models/operations/RemovePropertyChargeRequest.md) | :heavy_check_mark:                                                                    | The request object to use for the request.                                            |

### Response

**[RemovePropertyChargeResponse](../../models/operations/RemovePropertyChargeResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## removePropertyGuest

Deletes the PropertyGuest identified by `id`.

### Example Usage

<!-- UsageSnippet language="java" operationID="removePropertyGuest" method="delete" path="/property/{connection_id}/guest/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.RemovePropertyGuestRequest;
import to.unified.unified_java_sdk.models.operations.RemovePropertyGuestResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        RemovePropertyGuestRequest req = RemovePropertyGuestRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        RemovePropertyGuestResponse res = sdk.property().removePropertyGuest()
                .request(req)
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `request`                                                                           | [RemovePropertyGuestRequest](../../models/operations/RemovePropertyGuestRequest.md) | :heavy_check_mark:                                                                  | The request object to use for the request.                                          |

### Response

**[RemovePropertyGuestResponse](../../models/operations/RemovePropertyGuestResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## removePropertyLease

Deletes the PropertyLease identified by `id`.

### Example Usage

<!-- UsageSnippet language="java" operationID="removePropertyLease" method="delete" path="/property/{connection_id}/lease/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.RemovePropertyLeaseRequest;
import to.unified.unified_java_sdk.models.operations.RemovePropertyLeaseResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        RemovePropertyLeaseRequest req = RemovePropertyLeaseRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        RemovePropertyLeaseResponse res = sdk.property().removePropertyLease()
                .request(req)
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `request`                                                                           | [RemovePropertyLeaseRequest](../../models/operations/RemovePropertyLeaseRequest.md) | :heavy_check_mark:                                                                  | The request object to use for the request.                                          |

### Response

**[RemovePropertyLeaseResponse](../../models/operations/RemovePropertyLeaseResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## removePropertyListing

Deletes the PropertyListing identified by `id`.

### Example Usage

<!-- UsageSnippet language="java" operationID="removePropertyListing" method="delete" path="/property/{connection_id}/listing/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.RemovePropertyListingRequest;
import to.unified.unified_java_sdk.models.operations.RemovePropertyListingResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        RemovePropertyListingRequest req = RemovePropertyListingRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        RemovePropertyListingResponse res = sdk.property().removePropertyListing()
                .request(req)
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                               | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `request`                                                                               | [RemovePropertyListingRequest](../../models/operations/RemovePropertyListingRequest.md) | :heavy_check_mark:                                                                      | The request object to use for the request.                                              |

### Response

**[RemovePropertyListingResponse](../../models/operations/RemovePropertyListingResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## removePropertyPayment

Deletes the PropertyPayment identified by `id`.

### Example Usage

<!-- UsageSnippet language="java" operationID="removePropertyPayment" method="delete" path="/property/{connection_id}/payment/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.RemovePropertyPaymentRequest;
import to.unified.unified_java_sdk.models.operations.RemovePropertyPaymentResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        RemovePropertyPaymentRequest req = RemovePropertyPaymentRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        RemovePropertyPaymentResponse res = sdk.property().removePropertyPayment()
                .request(req)
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                               | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `request`                                                                               | [RemovePropertyPaymentRequest](../../models/operations/RemovePropertyPaymentRequest.md) | :heavy_check_mark:                                                                      | The request object to use for the request.                                              |

### Response

**[RemovePropertyPaymentResponse](../../models/operations/RemovePropertyPaymentResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## removePropertyProspect

Deletes the PropertyProspect identified by `id`.

### Example Usage

<!-- UsageSnippet language="java" operationID="removePropertyProspect" method="delete" path="/property/{connection_id}/prospect/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.RemovePropertyProspectRequest;
import to.unified.unified_java_sdk.models.operations.RemovePropertyProspectResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        RemovePropertyProspectRequest req = RemovePropertyProspectRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        RemovePropertyProspectResponse res = sdk.property().removePropertyProspect()
                .request(req)
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [RemovePropertyProspectRequest](../../models/operations/RemovePropertyProspectRequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[RemovePropertyProspectResponse](../../models/operations/RemovePropertyProspectResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## removePropertyReservation

Deletes the PropertyReservation identified by `id`.

### Example Usage

<!-- UsageSnippet language="java" operationID="removePropertyReservation" method="delete" path="/property/{connection_id}/reservation/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.RemovePropertyReservationRequest;
import to.unified.unified_java_sdk.models.operations.RemovePropertyReservationResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        RemovePropertyReservationRequest req = RemovePropertyReservationRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        RemovePropertyReservationResponse res = sdk.property().removePropertyReservation()
                .request(req)
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                                       | Type                                                                                            | Required                                                                                        | Description                                                                                     |
| ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `request`                                                                                       | [RemovePropertyReservationRequest](../../models/operations/RemovePropertyReservationRequest.md) | :heavy_check_mark:                                                                              | The request object to use for the request.                                                      |

### Response

**[RemovePropertyReservationResponse](../../models/operations/RemovePropertyReservationResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## removePropertyResident

Deletes the PropertyResident identified by `id`.

### Example Usage

<!-- UsageSnippet language="java" operationID="removePropertyResident" method="delete" path="/property/{connection_id}/resident/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.RemovePropertyResidentRequest;
import to.unified.unified_java_sdk.models.operations.RemovePropertyResidentResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        RemovePropertyResidentRequest req = RemovePropertyResidentRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        RemovePropertyResidentResponse res = sdk.property().removePropertyResident()
                .request(req)
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [RemovePropertyResidentRequest](../../models/operations/RemovePropertyResidentRequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[RemovePropertyResidentResponse](../../models/operations/RemovePropertyResidentResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## removePropertyUnit

Deletes the PropertyUnit identified by `id`.

### Example Usage

<!-- UsageSnippet language="java" operationID="removePropertyUnit" method="delete" path="/property/{connection_id}/unit/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.RemovePropertyUnitRequest;
import to.unified.unified_java_sdk.models.operations.RemovePropertyUnitResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        RemovePropertyUnitRequest req = RemovePropertyUnitRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        RemovePropertyUnitResponse res = sdk.property().removePropertyUnit()
                .request(req)
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                         | Type                                                                              | Required                                                                          | Description                                                                       |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `request`                                                                         | [RemovePropertyUnitRequest](../../models/operations/RemovePropertyUnitRequest.md) | :heavy_check_mark:                                                                | The request object to use for the request.                                        |

### Response

**[RemovePropertyUnitResponse](../../models/operations/RemovePropertyUnitResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## removePropertyWorkorder

Deletes the PropertyWorkorder identified by `id`.

### Example Usage

<!-- UsageSnippet language="java" operationID="removePropertyWorkorder" method="delete" path="/property/{connection_id}/workorder/{id}" -->
```java
package hello.world;

import java.lang.Exception;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.RemovePropertyWorkorderRequest;
import to.unified.unified_java_sdk.models.operations.RemovePropertyWorkorderResponse;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        RemovePropertyWorkorderRequest req = RemovePropertyWorkorderRequest.builder()
                .connectionId("<id>")
                .id("<id>")
                .build();

        RemovePropertyWorkorderResponse res = sdk.property().removePropertyWorkorder()
                .request(req)
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                                                                                   | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `request`                                                                                   | [RemovePropertyWorkorderRequest](../../models/operations/RemovePropertyWorkorderRequest.md) | :heavy_check_mark:                                                                          | The request object to use for the request.                                                  |

### Response

**[RemovePropertyWorkorderResponse](../../models/operations/RemovePropertyWorkorderResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## updateAnalyticsProperty

Updates the AnalyticsProperty identified by `id`. Provide the unified AnalyticsProperty fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="updateAnalyticsProperty" method="put" path="/analytics/{connection_id}/property/{id}" example="analytics_property" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.UpdateAnalyticsPropertyRequest;
import to.unified.unified_java_sdk.models.operations.UpdateAnalyticsPropertyResponse;
import to.unified.unified_java_sdk.models.shared.AnalyticsProperty;
import to.unified.unified_java_sdk.models.shared.Security;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        UpdateAnalyticsPropertyRequest req = UpdateAnalyticsPropertyRequest.builder()
                .analyticsProperty(AnalyticsProperty.builder()
                    .createdAt(OffsetDateTime.parse("2021-09-05T19:04:58.430Z"))
                    .currency("USD")
                    .id("7d3ed48f-fff6-4637-b348-cf178b148e1a")
                    .name("Graham - Glover")
                    .timezone("UTC")
                    .updatedAt(OffsetDateTime.parse("2021-09-15T03:37:34.665Z"))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        UpdateAnalyticsPropertyResponse res = sdk.property().updateAnalyticsProperty()
                .request(req)
                .call();

        if (res.analyticsProperty().isPresent()) {
            System.out.println(res.analyticsProperty().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                   | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `request`                                                                                   | [UpdateAnalyticsPropertyRequest](../../models/operations/UpdateAnalyticsPropertyRequest.md) | :heavy_check_mark:                                                                          | The request object to use for the request.                                                  |

### Response

**[UpdateAnalyticsPropertyResponse](../../models/operations/UpdateAnalyticsPropertyResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## updatePropertyBuilding

Updates the PropertyBuilding identified by `id`. Provide the unified PropertyBuilding fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="updatePropertyBuilding" method="put" path="/property/{connection_id}/building/{id}" example="property_building" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.UpdatePropertyBuildingRequest;
import to.unified.unified_java_sdk.models.operations.UpdatePropertyBuildingResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        UpdatePropertyBuildingRequest req = UpdatePropertyBuildingRequest.builder()
                .propertyBuilding(PropertyBuilding.builder()
                    .address(PropertyPropertyBuildingAddress.builder()
                        .address1("29067 West Street")
                        .city("West Noemy")
                        .country("United States")
                        .countryCode("US")
                        .postalCode("72912-3359")
                        .region("Arkansas")
                        .regionCode("NJ")
                        .build())
                    .createdAt(OffsetDateTime.parse("2023-05-07T18:53:59.761Z"))
                    .description("Auctus asporto deserunt uredo vae adsidue mollitia laboriosam temeritas cerno. Venustas maiores consectetur. Cito somnus provident.")
                    .emails(List.of(
                        PropertyEmail.builder()
                            .email("Nathan_Walter@gmail.com")
                            .type(PropertyEmailType.WORK)
                            .build()))
                    .id("f10fbbeb-7242-4e9d-9b2f-cda16e3c10c5")
                    .imageUrls(List.of(
                        "https://picsum.photos/seed/iKwTH/3933/54"))
                    .isActive(false)
                    .latitude(-57.9167)
                    .longitude(167.1389)
                    .metadata(List.of())
                    .name("Murphy Ways Lofts")
                    .telephones(List.of(
                        PropertyTelephone.builder()
                            .telephone("+19309710348")
                            .type(PropertyTelephoneType.WORK)
                            .build()))
                    .timezone("America/Los_Angeles")
                    .type(PropertyBuildingType.STUDENT)
                    .unitCount(132d)
                    .updatedAt(OffsetDateTime.parse("2026-10-06T14:51:23.260Z"))
                    .yearBuilt(1963d)
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        UpdatePropertyBuildingResponse res = sdk.property().updatePropertyBuilding()
                .request(req)
                .call();

        if (res.propertyBuilding().isPresent()) {
            System.out.println(res.propertyBuilding().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [UpdatePropertyBuildingRequest](../../models/operations/UpdatePropertyBuildingRequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[UpdatePropertyBuildingResponse](../../models/operations/UpdatePropertyBuildingResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## updatePropertyCharge

Updates the PropertyCharge identified by `id`. Provide the unified PropertyCharge fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="updatePropertyCharge" method="put" path="/property/{connection_id}/charge/{id}" example="property_charge" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.UpdatePropertyChargeRequest;
import to.unified.unified_java_sdk.models.operations.UpdatePropertyChargeResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        UpdatePropertyChargeRequest req = UpdatePropertyChargeRequest.builder()
                .propertyCharge(PropertyCharge.builder()
                    .balanceAmount(2174d)
                    .createdAt(OffsetDateTime.parse("2020-02-13T15:06:35.052Z"))
                    .currency("USD")
                    .dueAt(OffsetDateTime.parse("2023-06-13T08:54:02.758Z"))
                    .id("6af03ed4-7b00-4247-9c8a-17acd8dd99b0")
                    .isRecurring(true)
                    .metadata(List.of())
                    .name("Rent")
                    .postedAt(OffsetDateTime.parse("2023-06-13T08:54:02.758Z"))
                    .totalAmount(2174d)
                    .type(PropertyChargeType.RENT)
                    .updatedAt(OffsetDateTime.parse("2021-08-08T16:47:28.536Z"))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        UpdatePropertyChargeResponse res = sdk.property().updatePropertyCharge()
                .request(req)
                .call();

        if (res.propertyCharge().isPresent()) {
            System.out.println(res.propertyCharge().get());
        }
    }
}
```

### Parameters

| Parameter                                                                             | Type                                                                                  | Required                                                                              | Description                                                                           |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `request`                                                                             | [UpdatePropertyChargeRequest](../../models/operations/UpdatePropertyChargeRequest.md) | :heavy_check_mark:                                                                    | The request object to use for the request.                                            |

### Response

**[UpdatePropertyChargeResponse](../../models/operations/UpdatePropertyChargeResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## updatePropertyGuest

Updates the PropertyGuest identified by `id`. Provide the unified PropertyGuest fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="updatePropertyGuest" method="put" path="/property/{connection_id}/guest/{id}" example="property_guest" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.UpdatePropertyGuestRequest;
import to.unified.unified_java_sdk.models.operations.UpdatePropertyGuestResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        UpdatePropertyGuestRequest req = UpdatePropertyGuestRequest.builder()
                .propertyGuest(PropertyGuest.builder()
                    .address(PropertyPropertyGuestAddress.builder()
                        .address1("5781 Jules Rest")
                        .city("Brandiborough")
                        .country("Uruguay")
                        .countryCode("IS")
                        .postalCode("29167")
                        .region("Mississippi")
                        .build())
                    .companyName("Hettinger - Lockman")
                    .createdAt(OffsetDateTime.parse("2021-10-17T05:59:05.070Z"))
                    .emails(List.of(
                        PropertyEmail.builder()
                            .email("ed.pacocha@icloud.com")
                            .type(PropertyEmailType.HOME)
                            .build()))
                    .firstName("Ed")
                    .id("96e19777-9b56-43df-b7d9-ff28624633e5")
                    .imageUrl("https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/48.jpg")
                    .language("es")
                    .lastName("Pacocha")
                    .metadata(List.of())
                    .name("Ed Pacocha")
                    .nationality("AW")
                    .notes("Officia cinis corrumpo conspergo delibero contra bos repellat.")
                    .telephones(List.of(
                        PropertyTelephone.builder()
                            .telephone("+14843285877")
                            .type(PropertyTelephoneType.MOBILE)
                            .build()))
                    .updatedAt(OffsetDateTime.parse("2025-08-11T12:33:49.330Z"))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        UpdatePropertyGuestResponse res = sdk.property().updatePropertyGuest()
                .request(req)
                .call();

        if (res.propertyGuest().isPresent()) {
            System.out.println(res.propertyGuest().get());
        }
    }
}
```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `request`                                                                           | [UpdatePropertyGuestRequest](../../models/operations/UpdatePropertyGuestRequest.md) | :heavy_check_mark:                                                                  | The request object to use for the request.                                          |

### Response

**[UpdatePropertyGuestResponse](../../models/operations/UpdatePropertyGuestResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## updatePropertyLease

Updates the PropertyLease identified by `id`. Provide the unified PropertyLease fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="updatePropertyLease" method="put" path="/property/{connection_id}/lease/{id}" example="property_lease" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.UpdatePropertyLeaseRequest;
import to.unified.unified_java_sdk.models.operations.UpdatePropertyLeaseResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        UpdatePropertyLeaseRequest req = UpdatePropertyLeaseRequest.builder()
                .propertyLease(PropertyLease.builder()
                    .balanceAmount(0d)
                    .createdAt(OffsetDateTime.parse("2023-06-18T17:26:45.443Z"))
                    .currency("USD")
                    .endAt(OffsetDateTime.parse("2023-10-11T17:49:50.467Z"))
                    .id("8b6dd66c-004d-431e-acfd-4ce6b8c411c0")
                    .isMonthToMonth(true)
                    .metadata(List.of())
                    .moveInAt(OffsetDateTime.parse("2022-10-11T17:49:50.467Z"))
                    .notes("Ascisco aliquam vulariter brevis amissio.")
                    .rentAmount(974d)
                    .startAt(OffsetDateTime.parse("2022-10-11T17:49:50.467Z"))
                    .status(PropertyLeaseStatus.ACTIVE)
                    .updatedAt(OffsetDateTime.parse("2024-01-27T03:41:29.099Z"))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        UpdatePropertyLeaseResponse res = sdk.property().updatePropertyLease()
                .request(req)
                .call();

        if (res.propertyLease().isPresent()) {
            System.out.println(res.propertyLease().get());
        }
    }
}
```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `request`                                                                           | [UpdatePropertyLeaseRequest](../../models/operations/UpdatePropertyLeaseRequest.md) | :heavy_check_mark:                                                                  | The request object to use for the request.                                          |

### Response

**[UpdatePropertyLeaseResponse](../../models/operations/UpdatePropertyLeaseResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## updatePropertyListing

Updates the PropertyListing identified by `id`. Provide the unified PropertyListing fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="updatePropertyListing" method="put" path="/property/{connection_id}/listing/{id}" example="property_listing" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.UpdatePropertyListingRequest;
import to.unified.unified_java_sdk.models.operations.UpdatePropertyListingResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        UpdatePropertyListingRequest req = UpdatePropertyListingRequest.builder()
                .propertyListing(PropertyListing.builder()
                    .address(PropertyPropertyListingAddress.builder()
                        .address1("7424 1st Avenue")
                        .city("Porterville")
                        .country("United States")
                        .countryCode("US")
                        .postalCode("95594-3059")
                        .region("Louisiana")
                        .regionCode("ID")
                        .build())
                    .amenities(List.of(
                        "Wifi",
                        "Kitchen",
                        "Free parking"))
                    .bathrooms(1d)
                    .bedrooms(4d)
                    .beds(8d)
                    .channels(List.of(
                        PropertyChannel.builder()
                            .name("Booking.com")
                            .webUrl("https://gentle-flat.name")
                            .build()))
                    .checkInEndTime("22:00")
                    .checkInStartTime("15:00")
                    .checkOutTime("11:00")
                    .cleaningFeeAmount(134d)
                    .createdAt(OffsetDateTime.parse("2021-01-08T09:27:35.485Z"))
                    .currency("USD")
                    .description("Cruentus demoror censura caveo sponte statim. Cursim angulus arbitro barba summopere subnecto curto vulticulus comparo surgo. Carmen deputo defluo abscido conatus arbustum sequi abbas complectus demum.")
                    .houseRules("No smoking. No parties or events.")
                    .id("cc4dcf6b-02b4-410a-be37-7a64ee6df2cf")
                    .imageUrls(List.of(
                        "https://picsum.photos/seed/cCdY57x3Vw/2822/2061",
                        "https://picsum.photos/seed/nH6zsBCr/1004/2259"))
                    .latitude(-73.4369)
                    .longitude(97.314)
                    .maxNights(15d)
                    .maxOccupancy(5d)
                    .metadata(List.of())
                    .minNights(1d)
                    .name("ironclad Loft")
                    .rating(4.9)
                    .reviewCount(343d)
                    .startPriceAmount(470d)
                    .timezone("America/Los_Angeles")
                    .type(PropertyListingType.ROOM)
                    .updatedAt(OffsetDateTime.parse("2026-10-28T10:04:29.962Z"))
                    .webUrl("https://oval-junior.info")
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        UpdatePropertyListingResponse res = sdk.property().updatePropertyListing()
                .request(req)
                .call();

        if (res.propertyListing().isPresent()) {
            System.out.println(res.propertyListing().get());
        }
    }
}
```

### Parameters

| Parameter                                                                               | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `request`                                                                               | [UpdatePropertyListingRequest](../../models/operations/UpdatePropertyListingRequest.md) | :heavy_check_mark:                                                                      | The request object to use for the request.                                              |

### Response

**[UpdatePropertyListingResponse](../../models/operations/UpdatePropertyListingResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## updatePropertyPayment

Updates the PropertyPayment identified by `id`. Provide the unified PropertyPayment fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="updatePropertyPayment" method="put" path="/property/{connection_id}/payment/{id}" example="property_payment" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.UpdatePropertyPaymentRequest;
import to.unified.unified_java_sdk.models.operations.UpdatePropertyPaymentResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        UpdatePropertyPaymentRequest req = UpdatePropertyPaymentRequest.builder()
                .propertyPayment(PropertyPayment.builder()
                    .createdAt(OffsetDateTime.parse("2021-04-12T17:20:54.352Z"))
                    .currency("USD")
                    .id("d4656018-31d0-44ad-8f0e-414d4f493b08")
                    .metadata(List.of())
                    .method(Method.DEBIT_CARD)
                    .notes("Velum sequi sumptus acquiro totus cruciamentum conscendo dolor cruciamentum.")
                    .paidAt(OffsetDateTime.parse("2023-12-18T07:11:07.579Z"))
                    .status(PropertyPaymentStatus.OTHER)
                    .totalAmount(4484d)
                    .updatedAt(OffsetDateTime.parse("2021-12-23T23:00:47.020Z"))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        UpdatePropertyPaymentResponse res = sdk.property().updatePropertyPayment()
                .request(req)
                .call();

        if (res.propertyPayment().isPresent()) {
            System.out.println(res.propertyPayment().get());
        }
    }
}
```

### Parameters

| Parameter                                                                               | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `request`                                                                               | [UpdatePropertyPaymentRequest](../../models/operations/UpdatePropertyPaymentRequest.md) | :heavy_check_mark:                                                                      | The request object to use for the request.                                              |

### Response

**[UpdatePropertyPaymentResponse](../../models/operations/UpdatePropertyPaymentResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## updatePropertyProspect

Updates the PropertyProspect identified by `id`. Provide the unified PropertyProspect fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="updatePropertyProspect" method="put" path="/property/{connection_id}/prospect/{id}" example="property_prospect" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.UpdatePropertyProspectRequest;
import to.unified.unified_java_sdk.models.operations.UpdatePropertyProspectResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        UpdatePropertyProspectRequest req = UpdatePropertyProspectRequest.builder()
                .propertyProspect(PropertyProspect.builder()
                    .createdAt(OffsetDateTime.parse("2020-10-31T22:28:29.008Z"))
                    .currency("USD")
                    .desiredMoveInAt(OffsetDateTime.parse("2024-01-28T11:44:15.995Z"))
                    .emails(List.of(
                        PropertyEmail.builder()
                            .email("kristian.howe@outlook.com")
                            .type(PropertyEmailType.HOME)
                            .build()))
                    .firstName("Kristian")
                    .id("69084f82-88c1-410a-b777-d7d2cadf7300")
                    .lastName("Howe")
                    .maxRentAmount(1113d)
                    .metadata(List.of())
                    .name("Kristian Howe")
                    .source("Walk-in")
                    .status(PropertyProspectStatus.LEASED)
                    .telephones(List.of(
                        PropertyTelephone.builder()
                            .telephone("+12616412510")
                            .type(PropertyTelephoneType.MOBILE)
                            .build()))
                    .updatedAt(OffsetDateTime.parse("2026-11-16T15:34:52.522Z"))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        UpdatePropertyProspectResponse res = sdk.property().updatePropertyProspect()
                .request(req)
                .call();

        if (res.propertyProspect().isPresent()) {
            System.out.println(res.propertyProspect().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [UpdatePropertyProspectRequest](../../models/operations/UpdatePropertyProspectRequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[UpdatePropertyProspectResponse](../../models/operations/UpdatePropertyProspectResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## updatePropertyReservation

Updates the PropertyReservation identified by `id`. Provide the unified PropertyReservation fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="updatePropertyReservation" method="put" path="/property/{connection_id}/reservation/{id}" example="property_reservation" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.UpdatePropertyReservationRequest;
import to.unified.unified_java_sdk.models.operations.UpdatePropertyReservationResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        UpdatePropertyReservationRequest req = UpdatePropertyReservationRequest.builder()
                .propertyReservation(PropertyReservation.builder()
                    .adults(4d)
                    .balanceAmount(2181.6)
                    .children(2d)
                    .confirmationCode("TDDQ88ZYCY")
                    .createdAt(OffsetDateTime.parse("2022-06-03T01:40:03.655Z"))
                    .currency("USD")
                    .endAt(OffsetDateTime.parse("2022-10-06T17:17:08.838Z"))
                    .estimatedDepartureTime("10:00")
                    .guestEmail("mariam.metz@hotmail.com")
                    .guestName("Mariam Metz")
                    .guests(6d)
                    .id("0d0e4ea9-fde4-4fb0-92ee-86b55393d498")
                    .lineItems(List.of(
                        PropertyLineitem.builder()
                            .amount(1980d)
                            .description("11 nights")
                            .isMandatory(true)
                            .name("Accommodation")
                            .type(PropertyLineitemType.BASE)
                            .build(),
                        PropertyLineitem.builder()
                            .amount(162d)
                            .isMandatory(true)
                            .name("Cleaning fee")
                            .type(PropertyLineitemType.FEE)
                            .build(),
                        PropertyLineitem.builder()
                            .amount(237.6)
                            .isMandatory(true)
                            .name("Lodging tax")
                            .type(PropertyLineitemType.TAX)
                            .build(),
                        PropertyLineitem.builder()
                            .amount(-198d)
                            .isMandatory(false)
                            .name("Weekly discount")
                            .type(PropertyLineitemType.DISCOUNT)
                            .build()))
                    .metadata(List.of())
                    .nights(11d)
                    .notes("Volva quas trepide vae earum temptatio tertius dedico adfectus veniam.")
                    .paidAmount(0d)
                    .pets(1d)
                    .source("Vrbo")
                    .startAt(OffsetDateTime.parse("2022-09-25T17:17:08.838Z"))
                    .status(PropertyReservationStatus.PENDING)
                    .totalAmount(2181.6)
                    .updatedAt(OffsetDateTime.parse("2022-11-21T21:53:08.014Z"))
                    .webUrl("https://winged-lox.name/")
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        UpdatePropertyReservationResponse res = sdk.property().updatePropertyReservation()
                .request(req)
                .call();

        if (res.propertyReservation().isPresent()) {
            System.out.println(res.propertyReservation().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                       | Type                                                                                            | Required                                                                                        | Description                                                                                     |
| ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `request`                                                                                       | [UpdatePropertyReservationRequest](../../models/operations/UpdatePropertyReservationRequest.md) | :heavy_check_mark:                                                                              | The request object to use for the request.                                                      |

### Response

**[UpdatePropertyReservationResponse](../../models/operations/UpdatePropertyReservationResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## updatePropertyResident

Updates the PropertyResident identified by `id`. Provide the unified PropertyResident fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="updatePropertyResident" method="put" path="/property/{connection_id}/resident/{id}" example="property_resident" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.UpdatePropertyResidentRequest;
import to.unified.unified_java_sdk.models.operations.UpdatePropertyResidentResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        UpdatePropertyResidentRequest req = UpdatePropertyResidentRequest.builder()
                .propertyResident(PropertyResident.builder()
                    .balanceAmount(1150d)
                    .createdAt(OffsetDateTime.parse("2020-07-09T03:49:17.269Z"))
                    .currency("USD")
                    .emails(List.of(
                        PropertyEmail.builder()
                            .email("sallie.daniel@hotmail.com")
                            .type(PropertyEmailType.HOME)
                            .build()))
                    .firstName("Sallie")
                    .id("0ef1c5b7-cacf-4c93-b0d0-98418d04d609")
                    .lastName("Daniel")
                    .metadata(List.of())
                    .moveInAt(OffsetDateTime.parse("2022-12-15T17:17:10.101Z"))
                    .name("Sallie Daniel")
                    .notes("Ait canto arguo optio ventus adiuvo odio abeo.")
                    .status(PropertyResidentStatus.OTHER)
                    .telephones(List.of(
                        PropertyTelephone.builder()
                            .telephone("+13365370073")
                            .type(PropertyTelephoneType.MOBILE)
                            .build()))
                    .type(PropertyResidentType.CO_RESIDENT)
                    .updatedAt(OffsetDateTime.parse("2022-01-01T10:04:54.268Z"))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        UpdatePropertyResidentResponse res = sdk.property().updatePropertyResident()
                .request(req)
                .call();

        if (res.propertyResident().isPresent()) {
            System.out.println(res.propertyResident().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `request`                                                                                 | [UpdatePropertyResidentRequest](../../models/operations/UpdatePropertyResidentRequest.md) | :heavy_check_mark:                                                                        | The request object to use for the request.                                                |

### Response

**[UpdatePropertyResidentResponse](../../models/operations/UpdatePropertyResidentResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## updatePropertyReview

Updates the PropertyReview identified by `id`. Provide the unified PropertyReview fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="updatePropertyReview" method="put" path="/property/{connection_id}/review/{id}" example="property_review" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.UpdatePropertyReviewRequest;
import to.unified.unified_java_sdk.models.operations.UpdatePropertyReviewResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        UpdatePropertyReviewRequest req = UpdatePropertyReviewRequest.builder()
                .propertyReview(PropertyReview.builder()
                    .authorName("Hilma Volkman")
                    .categoryRatings(List.of(
                        PropertyCategoryrating.builder()
                            .category(PropertyCategoryratingCategory.CLEANLINESS)
                            .comment("Sum blanditiis terreo adinventitias capitulus dolorem verus studio voluptates temperantia.")
                            .rating(5d)
                            .build(),
                        PropertyCategoryrating.builder()
                            .category(PropertyCategoryratingCategory.ACCURACY)
                            .comment("Avarus caelum curvo utor odit arcesso quisquam.")
                            .rating(4d)
                            .build(),
                        PropertyCategoryrating.builder()
                            .category(PropertyCategoryratingCategory.COMMUNICATION)
                            .rating(1d)
                            .build(),
                        PropertyCategoryrating.builder()
                            .category(PropertyCategoryratingCategory.CHECKIN)
                            .rating(1d)
                            .build(),
                        PropertyCategoryrating.builder()
                            .category(PropertyCategoryratingCategory.LOCATION)
                            .rating(2d)
                            .build(),
                        PropertyCategoryrating.builder()
                            .category(PropertyCategoryratingCategory.VALUE)
                            .comment("Iusto artificiose odit nemo sui.")
                            .rating(5d)
                            .build()))
                    .content("Attonbitus comitatus auditor. Tergo nostrum deleo vomica comprehendo tertius summopere. Apparatus incidunt tabula pauci confido colo fugiat umquam perferendis amitto.")
                    .createdAt(OffsetDateTime.parse("2022-10-17T11:17:07.682Z"))
                    .id("0dfe5847-fc00-4809-8f93-a1587239c277")
                    .isPublic(true)
                    .metadata(List.of())
                    .privateFeedback("Patria stella magni.")
                    .rating(3d)
                    .source("Airbnb")
                    .updatedAt(OffsetDateTime.parse("2026-04-03T03:45:09.298Z"))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        UpdatePropertyReviewResponse res = sdk.property().updatePropertyReview()
                .request(req)
                .call();

        if (res.propertyReview().isPresent()) {
            System.out.println(res.propertyReview().get());
        }
    }
}
```

### Parameters

| Parameter                                                                             | Type                                                                                  | Required                                                                              | Description                                                                           |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `request`                                                                             | [UpdatePropertyReviewRequest](../../models/operations/UpdatePropertyReviewRequest.md) | :heavy_check_mark:                                                                    | The request object to use for the request.                                            |

### Response

**[UpdatePropertyReviewResponse](../../models/operations/UpdatePropertyReviewResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## updatePropertyUnit

Updates the PropertyUnit identified by `id`. Provide the unified PropertyUnit fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="updatePropertyUnit" method="put" path="/property/{connection_id}/unit/{id}" example="property_unit" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.UpdatePropertyUnitRequest;
import to.unified.unified_java_sdk.models.operations.UpdatePropertyUnitResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        UpdatePropertyUnitRequest req = UpdatePropertyUnitRequest.builder()
                .propertyUnit(PropertyUnit.builder()
                    .amenities(List.of(
                        "Dishwasher",
                        "In-unit laundry",
                        "Balcony"))
                    .bathrooms(3d)
                    .bedrooms(2d)
                    .createdAt(OffsetDateTime.parse("2022-05-30T23:01:41.452Z"))
                    .currency("USD")
                    .description("Conqueror optio vix fuga voveo.")
                    .floor("2")
                    .id("8268caab-f94b-4fd9-a809-46d436ea1e57")
                    .imageUrls(List.of())
                    .isAvailable(false)
                    .marketRentAmount(3829d)
                    .metadata(List.of())
                    .name("1946")
                    .squareFeet(598d)
                    .status(PropertyUnitStatus.UNAVAILABLE)
                    .updatedAt(OffsetDateTime.parse("2026-04-26T01:28:07.500Z"))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        UpdatePropertyUnitResponse res = sdk.property().updatePropertyUnit()
                .request(req)
                .call();

        if (res.propertyUnit().isPresent()) {
            System.out.println(res.propertyUnit().get());
        }
    }
}
```

### Parameters

| Parameter                                                                         | Type                                                                              | Required                                                                          | Description                                                                       |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `request`                                                                         | [UpdatePropertyUnitRequest](../../models/operations/UpdatePropertyUnitRequest.md) | :heavy_check_mark:                                                                | The request object to use for the request.                                        |

### Response

**[UpdatePropertyUnitResponse](../../models/operations/UpdatePropertyUnitResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |

## updatePropertyWorkorder

Updates the PropertyWorkorder identified by `id`. Provide the unified PropertyWorkorder fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="java" operationID="updatePropertyWorkorder" method="put" path="/property/{connection_id}/workorder/{id}" example="property_workorder" -->
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.UpdatePropertyWorkorderRequest;
import to.unified.unified_java_sdk.models.operations.UpdatePropertyWorkorderResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        UpdatePropertyWorkorderRequest req = UpdatePropertyWorkorderRequest.builder()
                .propertyWorkorder(PropertyWorkorder.builder()
                    .category("General")
                    .completedAt(OffsetDateTime.parse("2021-12-16T00:43:28.217Z"))
                    .costAmount(1363d)
                    .createdAt(OffsetDateTime.parse("2020-02-29T13:01:14.602Z"))
                    .currency("USD")
                    .description("Substantia confido accommodo verumtamen valetudo numquam.")
                    .dueAt(OffsetDateTime.parse("2024-01-05T21:50:39.334Z"))
                    .id("323448ab-eca8-4bf4-a05d-7f27800a8f85")
                    .isEntryPermitted(false)
                    .metadata(List.of())
                    .name("Broken dishwasher")
                    .priority(Priority.HIGH)
                    .scheduledAt(OffsetDateTime.parse("2024-01-02T03:43:37.840Z"))
                    .status(PropertyWorkorderStatus.COMPLETED)
                    .updatedAt(OffsetDateTime.parse("2020-11-29T05:03:16.053Z"))
                    .build())
                .connectionId("<id>")
                .id("<id>")
                .build();

        UpdatePropertyWorkorderResponse res = sdk.property().updatePropertyWorkorder()
                .request(req)
                .call();

        if (res.propertyWorkorder().isPresent()) {
            System.out.println(res.propertyWorkorder().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                   | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `request`                                                                                   | [UpdatePropertyWorkorderRequest](../../models/operations/UpdatePropertyWorkorderRequest.md) | :heavy_check_mark:                                                                          | The request object to use for the request.                                                  |

### Response

**[UpdatePropertyWorkorderResponse](../../models/operations/UpdatePropertyWorkorderResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |