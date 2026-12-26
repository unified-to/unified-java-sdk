<div align="left">
    <a href="https://speakeasyapi.dev/"><img src="https://custom-icon-badges.demolab.com/badge/-Built%20By%20Speakeasy-212015?style=for-the-badge&logoColor=FBE331&logo=speakeasy&labelColor=545454" /></a>
    <a href="https://github.com/unified-to/unified-java-sdk/actions"><img src="https://img.shields.io/github/actions/workflow/status/unified-to/unified-java-sdk/sdk_generation.yaml?style=for-the-badge" /></a>
    
</div>

<!-- Start Summary [summary] -->
## Summary

Unified.to  API: One API to Rule Them All

For more information about the API: [API Documentation](https://docs.unified.to)
<!-- End Summary [summary] -->

<!-- Start Table of Contents [toc] -->
## Table of Contents
<!-- $toc-max-depth=2 -->
  * [SDK Installation](#sdk-installation)
  * [SDK Example Usage](#sdk-example-usage)
  * [Available Resources and Operations](#available-resources-and-operations)
  * [Server Selection](#server-selection)
  * [Error Handling](#error-handling)
  * [Asynchronous Support](#asynchronous-support)
  * [Authentication](#authentication)
  * [Custom HTTP Client](#custom-http-client)
  * [Debugging](#debugging)
  * [Jackson Configuration](#jackson-configuration)

<!-- End Table of Contents [toc] -->

<!-- Start SDK Installation [installation] -->
## SDK Installation

### Getting started

JDK 11 or later is required.

The samples below show how a published SDK artifact is used:

Gradle:
```groovy
implementation 'to.unified:unified-java-sdk:0.50.56'
```

Maven:
```xml
<dependency>
    <groupId>to.unified</groupId>
    <artifactId>unified-java-sdk</artifactId>
    <version>0.50.56</version>
</dependency>
```

### How to build
After cloning the git repository to your file system you can build the SDK artifact from source to the `build` directory by running `./gradlew build` on *nix systems or `gradlew.bat` on Windows systems.

If you wish to build from source and publish the SDK artifact to your local Maven repository (on your filesystem) then use the following command (after cloning the git repo locally):

On *nix:
```bash
./gradlew publishToMavenLocal -Pskip.signing
```
On Windows:
```bash
gradlew.bat publishToMavenLocal -Pskip.signing
```
<!-- End SDK Installation [installation] -->

<!-- Start SDK Example Usage [usage] -->
## SDK Example Usage

### Example

```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreateAccountingAccountRequest;
import to.unified.unified_java_sdk.models.operations.CreateAccountingAccountResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        CreateAccountingAccountRequest req = CreateAccountingAccountRequest.builder()
                .accountingAccount(AccountingAccount.builder()
                    .balance(12092d)
                    .createdAt(OffsetDateTime.parse("2022-07-03T17:57:07.391Z"))
                    .currency("CAD")
                    .customerDefinedCode("6170")
                    .description("Comedo vilitas harum cupiditate animus quo iste.")
                    .id("9e54d191-652e-4a95-9463-c6c6e23cf30d")
                    .isPayable(false)
                    .metadata(List.of())
                    .name("Savings Account")
                    .status(Status.ARCHIVED)
                    .taxonomy(List.of(
                        AccountingAccountTaxonomy.builder()
                            .type(AccountingAccountTaxonomyType.SUBGROUP)
                            .value("vesper")
                            .originalType("peccatus")
                            .build()))
                    .type(Type.ACCOUNTS_RECEIVABLE)
                    .updatedAt(OffsetDateTime.parse("2023-08-23T15:36:13.964Z"))
                    .build())
                .connectionId("<id>")
                .build();

        CreateAccountingAccountResponse res = sdk.accounting().createAccountingAccount()
                .request(req)
                .call();

        if (res.accountingAccount().isPresent()) {
            System.out.println(res.accountingAccount().get());
        }
    }
}
```
#### Asynchronous Call
An asynchronous SDK client is also available that returns a [`CompletableFuture<T>`][comp-fut]. See [Asynchronous Support](#asynchronous-support) for more details on async benefits and reactive library integration.
```java
package hello.world;

import java.time.OffsetDateTime;
import java.util.List;
import java.util.concurrent.CompletableFuture;
import to.unified.unified_java_sdk.AsyncUnifiedTo;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreateAccountingAccountRequest;
import to.unified.unified_java_sdk.models.operations.async.CreateAccountingAccountResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) {

        AsyncUnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build()
            .async();

        CreateAccountingAccountRequest req = CreateAccountingAccountRequest.builder()
                .accountingAccount(AccountingAccount.builder()
                    .balance(12092d)
                    .createdAt(OffsetDateTime.parse("2022-07-03T17:57:07.391Z"))
                    .currency("CAD")
                    .customerDefinedCode("6170")
                    .description("Comedo vilitas harum cupiditate animus quo iste.")
                    .id("9e54d191-652e-4a95-9463-c6c6e23cf30d")
                    .isPayable(false)
                    .metadata(List.of())
                    .name("Savings Account")
                    .status(Status.ARCHIVED)
                    .taxonomy(List.of(
                        AccountingAccountTaxonomy.builder()
                            .type(AccountingAccountTaxonomyType.SUBGROUP)
                            .value("vesper")
                            .originalType("peccatus")
                            .build()))
                    .type(Type.ACCOUNTS_RECEIVABLE)
                    .updatedAt(OffsetDateTime.parse("2023-08-23T15:36:13.964Z"))
                    .build())
                .connectionId("<id>")
                .build();

        CompletableFuture<CreateAccountingAccountResponse> resFut = sdk.accounting().createAccountingAccount()
                .request(req)
                .call();

        resFut.thenAccept(res -> {
            if (res.accountingAccount().isPresent()) {
                System.out.println(res.accountingAccount().get());
            }
        });
    }
}
```

[comp-fut]: https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/CompletableFuture.html

#### Union Consumption Patterns

When a response field is a union model:

- Discriminated unions: branch on the discriminator (`switch`) and then narrow to the concrete type.
- Non-discriminated unions: use generated accessors (for example `string()`, `asLong()`, `simpleObject()`) to determine the active variant.

For full model-specific examples (including Java 11/16/21 variants), see each union model's **Supported Types** section in the generated model docs.
<!-- End SDK Example Usage [usage] -->

<!-- Start Available Resources and Operations [operations] -->
## Available Resources and Operations

<details open>
<summary>Available methods</summary>

### [Account](docs/sdks/account/README.md)

* [createAccountingAccount](docs/sdks/account/README.md#createaccountingaccount) - Create an account
* [getAccountingAccount](docs/sdks/account/README.md#getaccountingaccount) - Retrieve an account
* [listAccountingAccounts](docs/sdks/account/README.md#listaccountingaccounts) - List all accounts
* [patchAccountingAccount](docs/sdks/account/README.md#patchaccountingaccount) - Update an account
* [removeAccountingAccount](docs/sdks/account/README.md#removeaccountingaccount) - Remove an account
* [updateAccountingAccount](docs/sdks/account/README.md#updateaccountingaccount) - Update an account

### [Accounting](docs/sdks/accounting/README.md)

* [createAccountingAccount](docs/sdks/accounting/README.md#createaccountingaccount) - Create an account
* [createAccountingBankfeedaccount](docs/sdks/accounting/README.md#createaccountingbankfeedaccount) - Create a bankfeedaccount
* [createAccountingBankfeedtransaction](docs/sdks/accounting/README.md#createaccountingbankfeedtransaction) - Create a bankfeedtransaction
* [createAccountingBill](docs/sdks/accounting/README.md#createaccountingbill) - Create a bill
* [createAccountingCategory](docs/sdks/accounting/README.md#createaccountingcategory) - Create a category
* [createAccountingContact](docs/sdks/accounting/README.md#createaccountingcontact) - Create a contact
* [createAccountingCreditmemo](docs/sdks/accounting/README.md#createaccountingcreditmemo) - Create a creditmemo
* [createAccountingExpense](docs/sdks/accounting/README.md#createaccountingexpense) - Create an expense
* [createAccountingExpensereport](docs/sdks/accounting/README.md#createaccountingexpensereport) - Create an expensereport
* [createAccountingInvoice](docs/sdks/accounting/README.md#createaccountinginvoice) - Create an invoice
* [createAccountingJournal](docs/sdks/accounting/README.md#createaccountingjournal) - Create a journal
* [~~createAccountingOrder~~](docs/sdks/accounting/README.md#createaccountingorder) - Create an order :warning: **Deprecated**
* [createAccountingPaymentterm](docs/sdks/accounting/README.md#createaccountingpaymentterm) - Create a paymentterm
* [createAccountingProject](docs/sdks/accounting/README.md#createaccountingproject) - Create a project
* [createAccountingPurchaseorder](docs/sdks/accounting/README.md#createaccountingpurchaseorder) - Create a purchaseorder
* [createAccountingQuote](docs/sdks/accounting/README.md#createaccountingquote) - Create a quote
* [createAccountingSalesorder](docs/sdks/accounting/README.md#createaccountingsalesorder) - Create a salesorder
* [createAccountingTaxrate](docs/sdks/accounting/README.md#createaccountingtaxrate) - Create a taxrate
* [createAccountingTransaction](docs/sdks/accounting/README.md#createaccountingtransaction) - Create a transaction
* [createAccountingVendorcredit](docs/sdks/accounting/README.md#createaccountingvendorcredit) - Create a vendorcredit
* [getAccountingAccount](docs/sdks/accounting/README.md#getaccountingaccount) - Retrieve an account
* [getAccountingAgedpayable](docs/sdks/accounting/README.md#getaccountingagedpayable) - Retrieve an agedpayable
* [getAccountingAgedreceivable](docs/sdks/accounting/README.md#getaccountingagedreceivable) - Retrieve an agedreceivable
* [getAccountingBalancesheet](docs/sdks/accounting/README.md#getaccountingbalancesheet) - Retrieve a balancesheet
* [getAccountingBankfeedaccount](docs/sdks/accounting/README.md#getaccountingbankfeedaccount) - Retrieve a bankfeedaccount
* [getAccountingBankfeedtransaction](docs/sdks/accounting/README.md#getaccountingbankfeedtransaction) - Retrieve a bankfeedtransaction
* [getAccountingBill](docs/sdks/accounting/README.md#getaccountingbill) - Retrieve a bill
* [getAccountingCashflow](docs/sdks/accounting/README.md#getaccountingcashflow) - Retrieve a cashflow
* [getAccountingCategory](docs/sdks/accounting/README.md#getaccountingcategory) - Retrieve a category
* [getAccountingContact](docs/sdks/accounting/README.md#getaccountingcontact) - Retrieve a contact
* [getAccountingCreditmemo](docs/sdks/accounting/README.md#getaccountingcreditmemo) - Retrieve a creditmemo
* [getAccountingExpense](docs/sdks/accounting/README.md#getaccountingexpense) - Retrieve an expense
* [getAccountingExpensereport](docs/sdks/accounting/README.md#getaccountingexpensereport) - Retrieve an expensereport
* [getAccountingInvoice](docs/sdks/accounting/README.md#getaccountinginvoice) - Retrieve an invoice
* [getAccountingJournal](docs/sdks/accounting/README.md#getaccountingjournal) - Retrieve a journal
* [~~getAccountingOrder~~](docs/sdks/accounting/README.md#getaccountingorder) - Retrieve an order :warning: **Deprecated**
* [getAccountingOrganization](docs/sdks/accounting/README.md#getaccountingorganization) - Retrieve an organization
* [getAccountingPaymentterm](docs/sdks/accounting/README.md#getaccountingpaymentterm) - Retrieve a paymentterm
* [getAccountingProfitloss](docs/sdks/accounting/README.md#getaccountingprofitloss) - Retrieve a profitloss
* [getAccountingProject](docs/sdks/accounting/README.md#getaccountingproject) - Retrieve a project
* [getAccountingPurchaseorder](docs/sdks/accounting/README.md#getaccountingpurchaseorder) - Retrieve a purchaseorder
* [getAccountingPurchasereceipt](docs/sdks/accounting/README.md#getaccountingpurchasereceipt) - Retrieve a purchasereceipt
* [getAccountingQuote](docs/sdks/accounting/README.md#getaccountingquote) - Retrieve a quote
* [getAccountingSalesorder](docs/sdks/accounting/README.md#getaccountingsalesorder) - Retrieve a salesorder
* [getAccountingSalesreceipt](docs/sdks/accounting/README.md#getaccountingsalesreceipt) - Retrieve a salesreceipt
* [getAccountingTaxrate](docs/sdks/accounting/README.md#getaccountingtaxrate) - Retrieve a taxrate
* [getAccountingTransaction](docs/sdks/accounting/README.md#getaccountingtransaction) - Retrieve a transaction
* [getAccountingTrialbalance](docs/sdks/accounting/README.md#getaccountingtrialbalance) - Retrieve a trialbalance
* [getAccountingVendorcredit](docs/sdks/accounting/README.md#getaccountingvendorcredit) - Retrieve a vendorcredit
* [listAccountingAccounts](docs/sdks/accounting/README.md#listaccountingaccounts) - List all accounts
* [listAccountingAgedpayables](docs/sdks/accounting/README.md#listaccountingagedpayables) - List all agedpayables
* [listAccountingAgedreceivables](docs/sdks/accounting/README.md#listaccountingagedreceivables) - List all agedreceivables
* [listAccountingBalancesheets](docs/sdks/accounting/README.md#listaccountingbalancesheets) - List all balancesheets
* [listAccountingBankfeedaccounts](docs/sdks/accounting/README.md#listaccountingbankfeedaccounts) - List all bankfeedaccounts
* [listAccountingBankfeedtransactions](docs/sdks/accounting/README.md#listaccountingbankfeedtransactions) - List all bankfeedtransactions
* [listAccountingBills](docs/sdks/accounting/README.md#listaccountingbills) - List all bills
* [listAccountingCashflows](docs/sdks/accounting/README.md#listaccountingcashflows) - List all cashflows
* [listAccountingCategories](docs/sdks/accounting/README.md#listaccountingcategories) - List all categories
* [listAccountingContacts](docs/sdks/accounting/README.md#listaccountingcontacts) - List all contacts
* [listAccountingCreditmemoes](docs/sdks/accounting/README.md#listaccountingcreditmemoes) - List all creditmemoes
* [listAccountingExpensereports](docs/sdks/accounting/README.md#listaccountingexpensereports) - List all expensereports
* [listAccountingExpenses](docs/sdks/accounting/README.md#listaccountingexpenses) - List all expenses
* [listAccountingInvoices](docs/sdks/accounting/README.md#listaccountinginvoices) - List all invoices
* [listAccountingJournals](docs/sdks/accounting/README.md#listaccountingjournals) - List all journals
* [~~listAccountingOrders~~](docs/sdks/accounting/README.md#listaccountingorders) - List all orders :warning: **Deprecated**
* [listAccountingOrganizations](docs/sdks/accounting/README.md#listaccountingorganizations) - List all organizations
* [listAccountingPaymentterms](docs/sdks/accounting/README.md#listaccountingpaymentterms) - List all paymentterms
* [listAccountingProfitlosses](docs/sdks/accounting/README.md#listaccountingprofitlosses) - List all profitlosses
* [listAccountingProjects](docs/sdks/accounting/README.md#listaccountingprojects) - List all projects
* [listAccountingPurchaseorders](docs/sdks/accounting/README.md#listaccountingpurchaseorders) - List all purchaseorders
* [listAccountingPurchasereceipts](docs/sdks/accounting/README.md#listaccountingpurchasereceipts) - List all purchasereceipts
* [listAccountingQuotes](docs/sdks/accounting/README.md#listaccountingquotes) - List all quotes
* [listAccountingSalesorders](docs/sdks/accounting/README.md#listaccountingsalesorders) - List all salesorders
* [listAccountingSalesreceipts](docs/sdks/accounting/README.md#listaccountingsalesreceipts) - List all salesreceipts
* [listAccountingTaxrates](docs/sdks/accounting/README.md#listaccountingtaxrates) - List all taxrates
* [listAccountingTransactions](docs/sdks/accounting/README.md#listaccountingtransactions) - List all transactions
* [listAccountingTrialbalances](docs/sdks/accounting/README.md#listaccountingtrialbalances) - List all trialbalances
* [listAccountingVendorcredits](docs/sdks/accounting/README.md#listaccountingvendorcredits) - List all vendorcredits
* [patchAccountingAccount](docs/sdks/accounting/README.md#patchaccountingaccount) - Update an account
* [patchAccountingBankfeedaccount](docs/sdks/accounting/README.md#patchaccountingbankfeedaccount) - Update a bankfeedaccount
* [patchAccountingBankfeedtransaction](docs/sdks/accounting/README.md#patchaccountingbankfeedtransaction) - Update a bankfeedtransaction
* [patchAccountingBill](docs/sdks/accounting/README.md#patchaccountingbill) - Update a bill
* [patchAccountingCategory](docs/sdks/accounting/README.md#patchaccountingcategory) - Update a category
* [patchAccountingContact](docs/sdks/accounting/README.md#patchaccountingcontact) - Update a contact
* [patchAccountingCreditmemo](docs/sdks/accounting/README.md#patchaccountingcreditmemo) - Update a creditmemo
* [patchAccountingExpense](docs/sdks/accounting/README.md#patchaccountingexpense) - Update an expense
* [patchAccountingExpensereport](docs/sdks/accounting/README.md#patchaccountingexpensereport) - Update an expensereport
* [patchAccountingInvoice](docs/sdks/accounting/README.md#patchaccountinginvoice) - Update an invoice
* [patchAccountingJournal](docs/sdks/accounting/README.md#patchaccountingjournal) - Update a journal
* [~~patchAccountingOrder~~](docs/sdks/accounting/README.md#patchaccountingorder) - Update an order :warning: **Deprecated**
* [patchAccountingPaymentterm](docs/sdks/accounting/README.md#patchaccountingpaymentterm) - Update a paymentterm
* [patchAccountingProject](docs/sdks/accounting/README.md#patchaccountingproject) - Update a project
* [patchAccountingPurchaseorder](docs/sdks/accounting/README.md#patchaccountingpurchaseorder) - Update a purchaseorder
* [patchAccountingQuote](docs/sdks/accounting/README.md#patchaccountingquote) - Update a quote
* [patchAccountingSalesorder](docs/sdks/accounting/README.md#patchaccountingsalesorder) - Update a salesorder
* [patchAccountingTaxrate](docs/sdks/accounting/README.md#patchaccountingtaxrate) - Update a taxrate
* [patchAccountingTransaction](docs/sdks/accounting/README.md#patchaccountingtransaction) - Update a transaction
* [patchAccountingVendorcredit](docs/sdks/accounting/README.md#patchaccountingvendorcredit) - Update a vendorcredit
* [removeAccountingAccount](docs/sdks/accounting/README.md#removeaccountingaccount) - Remove an account
* [removeAccountingBankfeedaccount](docs/sdks/accounting/README.md#removeaccountingbankfeedaccount) - Remove a bankfeedaccount
* [removeAccountingBankfeedtransaction](docs/sdks/accounting/README.md#removeaccountingbankfeedtransaction) - Remove a bankfeedtransaction
* [removeAccountingBill](docs/sdks/accounting/README.md#removeaccountingbill) - Remove a bill
* [removeAccountingCategory](docs/sdks/accounting/README.md#removeaccountingcategory) - Remove a category
* [removeAccountingContact](docs/sdks/accounting/README.md#removeaccountingcontact) - Remove a contact
* [removeAccountingCreditmemo](docs/sdks/accounting/README.md#removeaccountingcreditmemo) - Remove a creditmemo
* [removeAccountingExpense](docs/sdks/accounting/README.md#removeaccountingexpense) - Remove an expense
* [removeAccountingExpensereport](docs/sdks/accounting/README.md#removeaccountingexpensereport) - Remove an expensereport
* [removeAccountingInvoice](docs/sdks/accounting/README.md#removeaccountinginvoice) - Remove an invoice
* [removeAccountingJournal](docs/sdks/accounting/README.md#removeaccountingjournal) - Remove a journal
* [~~removeAccountingOrder~~](docs/sdks/accounting/README.md#removeaccountingorder) - Remove an order :warning: **Deprecated**
* [removeAccountingPaymentterm](docs/sdks/accounting/README.md#removeaccountingpaymentterm) - Remove a paymentterm
* [removeAccountingProject](docs/sdks/accounting/README.md#removeaccountingproject) - Remove a project
* [removeAccountingPurchaseorder](docs/sdks/accounting/README.md#removeaccountingpurchaseorder) - Remove a purchaseorder
* [removeAccountingQuote](docs/sdks/accounting/README.md#removeaccountingquote) - Remove a quote
* [removeAccountingSalesorder](docs/sdks/accounting/README.md#removeaccountingsalesorder) - Remove a salesorder
* [removeAccountingTaxrate](docs/sdks/accounting/README.md#removeaccountingtaxrate) - Remove a taxrate
* [removeAccountingTransaction](docs/sdks/accounting/README.md#removeaccountingtransaction) - Remove a transaction
* [removeAccountingVendorcredit](docs/sdks/accounting/README.md#removeaccountingvendorcredit) - Remove a vendorcredit
* [updateAccountingAccount](docs/sdks/accounting/README.md#updateaccountingaccount) - Update an account
* [updateAccountingBankfeedaccount](docs/sdks/accounting/README.md#updateaccountingbankfeedaccount) - Update a bankfeedaccount
* [updateAccountingBankfeedtransaction](docs/sdks/accounting/README.md#updateaccountingbankfeedtransaction) - Update a bankfeedtransaction
* [updateAccountingBill](docs/sdks/accounting/README.md#updateaccountingbill) - Update a bill
* [updateAccountingCategory](docs/sdks/accounting/README.md#updateaccountingcategory) - Update a category
* [updateAccountingContact](docs/sdks/accounting/README.md#updateaccountingcontact) - Update a contact
* [updateAccountingCreditmemo](docs/sdks/accounting/README.md#updateaccountingcreditmemo) - Update a creditmemo
* [updateAccountingExpense](docs/sdks/accounting/README.md#updateaccountingexpense) - Update an expense
* [updateAccountingExpensereport](docs/sdks/accounting/README.md#updateaccountingexpensereport) - Update an expensereport
* [updateAccountingInvoice](docs/sdks/accounting/README.md#updateaccountinginvoice) - Update an invoice
* [updateAccountingJournal](docs/sdks/accounting/README.md#updateaccountingjournal) - Update a journal
* [~~updateAccountingOrder~~](docs/sdks/accounting/README.md#updateaccountingorder) - Update an order :warning: **Deprecated**
* [updateAccountingPaymentterm](docs/sdks/accounting/README.md#updateaccountingpaymentterm) - Update a paymentterm
* [updateAccountingProject](docs/sdks/accounting/README.md#updateaccountingproject) - Update a project
* [updateAccountingPurchaseorder](docs/sdks/accounting/README.md#updateaccountingpurchaseorder) - Update a purchaseorder
* [updateAccountingQuote](docs/sdks/accounting/README.md#updateaccountingquote) - Update a quote
* [updateAccountingSalesorder](docs/sdks/accounting/README.md#updateaccountingsalesorder) - Update a salesorder
* [updateAccountingTaxrate](docs/sdks/accounting/README.md#updateaccountingtaxrate) - Update a taxrate
* [updateAccountingTransaction](docs/sdks/accounting/README.md#updateaccountingtransaction) - Update a transaction
* [updateAccountingVendorcredit](docs/sdks/accounting/README.md#updateaccountingvendorcredit) - Update a vendorcredit

### [Action](docs/sdks/action/README.md)

* [createQmsAction](docs/sdks/action/README.md#createqmsaction) - Create an action
* [getQmsAction](docs/sdks/action/README.md#getqmsaction) - Retrieve an action
* [listQmsActions](docs/sdks/action/README.md#listqmsactions) - List all actions
* [patchQmsAction](docs/sdks/action/README.md#patchqmsaction) - Update an action
* [updateQmsAction](docs/sdks/action/README.md#updateqmsaction) - Update an action

### [Activation](docs/sdks/activation/README.md)

* [createCdpActivation](docs/sdks/activation/README.md#createcdpactivation) - Create an activation
* [getCdpActivation](docs/sdks/activation/README.md#getcdpactivation) - Retrieve an activation
* [listCdpActivations](docs/sdks/activation/README.md#listcdpactivations) - List all activations
* [patchCdpActivation](docs/sdks/activation/README.md#patchcdpactivation) - Update an activation
* [removeCdpActivation](docs/sdks/activation/README.md#removecdpactivation) - Remove an activation
* [updateCdpActivation](docs/sdks/activation/README.md#updatecdpactivation) - Update an activation

### [Activity](docs/sdks/activity/README.md)

* [createAtsActivity](docs/sdks/activity/README.md#createatsactivity) - Create an activity
* [createLmsActivity](docs/sdks/activity/README.md#createlmsactivity) - Create an activity
* [getAtsActivity](docs/sdks/activity/README.md#getatsactivity) - Retrieve an activity
* [getClubsActivity](docs/sdks/activity/README.md#getclubsactivity) - Retrieve an activity
* [getLmsActivity](docs/sdks/activity/README.md#getlmsactivity) - Retrieve an activity
* [listAtsActivities](docs/sdks/activity/README.md#listatsactivities) - List all activities
* [listClubsActivities](docs/sdks/activity/README.md#listclubsactivities) - List all activities
* [listLmsActivities](docs/sdks/activity/README.md#listlmsactivities) - List all activities
* [patchAtsActivity](docs/sdks/activity/README.md#patchatsactivity) - Update an activity
* [patchLmsActivity](docs/sdks/activity/README.md#patchlmsactivity) - Update an activity
* [removeAtsActivity](docs/sdks/activity/README.md#removeatsactivity) - Remove an activity
* [removeLmsActivity](docs/sdks/activity/README.md#removelmsactivity) - Remove an activity
* [updateAtsActivity](docs/sdks/activity/README.md#updateatsactivity) - Update an activity
* [updateLmsActivity](docs/sdks/activity/README.md#updatelmsactivity) - Update an activity

### [Ad](docs/sdks/ad/README.md)

* [createAdsAd](docs/sdks/ad/README.md#createadsad) - Create an ad
* [getAdsAd](docs/sdks/ad/README.md#getadsad) - Retrieve an ad
* [listAdsAds](docs/sdks/ad/README.md#listadsads) - List all ads
* [patchAdsAd](docs/sdks/ad/README.md#patchadsad) - Update an ad
* [removeAdsAd](docs/sdks/ad/README.md#removeadsad) - Remove an ad
* [updateAdsAd](docs/sdks/ad/README.md#updateadsad) - Update an ad

### [Ads](docs/sdks/ads/README.md)

* [createAdsAd](docs/sdks/ads/README.md#createadsad) - Create an ad
* [createAdsAsset](docs/sdks/ads/README.md#createadsasset) - Create an asset
* [createAdsAudience](docs/sdks/ads/README.md#createadsaudience) - Create an audience
* [createAdsAudiencemember](docs/sdks/ads/README.md#createadsaudiencemember) - Create an audiencemember
* [createAdsCampaign](docs/sdks/ads/README.md#createadscampaign) - Create a campaign
* [createAdsConversion](docs/sdks/ads/README.md#createadsconversion) - Create a conversion
* [createAdsConversionevent](docs/sdks/ads/README.md#createadsconversionevent) - Create a conversionevent
* [createAdsCreative](docs/sdks/ads/README.md#createadscreative) - Create a creative
* [createAdsGroup](docs/sdks/ads/README.md#createadsgroup) - Create a group
* [createAdsInsertionorder](docs/sdks/ads/README.md#createadsinsertionorder) - Create an insertionorder
* [createAdsKeyword](docs/sdks/ads/README.md#createadskeyword) - Create a keyword
* [createAdsOrganization](docs/sdks/ads/README.md#createadsorganization) - Create an organization
* [getAdsAd](docs/sdks/ads/README.md#getadsad) - Retrieve an ad
* [getAdsAsset](docs/sdks/ads/README.md#getadsasset) - Retrieve an asset
* [getAdsAudience](docs/sdks/ads/README.md#getadsaudience) - Retrieve an audience
* [getAdsCampaign](docs/sdks/ads/README.md#getadscampaign) - Retrieve a campaign
* [getAdsConversion](docs/sdks/ads/README.md#getadsconversion) - Retrieve a conversion
* [getAdsCreative](docs/sdks/ads/README.md#getadscreative) - Retrieve a creative
* [getAdsGroup](docs/sdks/ads/README.md#getadsgroup) - Retrieve a group
* [getAdsInsertionorder](docs/sdks/ads/README.md#getadsinsertionorder) - Retrieve an insertionorder
* [getAdsInventory](docs/sdks/ads/README.md#getadsinventory) - Retrieve an inventory
* [getAdsKeyword](docs/sdks/ads/README.md#getadskeyword) - Retrieve a keyword
* [getAdsOrganization](docs/sdks/ads/README.md#getadsorganization) - Retrieve an organization
* [getAdsPromoted](docs/sdks/ads/README.md#getadspromoted) - Retrieve a promoted
* [getAdsTarget](docs/sdks/ads/README.md#getadstarget) - Retrieve a target
* [listAdsAds](docs/sdks/ads/README.md#listadsads) - List all ads
* [listAdsAssets](docs/sdks/ads/README.md#listadsassets) - List all assets
* [listAdsAudiences](docs/sdks/ads/README.md#listadsaudiences) - List all audiences
* [listAdsCampaigns](docs/sdks/ads/README.md#listadscampaigns) - List all campaigns
* [listAdsConversions](docs/sdks/ads/README.md#listadsconversions) - List all conversions
* [listAdsCreatives](docs/sdks/ads/README.md#listadscreatives) - List all creatives
* [listAdsGroups](docs/sdks/ads/README.md#listadsgroups) - List all groups
* [listAdsInsertionorders](docs/sdks/ads/README.md#listadsinsertionorders) - List all insertionorders
* [listAdsInventories](docs/sdks/ads/README.md#listadsinventories) - List all inventories
* [listAdsKeywords](docs/sdks/ads/README.md#listadskeywords) - List all keywords
* [listAdsOrganizations](docs/sdks/ads/README.md#listadsorganizations) - List all organizations
* [listAdsPromoteds](docs/sdks/ads/README.md#listadspromoteds) - List all promoteds
* [listAdsReports](docs/sdks/ads/README.md#listadsreports) - List all reports
* [listAdsTargets](docs/sdks/ads/README.md#listadstargets) - List all targets
* [patchAdsAd](docs/sdks/ads/README.md#patchadsad) - Update an ad
* [patchAdsAsset](docs/sdks/ads/README.md#patchadsasset) - Update an asset
* [patchAdsAudience](docs/sdks/ads/README.md#patchadsaudience) - Update an audience
* [patchAdsCampaign](docs/sdks/ads/README.md#patchadscampaign) - Update a campaign
* [patchAdsConversion](docs/sdks/ads/README.md#patchadsconversion) - Update a conversion
* [patchAdsCreative](docs/sdks/ads/README.md#patchadscreative) - Update a creative
* [patchAdsGroup](docs/sdks/ads/README.md#patchadsgroup) - Update a group
* [patchAdsInsertionorder](docs/sdks/ads/README.md#patchadsinsertionorder) - Update an insertionorder
* [patchAdsKeyword](docs/sdks/ads/README.md#patchadskeyword) - Update a keyword
* [patchAdsOrganization](docs/sdks/ads/README.md#patchadsorganization) - Update an organization
* [removeAdsAd](docs/sdks/ads/README.md#removeadsad) - Remove an ad
* [removeAdsAudience](docs/sdks/ads/README.md#removeadsaudience) - Remove an audience
* [removeAdsCampaign](docs/sdks/ads/README.md#removeadscampaign) - Remove a campaign
* [removeAdsConversion](docs/sdks/ads/README.md#removeadsconversion) - Remove a conversion
* [removeAdsCreative](docs/sdks/ads/README.md#removeadscreative) - Remove a creative
* [removeAdsGroup](docs/sdks/ads/README.md#removeadsgroup) - Remove a group
* [removeAdsInsertionorder](docs/sdks/ads/README.md#removeadsinsertionorder) - Remove an insertionorder
* [removeAdsKeyword](docs/sdks/ads/README.md#removeadskeyword) - Remove a keyword
* [removeAdsOrganization](docs/sdks/ads/README.md#removeadsorganization) - Remove an organization
* [updateAdsAd](docs/sdks/ads/README.md#updateadsad) - Update an ad
* [updateAdsAsset](docs/sdks/ads/README.md#updateadsasset) - Update an asset
* [updateAdsAudience](docs/sdks/ads/README.md#updateadsaudience) - Update an audience
* [updateAdsCampaign](docs/sdks/ads/README.md#updateadscampaign) - Update a campaign
* [updateAdsConversion](docs/sdks/ads/README.md#updateadsconversion) - Update a conversion
* [updateAdsCreative](docs/sdks/ads/README.md#updateadscreative) - Update a creative
* [updateAdsGroup](docs/sdks/ads/README.md#updateadsgroup) - Update a group
* [updateAdsInsertionorder](docs/sdks/ads/README.md#updateadsinsertionorder) - Update an insertionorder
* [updateAdsKeyword](docs/sdks/ads/README.md#updateadskeyword) - Update a keyword
* [updateAdsOrganization](docs/sdks/ads/README.md#updateadsorganization) - Update an organization

### [Affiliate](docs/sdks/affiliate/README.md)

* [createAffiliatePartner](docs/sdks/affiliate/README.md#createaffiliatepartner) - Create a partner
* [createAffiliateProgram](docs/sdks/affiliate/README.md#createaffiliateprogram) - Create a program
* [getAffiliateConversion](docs/sdks/affiliate/README.md#getaffiliateconversion) - Retrieve a conversion
* [getAffiliatePartner](docs/sdks/affiliate/README.md#getaffiliatepartner) - Retrieve a partner
* [getAffiliateProgram](docs/sdks/affiliate/README.md#getaffiliateprogram) - Retrieve a program
* [listAffiliateConversions](docs/sdks/affiliate/README.md#listaffiliateconversions) - List all conversions
* [listAffiliatePartners](docs/sdks/affiliate/README.md#listaffiliatepartners) - List all partners
* [listAffiliatePrograms](docs/sdks/affiliate/README.md#listaffiliateprograms) - List all programs
* [listAffiliateReports](docs/sdks/affiliate/README.md#listaffiliatereports) - List all reports
* [patchAffiliatePartner](docs/sdks/affiliate/README.md#patchaffiliatepartner) - Update a partner
* [patchAffiliateProgram](docs/sdks/affiliate/README.md#patchaffiliateprogram) - Update a program
* [removeAffiliatePartner](docs/sdks/affiliate/README.md#removeaffiliatepartner) - Remove a partner
* [removeAffiliateProgram](docs/sdks/affiliate/README.md#removeaffiliateprogram) - Remove a program
* [updateAffiliatePartner](docs/sdks/affiliate/README.md#updateaffiliatepartner) - Update a partner
* [updateAffiliateProgram](docs/sdks/affiliate/README.md#updateaffiliateprogram) - Update a program

### [Agedpayable](docs/sdks/agedpayable/README.md)

* [getAccountingAgedpayable](docs/sdks/agedpayable/README.md#getaccountingagedpayable) - Retrieve an agedpayable
* [listAccountingAgedpayables](docs/sdks/agedpayable/README.md#listaccountingagedpayables) - List all agedpayables

### [Agedreceivable](docs/sdks/agedreceivable/README.md)

* [getAccountingAgedreceivable](docs/sdks/agedreceivable/README.md#getaccountingagedreceivable) - Retrieve an agedreceivable
* [listAccountingAgedreceivables](docs/sdks/agedreceivable/README.md#listaccountingagedreceivables) - List all agedreceivables

### [Agent](docs/sdks/agent/README.md)

* [createGenaiAgent](docs/sdks/agent/README.md#creategenaiagent) - Create an agent
* [getGenaiAgent](docs/sdks/agent/README.md#getgenaiagent) - Retrieve an agent
* [listGenaiAgents](docs/sdks/agent/README.md#listgenaiagents) - List all agents
* [patchGenaiAgent](docs/sdks/agent/README.md#patchgenaiagent) - Update an agent
* [removeGenaiAgent](docs/sdks/agent/README.md#removegenaiagent) - Remove an agent
* [updateGenaiAgent](docs/sdks/agent/README.md#updategenaiagent) - Update an agent

### [Allergy](docs/sdks/allergy/README.md)

* [getHealthcareAllergy](docs/sdks/allergy/README.md#gethealthcareallergy) - Retrieve an allergy
* [listHealthcareAllergies](docs/sdks/allergy/README.md#listhealthcareallergies) - List all allergies

### [Allergyintolerance](docs/sdks/allergyintolerance/README.md)

* [getFhirAllergyintolerance](docs/sdks/allergyintolerance/README.md#getfhirallergyintolerance) - Read a AllergyIntolerance
* [listFhirAllergyintolerances](docs/sdks/allergyintolerance/README.md#listfhirallergyintolerances) - Search AllergyIntolerance resources

### [Analytics](docs/sdks/analytics/README.md)

* [createAnalyticsEvent](docs/sdks/analytics/README.md#createanalyticsevent) - Create an event
* [createAnalyticsProperty](docs/sdks/analytics/README.md#createanalyticsproperty) - Create a property
* [createAnalyticsVisitor](docs/sdks/analytics/README.md#createanalyticsvisitor) - Create a visitor
* [getAnalyticsEvent](docs/sdks/analytics/README.md#getanalyticsevent) - Retrieve an event
* [getAnalyticsProperty](docs/sdks/analytics/README.md#getanalyticsproperty) - Retrieve a property
* [getAnalyticsSession](docs/sdks/analytics/README.md#getanalyticssession) - Retrieve a session
* [getAnalyticsVisitor](docs/sdks/analytics/README.md#getanalyticsvisitor) - Retrieve a visitor
* [listAnalyticsEvents](docs/sdks/analytics/README.md#listanalyticsevents) - List all events
* [listAnalyticsProperties](docs/sdks/analytics/README.md#listanalyticsproperties) - List all properties
* [listAnalyticsReports](docs/sdks/analytics/README.md#listanalyticsreports) - List all reports
* [listAnalyticsSessions](docs/sdks/analytics/README.md#listanalyticssessions) - List all sessions
* [listAnalyticsVisitors](docs/sdks/analytics/README.md#listanalyticsvisitors) - List all visitors
* [patchAnalyticsProperty](docs/sdks/analytics/README.md#patchanalyticsproperty) - Update a property
* [patchAnalyticsVisitor](docs/sdks/analytics/README.md#patchanalyticsvisitor) - Update a visitor
* [removeAnalyticsProperty](docs/sdks/analytics/README.md#removeanalyticsproperty) - Remove a property
* [removeAnalyticsVisitor](docs/sdks/analytics/README.md#removeanalyticsvisitor) - Remove a visitor
* [updateAnalyticsProperty](docs/sdks/analytics/README.md#updateanalyticsproperty) - Update a property
* [updateAnalyticsVisitor](docs/sdks/analytics/README.md#updateanalyticsvisitor) - Update a visitor

### [Apicall](docs/sdks/apicall/README.md)

* [getUnifiedApicall](docs/sdks/apicall/README.md#getunifiedapicall) - Retrieve specific API Call by its ID
* [listUnifiedApicalls](docs/sdks/apicall/README.md#listunifiedapicalls) - Returns API Calls
* [listUnifiedApicallusages](docs/sdks/apicall/README.md#listunifiedapicallusages) - Returns API call usage

### [Application](docs/sdks/application/README.md)

* [createAtsApplication](docs/sdks/application/README.md#createatsapplication) - Create an application
* [getAtsApplication](docs/sdks/application/README.md#getatsapplication) - Retrieve an application
* [listAtsApplications](docs/sdks/application/README.md#listatsapplications) - List all applications
* [patchAtsApplication](docs/sdks/application/README.md#patchatsapplication) - Update an application
* [removeAtsApplication](docs/sdks/application/README.md#removeatsapplication) - Remove an application
* [updateAtsApplication](docs/sdks/application/README.md#updateatsapplication) - Update an application

### [Applicationstatus](docs/sdks/applicationstatus/README.md)

* [getAtsApplicationstatus](docs/sdks/applicationstatus/README.md#getatsapplicationstatus) - Retrieve an applicationstatus
* [listAtsApplicationstatuses](docs/sdks/applicationstatus/README.md#listatsapplicationstatuses) - List all applicationstatuses

### [Appointment](docs/sdks/appointment/README.md)

* [createDmsAppointment](docs/sdks/appointment/README.md#createdmsappointment) - Create an appointment
* [createHealthcareAppointment](docs/sdks/appointment/README.md#createhealthcareappointment) - Create an appointment
* [getDmsAppointment](docs/sdks/appointment/README.md#getdmsappointment) - Retrieve an appointment
* [getFhirAppointment](docs/sdks/appointment/README.md#getfhirappointment) - Read a Appointment
* [getHealthcareAppointment](docs/sdks/appointment/README.md#gethealthcareappointment) - Retrieve an appointment
* [listDmsAppointments](docs/sdks/appointment/README.md#listdmsappointments) - List all appointments
* [listFhirAppointments](docs/sdks/appointment/README.md#listfhirappointments) - Search Appointment resources
* [listHealthcareAppointments](docs/sdks/appointment/README.md#listhealthcareappointments) - List all appointments
* [patchDmsAppointment](docs/sdks/appointment/README.md#patchdmsappointment) - Update an appointment
* [patchHealthcareAppointment](docs/sdks/appointment/README.md#patchhealthcareappointment) - Update an appointment
* [removeDmsAppointment](docs/sdks/appointment/README.md#removedmsappointment) - Remove an appointment
* [removeHealthcareAppointment](docs/sdks/appointment/README.md#removehealthcareappointment) - Remove an appointment
* [updateDmsAppointment](docs/sdks/appointment/README.md#updatedmsappointment) - Update an appointment
* [updateHealthcareAppointment](docs/sdks/appointment/README.md#updatehealthcareappointment) - Update an appointment

### [Assessment](docs/sdks/assessment/README.md)

* [createAssessmentOrder](docs/sdks/assessment/README.md#createassessmentorder) - Create an order
* [createAssessmentPackage](docs/sdks/assessment/README.md#createassessmentpackage) - Create an assessment package
* [getAssessmentOrder](docs/sdks/assessment/README.md#getassessmentorder) - Retrieve an order
* [getAssessmentPackage](docs/sdks/assessment/README.md#getassessmentpackage) - Get an assessment package
* [listAssessmentPackages](docs/sdks/assessment/README.md#listassessmentpackages) - List assessment packages
* [patchAssessmentOrder](docs/sdks/assessment/README.md#patchassessmentorder) - Update an order
* [patchAssessmentPackage](docs/sdks/assessment/README.md#patchassessmentpackage) - Update an assessment package
* [removeAssessmentPackage](docs/sdks/assessment/README.md#removeassessmentpackage) - Delete an assessment package
* [updateAssessmentOrder](docs/sdks/assessment/README.md#updateassessmentorder) - Update an order
* [updateAssessmentPackage](docs/sdks/assessment/README.md#updateassessmentpackage) - Update an assessment package

### [Asset](docs/sdks/asset/README.md)

* [createAdsAsset](docs/sdks/asset/README.md#createadsasset) - Create an asset
* [getAdsAsset](docs/sdks/asset/README.md#getadsasset) - Retrieve an asset
* [listAdsAssets](docs/sdks/asset/README.md#listadsassets) - List all assets
* [patchAdsAsset](docs/sdks/asset/README.md#patchadsasset) - Update an asset
* [updateAdsAsset](docs/sdks/asset/README.md#updateadsasset) - Update an asset

### [Ats](docs/sdks/ats/README.md)

* [createAtsActivity](docs/sdks/ats/README.md#createatsactivity) - Create an activity
* [createAtsApplication](docs/sdks/ats/README.md#createatsapplication) - Create an application
* [createAtsCandidate](docs/sdks/ats/README.md#createatscandidate) - Create a candidate
* [createAtsCompany](docs/sdks/ats/README.md#createatscompany) - Create a company
* [createAtsDocument](docs/sdks/ats/README.md#createatsdocument) - Create a document
* [createAtsInterview](docs/sdks/ats/README.md#createatsinterview) - Create an interview
* [createAtsJob](docs/sdks/ats/README.md#createatsjob) - Create a job
* [createAtsScorecard](docs/sdks/ats/README.md#createatsscorecard) - Create a scorecard
* [getAtsActivity](docs/sdks/ats/README.md#getatsactivity) - Retrieve an activity
* [getAtsApplication](docs/sdks/ats/README.md#getatsapplication) - Retrieve an application
* [getAtsApplicationstatus](docs/sdks/ats/README.md#getatsapplicationstatus) - Retrieve an applicationstatus
* [getAtsCandidate](docs/sdks/ats/README.md#getatscandidate) - Retrieve a candidate
* [getAtsCompany](docs/sdks/ats/README.md#getatscompany) - Retrieve a company
* [getAtsDocument](docs/sdks/ats/README.md#getatsdocument) - Retrieve a document
* [getAtsInterview](docs/sdks/ats/README.md#getatsinterview) - Retrieve an interview
* [getAtsJob](docs/sdks/ats/README.md#getatsjob) - Retrieve a job
* [getAtsScorecard](docs/sdks/ats/README.md#getatsscorecard) - Retrieve a scorecard
* [listAtsActivities](docs/sdks/ats/README.md#listatsactivities) - List all activities
* [listAtsApplications](docs/sdks/ats/README.md#listatsapplications) - List all applications
* [listAtsApplicationstatuses](docs/sdks/ats/README.md#listatsapplicationstatuses) - List all applicationstatuses
* [listAtsCandidates](docs/sdks/ats/README.md#listatscandidates) - List all candidates
* [listAtsCompanies](docs/sdks/ats/README.md#listatscompanies) - List all companies
* [listAtsDocuments](docs/sdks/ats/README.md#listatsdocuments) - List all documents
* [listAtsInterviews](docs/sdks/ats/README.md#listatsinterviews) - List all interviews
* [listAtsJobs](docs/sdks/ats/README.md#listatsjobs) - List all jobs
* [listAtsScorecards](docs/sdks/ats/README.md#listatsscorecards) - List all scorecards
* [patchAtsActivity](docs/sdks/ats/README.md#patchatsactivity) - Update an activity
* [patchAtsApplication](docs/sdks/ats/README.md#patchatsapplication) - Update an application
* [patchAtsCandidate](docs/sdks/ats/README.md#patchatscandidate) - Update a candidate
* [patchAtsCompany](docs/sdks/ats/README.md#patchatscompany) - Update a company
* [patchAtsDocument](docs/sdks/ats/README.md#patchatsdocument) - Update a document
* [patchAtsInterview](docs/sdks/ats/README.md#patchatsinterview) - Update an interview
* [patchAtsJob](docs/sdks/ats/README.md#patchatsjob) - Update a job
* [patchAtsScorecard](docs/sdks/ats/README.md#patchatsscorecard) - Update a scorecard
* [removeAtsActivity](docs/sdks/ats/README.md#removeatsactivity) - Remove an activity
* [removeAtsApplication](docs/sdks/ats/README.md#removeatsapplication) - Remove an application
* [removeAtsCandidate](docs/sdks/ats/README.md#removeatscandidate) - Remove a candidate
* [removeAtsCompany](docs/sdks/ats/README.md#removeatscompany) - Remove a company
* [removeAtsDocument](docs/sdks/ats/README.md#removeatsdocument) - Remove a document
* [removeAtsInterview](docs/sdks/ats/README.md#removeatsinterview) - Remove an interview
* [removeAtsJob](docs/sdks/ats/README.md#removeatsjob) - Remove a job
* [removeAtsScorecard](docs/sdks/ats/README.md#removeatsscorecard) - Remove a scorecard
* [updateAtsActivity](docs/sdks/ats/README.md#updateatsactivity) - Update an activity
* [updateAtsApplication](docs/sdks/ats/README.md#updateatsapplication) - Update an application
* [updateAtsCandidate](docs/sdks/ats/README.md#updateatscandidate) - Update a candidate
* [updateAtsCompany](docs/sdks/ats/README.md#updateatscompany) - Update a company
* [updateAtsDocument](docs/sdks/ats/README.md#updateatsdocument) - Update a document
* [updateAtsInterview](docs/sdks/ats/README.md#updateatsinterview) - Update an interview
* [updateAtsJob](docs/sdks/ats/README.md#updateatsjob) - Update a job
* [updateAtsScorecard](docs/sdks/ats/README.md#updateatsscorecard) - Update a scorecard

### [Attendance](docs/sdks/attendance/README.md)

* [createHrisAttendance](docs/sdks/attendance/README.md#createhrisattendance) - Create an attendance
* [getHrisAttendance](docs/sdks/attendance/README.md#gethrisattendance) - Retrieve an attendance
* [listHrisAttendances](docs/sdks/attendance/README.md#listhrisattendances) - List all attendances
* [patchHrisAttendance](docs/sdks/attendance/README.md#patchhrisattendance) - Update an attendance
* [removeHrisAttendance](docs/sdks/attendance/README.md#removehrisattendance) - Remove an attendance
* [updateHrisAttendance](docs/sdks/attendance/README.md#updatehrisattendance) - Update an attendance

### [Audience](docs/sdks/audience/README.md)

* [createAdsAudience](docs/sdks/audience/README.md#createadsaudience) - Create an audience
* [getAdsAudience](docs/sdks/audience/README.md#getadsaudience) - Retrieve an audience
* [listAdsAudiences](docs/sdks/audience/README.md#listadsaudiences) - List all audiences
* [patchAdsAudience](docs/sdks/audience/README.md#patchadsaudience) - Update an audience
* [removeAdsAudience](docs/sdks/audience/README.md#removeadsaudience) - Remove an audience
* [updateAdsAudience](docs/sdks/audience/README.md#updateadsaudience) - Update an audience

### [Audiencemember](docs/sdks/audiencemember/README.md)

* [createAdsAudiencemember](docs/sdks/audiencemember/README.md#createadsaudiencemember) - Create an audiencemember

### [Audit](docs/sdks/audit/README.md)

* [createQmsAudit](docs/sdks/audit/README.md#createqmsaudit) - Create an audit
* [getQmsAudit](docs/sdks/audit/README.md#getqmsaudit) - Retrieve an audit
* [listQmsAudits](docs/sdks/audit/README.md#listqmsaudits) - List all audits
* [patchQmsAudit](docs/sdks/audit/README.md#patchqmsaudit) - Update an audit
* [updateQmsAudit](docs/sdks/audit/README.md#updateqmsaudit) - Update an audit

### [Auth](docs/sdks/auth/README.md)

* [getUnifiedIntegrationAuth](docs/sdks/auth/README.md#getunifiedintegrationauth) - Authorize or re-authorize a connection
* [getUnifiedIntegrationLogin](docs/sdks/auth/README.md#getunifiedintegrationlogin) - Sign in a user
* [getUnifiedIntegrationSaml](docs/sdks/auth/README.md#getunifiedintegrationsaml) - Sign in a user via SAML

### [Availability](docs/sdks/availability/README.md)

* [listCommerceAvailabilities](docs/sdks/availability/README.md#listcommerceavailabilities) - List all availabilities
* [listPropertyAvailabilities](docs/sdks/availability/README.md#listpropertyavailabilities) - List all availabilities

### [Balancesheet](docs/sdks/balancesheet/README.md)

* [getAccountingBalancesheet](docs/sdks/balancesheet/README.md#getaccountingbalancesheet) - Retrieve a balancesheet
* [listAccountingBalancesheets](docs/sdks/balancesheet/README.md#listaccountingbalancesheets) - List all balancesheets

### [Bankaccount](docs/sdks/bankaccount/README.md)

* [createHrisBankaccount](docs/sdks/bankaccount/README.md#createhrisbankaccount) - Create a bankaccount
* [getHrisBankaccount](docs/sdks/bankaccount/README.md#gethrisbankaccount) - Retrieve a bankaccount
* [listHrisBankaccounts](docs/sdks/bankaccount/README.md#listhrisbankaccounts) - List all bankaccounts
* [patchHrisBankaccount](docs/sdks/bankaccount/README.md#patchhrisbankaccount) - Update a bankaccount
* [removeHrisBankaccount](docs/sdks/bankaccount/README.md#removehrisbankaccount) - Remove a bankaccount
* [updateHrisBankaccount](docs/sdks/bankaccount/README.md#updatehrisbankaccount) - Update a bankaccount

### [Bankfeedaccount](docs/sdks/bankfeedaccount/README.md)

* [createAccountingBankfeedaccount](docs/sdks/bankfeedaccount/README.md#createaccountingbankfeedaccount) - Create a bankfeedaccount
* [getAccountingBankfeedaccount](docs/sdks/bankfeedaccount/README.md#getaccountingbankfeedaccount) - Retrieve a bankfeedaccount
* [listAccountingBankfeedaccounts](docs/sdks/bankfeedaccount/README.md#listaccountingbankfeedaccounts) - List all bankfeedaccounts
* [patchAccountingBankfeedaccount](docs/sdks/bankfeedaccount/README.md#patchaccountingbankfeedaccount) - Update a bankfeedaccount
* [removeAccountingBankfeedaccount](docs/sdks/bankfeedaccount/README.md#removeaccountingbankfeedaccount) - Remove a bankfeedaccount
* [updateAccountingBankfeedaccount](docs/sdks/bankfeedaccount/README.md#updateaccountingbankfeedaccount) - Update a bankfeedaccount

### [Bankfeedtransaction](docs/sdks/bankfeedtransaction/README.md)

* [createAccountingBankfeedtransaction](docs/sdks/bankfeedtransaction/README.md#createaccountingbankfeedtransaction) - Create a bankfeedtransaction
* [getAccountingBankfeedtransaction](docs/sdks/bankfeedtransaction/README.md#getaccountingbankfeedtransaction) - Retrieve a bankfeedtransaction
* [listAccountingBankfeedtransactions](docs/sdks/bankfeedtransaction/README.md#listaccountingbankfeedtransactions) - List all bankfeedtransactions
* [patchAccountingBankfeedtransaction](docs/sdks/bankfeedtransaction/README.md#patchaccountingbankfeedtransaction) - Update a bankfeedtransaction
* [removeAccountingBankfeedtransaction](docs/sdks/bankfeedtransaction/README.md#removeaccountingbankfeedtransaction) - Remove a bankfeedtransaction
* [updateAccountingBankfeedtransaction](docs/sdks/bankfeedtransaction/README.md#updateaccountingbankfeedtransaction) - Update a bankfeedtransaction

### [Benefit](docs/sdks/benefit/README.md)

* [createHrisBenefit](docs/sdks/benefit/README.md#createhrisbenefit) - Create a benefit
* [getHrisBenefit](docs/sdks/benefit/README.md#gethrisbenefit) - Retrieve a benefit
* [listHrisBenefits](docs/sdks/benefit/README.md#listhrisbenefits) - List all benefits
* [patchHrisBenefit](docs/sdks/benefit/README.md#patchhrisbenefit) - Update a benefit
* [removeHrisBenefit](docs/sdks/benefit/README.md#removehrisbenefit) - Remove a benefit
* [updateHrisBenefit](docs/sdks/benefit/README.md#updatehrisbenefit) - Update a benefit

### [Bill](docs/sdks/bill/README.md)

* [createAccountingBill](docs/sdks/bill/README.md#createaccountingbill) - Create a bill
* [getAccountingBill](docs/sdks/bill/README.md#getaccountingbill) - Retrieve a bill
* [listAccountingBills](docs/sdks/bill/README.md#listaccountingbills) - List all bills
* [patchAccountingBill](docs/sdks/bill/README.md#patchaccountingbill) - Update a bill
* [removeAccountingBill](docs/sdks/bill/README.md#removeaccountingbill) - Remove a bill
* [updateAccountingBill](docs/sdks/bill/README.md#updateaccountingbill) - Update a bill

### [Bomline](docs/sdks/bomline/README.md)

* [createPlmBomline](docs/sdks/bomline/README.md#createplmbomline) - Create a bomline
* [getPlmBomline](docs/sdks/bomline/README.md#getplmbomline) - Retrieve a bomline
* [listPlmBomlines](docs/sdks/bomline/README.md#listplmbomlines) - List all bomlines
* [patchPlmBomline](docs/sdks/bomline/README.md#patchplmbomline) - Update a bomline
* [removePlmBomline](docs/sdks/bomline/README.md#removeplmbomline) - Remove a bomline
* [updatePlmBomline](docs/sdks/bomline/README.md#updateplmbomline) - Update a bomline

### [Bot](docs/sdks/bot/README.md)

* [createCalendarBot](docs/sdks/bot/README.md#createcalendarbot) - Create a bot
* [getCalendarBot](docs/sdks/bot/README.md#getcalendarbot) - Retrieve a bot
* [listCalendarBots](docs/sdks/bot/README.md#listcalendarbots) - List all bots
* [patchCalendarBot](docs/sdks/bot/README.md#patchcalendarbot) - Update a bot
* [removeCalendarBot](docs/sdks/bot/README.md#removecalendarbot) - Remove a bot
* [updateCalendarBot](docs/sdks/bot/README.md#updatecalendarbot) - Update a bot

### [Branch](docs/sdks/branch/README.md)

* [createRepoBranch](docs/sdks/branch/README.md#createrepobranch) - Create a branch
* [getRepoBranch](docs/sdks/branch/README.md#getrepobranch) - Retrieve a branch
* [listRepoBranches](docs/sdks/branch/README.md#listrepobranches) - List all branches
* [patchRepoBranch](docs/sdks/branch/README.md#patchrepobranch) - Update a branch
* [removeRepoBranch](docs/sdks/branch/README.md#removerepobranch) - Remove a branch
* [updateRepoBranch](docs/sdks/branch/README.md#updaterepobranch) - Update a branch

### [Building](docs/sdks/building/README.md)

* [createPropertyBuilding](docs/sdks/building/README.md#createpropertybuilding) - Create a building
* [getPropertyBuilding](docs/sdks/building/README.md#getpropertybuilding) - Retrieve a building
* [listPropertyBuildings](docs/sdks/building/README.md#listpropertybuildings) - List all buildings
* [patchPropertyBuilding](docs/sdks/building/README.md#patchpropertybuilding) - Update a building
* [removePropertyBuilding](docs/sdks/building/README.md#removepropertybuilding) - Remove a building
* [updatePropertyBuilding](docs/sdks/building/README.md#updatepropertybuilding) - Update a building

### [Busy](docs/sdks/busy/README.md)

* [listCalendarBusies](docs/sdks/busy/README.md#listcalendarbusies) - List all busies

### [Calendar](docs/sdks/calendar/README.md)

* [createCalendarBot](docs/sdks/calendar/README.md#createcalendarbot) - Create a bot
* [createCalendarCalendar](docs/sdks/calendar/README.md#createcalendarcalendar) - Create a calendar
* [createCalendarEvent](docs/sdks/calendar/README.md#createcalendarevent) - Create an event
* [createCalendarLink](docs/sdks/calendar/README.md#createcalendarlink) - Create a link
* [createCalendarWebinar](docs/sdks/calendar/README.md#createcalendarwebinar) - Create a webinar
* [getCalendarBot](docs/sdks/calendar/README.md#getcalendarbot) - Retrieve a bot
* [getCalendarCalendar](docs/sdks/calendar/README.md#getcalendarcalendar) - Retrieve a calendar
* [getCalendarEvent](docs/sdks/calendar/README.md#getcalendarevent) - Retrieve an event
* [getCalendarLink](docs/sdks/calendar/README.md#getcalendarlink) - Retrieve a link
* [getCalendarLocation](docs/sdks/calendar/README.md#getcalendarlocation) - Retrieve a location
* [getCalendarRecording](docs/sdks/calendar/README.md#getcalendarrecording) - Retrieve a recording
* [getCalendarRoom](docs/sdks/calendar/README.md#getcalendarroom) - Retrieve a room
* [getCalendarWebinar](docs/sdks/calendar/README.md#getcalendarwebinar) - Retrieve a webinar
* [listCalendarBots](docs/sdks/calendar/README.md#listcalendarbots) - List all bots
* [listCalendarBusies](docs/sdks/calendar/README.md#listcalendarbusies) - List all busies
* [listCalendarCalendars](docs/sdks/calendar/README.md#listcalendarcalendars) - List all calendars
* [listCalendarEvents](docs/sdks/calendar/README.md#listcalendarevents) - List all events
* [listCalendarLinks](docs/sdks/calendar/README.md#listcalendarlinks) - List all links
* [listCalendarLocations](docs/sdks/calendar/README.md#listcalendarlocations) - List all locations
* [listCalendarRecordings](docs/sdks/calendar/README.md#listcalendarrecordings) - List all recordings
* [listCalendarRooms](docs/sdks/calendar/README.md#listcalendarrooms) - List all rooms
* [listCalendarWebinars](docs/sdks/calendar/README.md#listcalendarwebinars) - List all webinars
* [patchCalendarBot](docs/sdks/calendar/README.md#patchcalendarbot) - Update a bot
* [patchCalendarCalendar](docs/sdks/calendar/README.md#patchcalendarcalendar) - Update a calendar
* [patchCalendarEvent](docs/sdks/calendar/README.md#patchcalendarevent) - Update an event
* [patchCalendarLink](docs/sdks/calendar/README.md#patchcalendarlink) - Update a link
* [patchCalendarWebinar](docs/sdks/calendar/README.md#patchcalendarwebinar) - Update a webinar
* [removeCalendarBot](docs/sdks/calendar/README.md#removecalendarbot) - Remove a bot
* [removeCalendarCalendar](docs/sdks/calendar/README.md#removecalendarcalendar) - Remove a calendar
* [removeCalendarEvent](docs/sdks/calendar/README.md#removecalendarevent) - Remove an event
* [removeCalendarLink](docs/sdks/calendar/README.md#removecalendarlink) - Remove a link
* [removeCalendarWebinar](docs/sdks/calendar/README.md#removecalendarwebinar) - Remove a webinar
* [updateCalendarBot](docs/sdks/calendar/README.md#updatecalendarbot) - Update a bot
* [updateCalendarCalendar](docs/sdks/calendar/README.md#updatecalendarcalendar) - Update a calendar
* [updateCalendarEvent](docs/sdks/calendar/README.md#updatecalendarevent) - Update an event
* [updateCalendarLink](docs/sdks/calendar/README.md#updatecalendarlink) - Update a link
* [updateCalendarWebinar](docs/sdks/calendar/README.md#updatecalendarwebinar) - Update a webinar

### [Call](docs/sdks/call/README.md)

* [createUcCall](docs/sdks/call/README.md#createuccall) - Create a call
* [getUcCall](docs/sdks/call/README.md#getuccall) - Retrieve a call
* [listUcCalls](docs/sdks/call/README.md#listuccalls) - List all calls
* [patchUcCall](docs/sdks/call/README.md#patchuccall) - Update a call
* [updateUcCall](docs/sdks/call/README.md#updateuccall) - Update a call

### [Campaign](docs/sdks/campaign/README.md)

* [createAdsCampaign](docs/sdks/campaign/README.md#createadscampaign) - Create a campaign
* [createMartechCampaign](docs/sdks/campaign/README.md#createmartechcampaign) - Create a campaign
* [getAdsCampaign](docs/sdks/campaign/README.md#getadscampaign) - Retrieve a campaign
* [getMartechCampaign](docs/sdks/campaign/README.md#getmartechcampaign) - Retrieve a campaign
* [listAdsCampaigns](docs/sdks/campaign/README.md#listadscampaigns) - List all campaigns
* [listMartechCampaigns](docs/sdks/campaign/README.md#listmartechcampaigns) - List all campaigns
* [patchAdsCampaign](docs/sdks/campaign/README.md#patchadscampaign) - Update a campaign
* [patchMartechCampaign](docs/sdks/campaign/README.md#patchmartechcampaign) - Update a campaign
* [removeAdsCampaign](docs/sdks/campaign/README.md#removeadscampaign) - Remove a campaign
* [removeMartechCampaign](docs/sdks/campaign/README.md#removemartechcampaign) - Remove a campaign
* [updateAdsCampaign](docs/sdks/campaign/README.md#updateadscampaign) - Update a campaign
* [updateMartechCampaign](docs/sdks/campaign/README.md#updatemartechcampaign) - Update a campaign

### [Candidate](docs/sdks/candidate/README.md)

* [createAtsCandidate](docs/sdks/candidate/README.md#createatscandidate) - Create a candidate
* [getAtsCandidate](docs/sdks/candidate/README.md#getatscandidate) - Retrieve a candidate
* [listAtsCandidates](docs/sdks/candidate/README.md#listatscandidates) - List all candidates
* [patchAtsCandidate](docs/sdks/candidate/README.md#patchatscandidate) - Update a candidate
* [removeAtsCandidate](docs/sdks/candidate/README.md#removeatscandidate) - Remove a candidate
* [updateAtsCandidate](docs/sdks/candidate/README.md#updateatscandidate) - Update a candidate

### [Careplan](docs/sdks/careplan/README.md)

* [getFhirCareplan](docs/sdks/careplan/README.md#getfhircareplan) - Read a CarePlan
* [getHealthcareCareplan](docs/sdks/careplan/README.md#gethealthcarecareplan) - Retrieve a careplan
* [listFhirCareplans](docs/sdks/careplan/README.md#listfhircareplans) - Search CarePlan resources
* [listHealthcareCareplans](docs/sdks/careplan/README.md#listhealthcarecareplans) - List all careplans

### [Carrier](docs/sdks/carrier/README.md)

* [getShippingCarrier](docs/sdks/carrier/README.md#getshippingcarrier) - Retrieve a carrier
* [listShippingCarriers](docs/sdks/carrier/README.md#listshippingcarriers) - List all carriers

### [Cashflow](docs/sdks/cashflow/README.md)

* [getAccountingCashflow](docs/sdks/cashflow/README.md#getaccountingcashflow) - Retrieve a cashflow
* [listAccountingCashflows](docs/sdks/cashflow/README.md#listaccountingcashflows) - List all cashflows

### [Category](docs/sdks/category/README.md)

* [createAccountingCategory](docs/sdks/category/README.md#createaccountingcategory) - Create a category
* [createTicketingCategory](docs/sdks/category/README.md#createticketingcategory) - Create a category
* [getAccountingCategory](docs/sdks/category/README.md#getaccountingcategory) - Retrieve a category
* [getPlmCategory](docs/sdks/category/README.md#getplmcategory) - Retrieve a category
* [getTicketingCategory](docs/sdks/category/README.md#getticketingcategory) - Retrieve a category
* [listAccountingCategories](docs/sdks/category/README.md#listaccountingcategories) - List all categories
* [listPlmCategories](docs/sdks/category/README.md#listplmcategories) - List all categories
* [listTicketingCategories](docs/sdks/category/README.md#listticketingcategories) - List all categories
* [patchAccountingCategory](docs/sdks/category/README.md#patchaccountingcategory) - Update a category
* [patchTicketingCategory](docs/sdks/category/README.md#patchticketingcategory) - Update a category
* [removeAccountingCategory](docs/sdks/category/README.md#removeaccountingcategory) - Remove a category
* [removeTicketingCategory](docs/sdks/category/README.md#removeticketingcategory) - Remove a category
* [updateAccountingCategory](docs/sdks/category/README.md#updateaccountingcategory) - Update a category
* [updateTicketingCategory](docs/sdks/category/README.md#updateticketingcategory) - Update a category

### [Cdp](docs/sdks/cdp/README.md)

* [createCdpActivation](docs/sdks/cdp/README.md#createcdpactivation) - Create an activation
* [createCdpDestination](docs/sdks/cdp/README.md#createcdpdestination) - Create a destination
* [createCdpEvent](docs/sdks/cdp/README.md#createcdpevent) - Create an event
* [createCdpProfile](docs/sdks/cdp/README.md#createcdpprofile) - Create a profile
* [createCdpSegment](docs/sdks/cdp/README.md#createcdpsegment) - Create a segment
* [createCdpSource](docs/sdks/cdp/README.md#createcdpsource) - Create a source
* [getCdpActivation](docs/sdks/cdp/README.md#getcdpactivation) - Retrieve an activation
* [getCdpDestination](docs/sdks/cdp/README.md#getcdpdestination) - Retrieve a destination
* [getCdpEvent](docs/sdks/cdp/README.md#getcdpevent) - Retrieve an event
* [getCdpProfile](docs/sdks/cdp/README.md#getcdpprofile) - Retrieve a profile
* [getCdpSegment](docs/sdks/cdp/README.md#getcdpsegment) - Retrieve a segment
* [getCdpSource](docs/sdks/cdp/README.md#getcdpsource) - Retrieve a source
* [listCdpActivations](docs/sdks/cdp/README.md#listcdpactivations) - List all activations
* [listCdpDestinations](docs/sdks/cdp/README.md#listcdpdestinations) - List all destinations
* [listCdpEvents](docs/sdks/cdp/README.md#listcdpevents) - List all events
* [listCdpProfiles](docs/sdks/cdp/README.md#listcdpprofiles) - List all profiles
* [listCdpSegments](docs/sdks/cdp/README.md#listcdpsegments) - List all segments
* [listCdpSources](docs/sdks/cdp/README.md#listcdpsources) - List all sources
* [patchCdpActivation](docs/sdks/cdp/README.md#patchcdpactivation) - Update an activation
* [patchCdpDestination](docs/sdks/cdp/README.md#patchcdpdestination) - Update a destination
* [patchCdpEvent](docs/sdks/cdp/README.md#patchcdpevent) - Update an event
* [patchCdpProfile](docs/sdks/cdp/README.md#patchcdpprofile) - Update a profile
* [patchCdpSegment](docs/sdks/cdp/README.md#patchcdpsegment) - Update a segment
* [patchCdpSource](docs/sdks/cdp/README.md#patchcdpsource) - Update a source
* [removeCdpActivation](docs/sdks/cdp/README.md#removecdpactivation) - Remove an activation
* [removeCdpDestination](docs/sdks/cdp/README.md#removecdpdestination) - Remove a destination
* [removeCdpEvent](docs/sdks/cdp/README.md#removecdpevent) - Remove an event
* [removeCdpProfile](docs/sdks/cdp/README.md#removecdpprofile) - Remove a profile
* [removeCdpSegment](docs/sdks/cdp/README.md#removecdpsegment) - Remove a segment
* [removeCdpSource](docs/sdks/cdp/README.md#removecdpsource) - Remove a source
* [updateCdpActivation](docs/sdks/cdp/README.md#updatecdpactivation) - Update an activation
* [updateCdpDestination](docs/sdks/cdp/README.md#updatecdpdestination) - Update a destination
* [updateCdpEvent](docs/sdks/cdp/README.md#updatecdpevent) - Update an event
* [updateCdpProfile](docs/sdks/cdp/README.md#updatecdpprofile) - Update a profile
* [updateCdpSegment](docs/sdks/cdp/README.md#updatecdpsegment) - Update a segment
* [updateCdpSource](docs/sdks/cdp/README.md#updatecdpsource) - Update a source

### [Change](docs/sdks/change/README.md)

* [createPlmChange](docs/sdks/change/README.md#createplmchange) - Create a change
* [getPlmChange](docs/sdks/change/README.md#getplmchange) - Retrieve a change
* [getTaskChange](docs/sdks/change/README.md#gettaskchange) - Retrieve a change
* [listPlmChanges](docs/sdks/change/README.md#listplmchanges) - List all changes
* [listTaskChanges](docs/sdks/change/README.md#listtaskchanges) - List all changes
* [patchPlmChange](docs/sdks/change/README.md#patchplmchange) - Update a change
* [updatePlmChange](docs/sdks/change/README.md#updateplmchange) - Update a change

### [Channel](docs/sdks/channel/README.md)

* [createMessagingChannel](docs/sdks/channel/README.md#createmessagingchannel) - Create a channel
* [getMessagingChannel](docs/sdks/channel/README.md#getmessagingchannel) - Retrieve a channel
* [listMessagingChannels](docs/sdks/channel/README.md#listmessagingchannels) - List all channels
* [patchMessagingChannel](docs/sdks/channel/README.md#patchmessagingchannel) - Update a channel
* [removeMessagingChannel](docs/sdks/channel/README.md#removemessagingchannel) - Remove a channel
* [updateMessagingChannel](docs/sdks/channel/README.md#updatemessagingchannel) - Update a channel

### [Charge](docs/sdks/charge/README.md)

* [createPropertyCharge](docs/sdks/charge/README.md#createpropertycharge) - Create a charge
* [getPropertyCharge](docs/sdks/charge/README.md#getpropertycharge) - Retrieve a charge
* [listPropertyCharges](docs/sdks/charge/README.md#listpropertycharges) - List all charges
* [patchPropertyCharge](docs/sdks/charge/README.md#patchpropertycharge) - Update a charge
* [removePropertyCharge](docs/sdks/charge/README.md#removepropertycharge) - Remove a charge
* [updatePropertyCharge](docs/sdks/charge/README.md#updatepropertycharge) - Update a charge

### [Class](docs/sdks/class/README.md)

* [createLmsClass](docs/sdks/class/README.md#createlmsclass) - Create a class
* [getLmsClass](docs/sdks/class/README.md#getlmsclass) - Retrieve a class
* [listLmsClasses](docs/sdks/class/README.md#listlmsclasses) - List all classes
* [patchLmsClass](docs/sdks/class/README.md#patchlmsclass) - Update a class
* [removeLmsClass](docs/sdks/class/README.md#removelmsclass) - Remove a class
* [updateLmsClass](docs/sdks/class/README.md#updatelmsclass) - Update a class

### [Clubs](docs/sdks/clubs/README.md)

* [getClubsActivity](docs/sdks/clubs/README.md#getclubsactivity) - Retrieve an activity
* [getClubsEvent](docs/sdks/clubs/README.md#getclubsevent) - Retrieve an event
* [getClubsGroup](docs/sdks/clubs/README.md#getclubsgroup) - Retrieve a group
* [getClubsLocation](docs/sdks/clubs/README.md#getclubslocation) - Retrieve a location
* [getClubsMember](docs/sdks/clubs/README.md#getclubsmember) - Retrieve a member
* [listClubsActivities](docs/sdks/clubs/README.md#listclubsactivities) - List all activities
* [listClubsEvents](docs/sdks/clubs/README.md#listclubsevents) - List all events
* [listClubsGroups](docs/sdks/clubs/README.md#listclubsgroups) - List all groups
* [listClubsLocations](docs/sdks/clubs/README.md#listclubslocations) - List all locations
* [listClubsMembers](docs/sdks/clubs/README.md#listclubsmembers) - List all members

### [Collection](docs/sdks/collection/README.md)

* [createCommerceCollection](docs/sdks/collection/README.md#createcommercecollection) - Create a collection
* [createLmsCollection](docs/sdks/collection/README.md#createlmscollection) - Create a collection
* [getCommerceCollection](docs/sdks/collection/README.md#getcommercecollection) - Retrieve a collection
* [getLmsCollection](docs/sdks/collection/README.md#getlmscollection) - Retrieve a collection
* [listCommerceCollections](docs/sdks/collection/README.md#listcommercecollections) - List all collections
* [listLmsCollections](docs/sdks/collection/README.md#listlmscollections) - List all collections
* [patchCommerceCollection](docs/sdks/collection/README.md#patchcommercecollection) - Update a collection
* [patchLmsCollection](docs/sdks/collection/README.md#patchlmscollection) - Update a collection
* [removeCommerceCollection](docs/sdks/collection/README.md#removecommercecollection) - Remove a collection
* [removeLmsCollection](docs/sdks/collection/README.md#removelmscollection) - Remove a collection
* [updateCommerceCollection](docs/sdks/collection/README.md#updatecommercecollection) - Update a collection
* [updateLmsCollection](docs/sdks/collection/README.md#updatelmscollection) - Update a collection

### [Comment](docs/sdks/comment/README.md)

* [createKmsComment](docs/sdks/comment/README.md#createkmscomment) - Create a comment
* [createSocialComment](docs/sdks/comment/README.md#createsocialcomment) - Create a comment
* [createTaskComment](docs/sdks/comment/README.md#createtaskcomment) - Create a comment
* [createUcComment](docs/sdks/comment/README.md#createuccomment) - Create a comment
* [getKmsComment](docs/sdks/comment/README.md#getkmscomment) - Retrieve a comment
* [getSocialComment](docs/sdks/comment/README.md#getsocialcomment) - Retrieve a comment
* [getTaskComment](docs/sdks/comment/README.md#gettaskcomment) - Retrieve a comment
* [getUcComment](docs/sdks/comment/README.md#getuccomment) - Retrieve a comment
* [listKmsComments](docs/sdks/comment/README.md#listkmscomments) - List all comments
* [listSocialComments](docs/sdks/comment/README.md#listsocialcomments) - List all comments
* [listTaskComments](docs/sdks/comment/README.md#listtaskcomments) - List all comments
* [listUcComments](docs/sdks/comment/README.md#listuccomments) - List all comments
* [patchKmsComment](docs/sdks/comment/README.md#patchkmscomment) - Update a comment
* [patchSocialComment](docs/sdks/comment/README.md#patchsocialcomment) - Update a comment
* [patchTaskComment](docs/sdks/comment/README.md#patchtaskcomment) - Update a comment
* [patchUcComment](docs/sdks/comment/README.md#patchuccomment) - Update a comment
* [removeKmsComment](docs/sdks/comment/README.md#removekmscomment) - Remove a comment
* [removeSocialComment](docs/sdks/comment/README.md#removesocialcomment) - Remove a comment
* [removeTaskComment](docs/sdks/comment/README.md#removetaskcomment) - Remove a comment
* [removeUcComment](docs/sdks/comment/README.md#removeuccomment) - Remove a comment
* [updateKmsComment](docs/sdks/comment/README.md#updatekmscomment) - Update a comment
* [updateSocialComment](docs/sdks/comment/README.md#updatesocialcomment) - Update a comment
* [updateTaskComment](docs/sdks/comment/README.md#updatetaskcomment) - Update a comment
* [updateUcComment](docs/sdks/comment/README.md#updateuccomment) - Update a comment

### [Commerce](docs/sdks/commerce/README.md)

* [createCommerceCollection](docs/sdks/commerce/README.md#createcommercecollection) - Create a collection
* [createCommerceInventory](docs/sdks/commerce/README.md#createcommerceinventory) - Create an inventory
* [createCommerceItem](docs/sdks/commerce/README.md#createcommerceitem) - Create an item
* [createCommerceItemvariant](docs/sdks/commerce/README.md#createcommerceitemvariant) - Create an itemvariant
* [createCommerceLocation](docs/sdks/commerce/README.md#createcommercelocation) - Create a location
* [createCommerceReservation](docs/sdks/commerce/README.md#createcommercereservation) - Create a reservation
* [createCommerceReview](docs/sdks/commerce/README.md#createcommercereview) - Create a review
* [createCommerceSaleschannel](docs/sdks/commerce/README.md#createcommercesaleschannel) - Create a saleschannel
* [getCommerceCollection](docs/sdks/commerce/README.md#getcommercecollection) - Retrieve a collection
* [getCommerceInventory](docs/sdks/commerce/README.md#getcommerceinventory) - Retrieve an inventory
* [getCommerceItem](docs/sdks/commerce/README.md#getcommerceitem) - Retrieve an item
* [getCommerceItemvariant](docs/sdks/commerce/README.md#getcommerceitemvariant) - Retrieve an itemvariant
* [getCommerceLocation](docs/sdks/commerce/README.md#getcommercelocation) - Retrieve a location
* [getCommerceReservation](docs/sdks/commerce/README.md#getcommercereservation) - Retrieve a reservation
* [getCommerceReturn](docs/sdks/commerce/README.md#getcommercereturn) - Retrieve a return
* [getCommerceReview](docs/sdks/commerce/README.md#getcommercereview) - Retrieve a review
* [getCommerceSaleschannel](docs/sdks/commerce/README.md#getcommercesaleschannel) - Retrieve a saleschannel
* [getCommerceTable](docs/sdks/commerce/README.md#getcommercetable) - Retrieve a table
* [listCommerceAvailabilities](docs/sdks/commerce/README.md#listcommerceavailabilities) - List all availabilities
* [listCommerceCollections](docs/sdks/commerce/README.md#listcommercecollections) - List all collections
* [listCommerceInventories](docs/sdks/commerce/README.md#listcommerceinventories) - List all inventories
* [listCommerceItems](docs/sdks/commerce/README.md#listcommerceitems) - List all items
* [listCommerceItemvariants](docs/sdks/commerce/README.md#listcommerceitemvariants) - List all itemvariants
* [listCommerceLocations](docs/sdks/commerce/README.md#listcommercelocations) - List all locations
* [listCommerceReservations](docs/sdks/commerce/README.md#listcommercereservations) - List all reservations
* [listCommerceReturns](docs/sdks/commerce/README.md#listcommercereturns) - List all returns
* [listCommerceReviews](docs/sdks/commerce/README.md#listcommercereviews) - List all reviews
* [listCommerceSaleschannels](docs/sdks/commerce/README.md#listcommercesaleschannels) - List all saleschannels
* [listCommerceTables](docs/sdks/commerce/README.md#listcommercetables) - List all tables
* [patchCommerceCollection](docs/sdks/commerce/README.md#patchcommercecollection) - Update a collection
* [patchCommerceInventory](docs/sdks/commerce/README.md#patchcommerceinventory) - Update an inventory
* [patchCommerceItem](docs/sdks/commerce/README.md#patchcommerceitem) - Update an item
* [patchCommerceItemvariant](docs/sdks/commerce/README.md#patchcommerceitemvariant) - Update an itemvariant
* [patchCommerceLocation](docs/sdks/commerce/README.md#patchcommercelocation) - Update a location
* [patchCommerceReservation](docs/sdks/commerce/README.md#patchcommercereservation) - Update a reservation
* [patchCommerceReview](docs/sdks/commerce/README.md#patchcommercereview) - Update a review
* [patchCommerceSaleschannel](docs/sdks/commerce/README.md#patchcommercesaleschannel) - Update a saleschannel
* [removeCommerceCollection](docs/sdks/commerce/README.md#removecommercecollection) - Remove a collection
* [removeCommerceInventory](docs/sdks/commerce/README.md#removecommerceinventory) - Remove an inventory
* [removeCommerceItem](docs/sdks/commerce/README.md#removecommerceitem) - Remove an item
* [removeCommerceItemvariant](docs/sdks/commerce/README.md#removecommerceitemvariant) - Remove an itemvariant
* [removeCommerceLocation](docs/sdks/commerce/README.md#removecommercelocation) - Remove a location
* [removeCommerceReservation](docs/sdks/commerce/README.md#removecommercereservation) - Remove a reservation
* [removeCommerceReview](docs/sdks/commerce/README.md#removecommercereview) - Remove a review
* [removeCommerceSaleschannel](docs/sdks/commerce/README.md#removecommercesaleschannel) - Remove a saleschannel
* [updateCommerceCollection](docs/sdks/commerce/README.md#updatecommercecollection) - Update a collection
* [updateCommerceInventory](docs/sdks/commerce/README.md#updatecommerceinventory) - Update an inventory
* [updateCommerceItem](docs/sdks/commerce/README.md#updatecommerceitem) - Update an item
* [updateCommerceItemvariant](docs/sdks/commerce/README.md#updatecommerceitemvariant) - Update an itemvariant
* [updateCommerceLocation](docs/sdks/commerce/README.md#updatecommercelocation) - Update a location
* [updateCommerceReservation](docs/sdks/commerce/README.md#updatecommercereservation) - Update a reservation
* [updateCommerceReview](docs/sdks/commerce/README.md#updatecommercereview) - Update a review
* [updateCommerceSaleschannel](docs/sdks/commerce/README.md#updatecommercesaleschannel) - Update a saleschannel

### [Commit](docs/sdks/commit/README.md)

* [createRepoCommit](docs/sdks/commit/README.md#createrepocommit) - Create a commit
* [getRepoCommit](docs/sdks/commit/README.md#getrepocommit) - Retrieve a commit
* [listRepoCommits](docs/sdks/commit/README.md#listrepocommits) - List all commits
* [patchRepoCommit](docs/sdks/commit/README.md#patchrepocommit) - Update a commit
* [removeRepoCommit](docs/sdks/commit/README.md#removerepocommit) - Remove a commit
* [updateRepoCommit](docs/sdks/commit/README.md#updaterepocommit) - Update a commit

### [Company](docs/sdks/company/README.md)

* [createAtsCompany](docs/sdks/company/README.md#createatscompany) - Create a company
* [createCrmCompany](docs/sdks/company/README.md#createcrmcompany) - Create a company
* [createHrisCompany](docs/sdks/company/README.md#createhriscompany) - Create a company
* [getAtsCompany](docs/sdks/company/README.md#getatscompany) - Retrieve a company
* [getCrmCompany](docs/sdks/company/README.md#getcrmcompany) - Retrieve a company
* [getHrisCompany](docs/sdks/company/README.md#gethriscompany) - Retrieve a company
* [listAtsCompanies](docs/sdks/company/README.md#listatscompanies) - List all companies
* [listCrmCompanies](docs/sdks/company/README.md#listcrmcompanies) - List all companies
* [listEnrichCompanies](docs/sdks/company/README.md#listenrichcompanies) - Retrieve enrichment information for a company
* [listHrisCompanies](docs/sdks/company/README.md#listhriscompanies) - List all companies
* [patchAtsCompany](docs/sdks/company/README.md#patchatscompany) - Update a company
* [patchCrmCompany](docs/sdks/company/README.md#patchcrmcompany) - Update a company
* [patchHrisCompany](docs/sdks/company/README.md#patchhriscompany) - Update a company
* [removeAtsCompany](docs/sdks/company/README.md#removeatscompany) - Remove a company
* [removeCrmCompany](docs/sdks/company/README.md#removecrmcompany) - Remove a company
* [removeHrisCompany](docs/sdks/company/README.md#removehriscompany) - Remove a company
* [searchEnrichCompanies](docs/sdks/company/README.md#searchenrichcompanies) - Search for companies
* [updateAtsCompany](docs/sdks/company/README.md#updateatscompany) - Update a company
* [updateCrmCompany](docs/sdks/company/README.md#updatecrmcompany) - Update a company
* [updateHrisCompany](docs/sdks/company/README.md#updatehriscompany) - Update a company

### [Compute](docs/sdks/compute/README.md)

* [createComputeDeployment](docs/sdks/compute/README.md#createcomputedeployment) - Create a deployment
* [createComputeDomain](docs/sdks/compute/README.md#createcomputedomain) - Create a domain
* [createComputeEnvvar](docs/sdks/compute/README.md#createcomputeenvvar) - Create an envvar
* [createComputeInstance](docs/sdks/compute/README.md#createcomputeinstance) - Create an instance
* [createComputeKey](docs/sdks/compute/README.md#createcomputekey) - Create a key
* [createComputeService](docs/sdks/compute/README.md#createcomputeservice) - Create a service
* [createComputeSnapshot](docs/sdks/compute/README.md#createcomputesnapshot) - Create a snapshot
* [createComputeTemplate](docs/sdks/compute/README.md#createcomputetemplate) - Create a template
* [createComputeVolume](docs/sdks/compute/README.md#createcomputevolume) - Create a volume
* [getComputeDeployment](docs/sdks/compute/README.md#getcomputedeployment) - Retrieve a deployment
* [getComputeDomain](docs/sdks/compute/README.md#getcomputedomain) - Retrieve a domain
* [getComputeEnvvar](docs/sdks/compute/README.md#getcomputeenvvar) - Retrieve an envvar
* [getComputeGputype](docs/sdks/compute/README.md#getcomputegputype) - Retrieve a gputype
* [getComputeInstance](docs/sdks/compute/README.md#getcomputeinstance) - Retrieve an instance
* [getComputeKey](docs/sdks/compute/README.md#getcomputekey) - Retrieve a key
* [getComputeRegion](docs/sdks/compute/README.md#getcomputeregion) - Retrieve a region
* [getComputeService](docs/sdks/compute/README.md#getcomputeservice) - Retrieve a service
* [getComputeSnapshot](docs/sdks/compute/README.md#getcomputesnapshot) - Retrieve a snapshot
* [getComputeTemplate](docs/sdks/compute/README.md#getcomputetemplate) - Retrieve a template
* [getComputeVolume](docs/sdks/compute/README.md#getcomputevolume) - Retrieve a volume
* [listComputeDeployments](docs/sdks/compute/README.md#listcomputedeployments) - List all deployments
* [listComputeDomains](docs/sdks/compute/README.md#listcomputedomains) - List all domains
* [listComputeEnvvars](docs/sdks/compute/README.md#listcomputeenvvars) - List all envvars
* [listComputeGputypes](docs/sdks/compute/README.md#listcomputegputypes) - List all gputypes
* [listComputeInstances](docs/sdks/compute/README.md#listcomputeinstances) - List all instances
* [listComputeKeys](docs/sdks/compute/README.md#listcomputekeys) - List all keys
* [listComputeRegions](docs/sdks/compute/README.md#listcomputeregions) - List all regions
* [listComputeServices](docs/sdks/compute/README.md#listcomputeservices) - List all services
* [listComputeSnapshots](docs/sdks/compute/README.md#listcomputesnapshots) - List all snapshots
* [listComputeTemplates](docs/sdks/compute/README.md#listcomputetemplates) - List all templates
* [listComputeUsages](docs/sdks/compute/README.md#listcomputeusages) - List all usages
* [listComputeVolumes](docs/sdks/compute/README.md#listcomputevolumes) - List all volumes
* [patchComputeDeployment](docs/sdks/compute/README.md#patchcomputedeployment) - Update a deployment
* [patchComputeDomain](docs/sdks/compute/README.md#patchcomputedomain) - Update a domain
* [patchComputeEnvvar](docs/sdks/compute/README.md#patchcomputeenvvar) - Update an envvar
* [patchComputeInstance](docs/sdks/compute/README.md#patchcomputeinstance) - Update an instance
* [patchComputeKey](docs/sdks/compute/README.md#patchcomputekey) - Update a key
* [patchComputeService](docs/sdks/compute/README.md#patchcomputeservice) - Update a service
* [patchComputeSnapshot](docs/sdks/compute/README.md#patchcomputesnapshot) - Update a snapshot
* [patchComputeTemplate](docs/sdks/compute/README.md#patchcomputetemplate) - Update a template
* [patchComputeVolume](docs/sdks/compute/README.md#patchcomputevolume) - Update a volume
* [removeComputeDeployment](docs/sdks/compute/README.md#removecomputedeployment) - Remove a deployment
* [removeComputeDomain](docs/sdks/compute/README.md#removecomputedomain) - Remove a domain
* [removeComputeEnvvar](docs/sdks/compute/README.md#removecomputeenvvar) - Remove an envvar
* [removeComputeInstance](docs/sdks/compute/README.md#removecomputeinstance) - Remove an instance
* [removeComputeKey](docs/sdks/compute/README.md#removecomputekey) - Remove a key
* [removeComputeService](docs/sdks/compute/README.md#removecomputeservice) - Remove a service
* [removeComputeSnapshot](docs/sdks/compute/README.md#removecomputesnapshot) - Remove a snapshot
* [removeComputeTemplate](docs/sdks/compute/README.md#removecomputetemplate) - Remove a template
* [removeComputeVolume](docs/sdks/compute/README.md#removecomputevolume) - Remove a volume
* [updateComputeDeployment](docs/sdks/compute/README.md#updatecomputedeployment) - Update a deployment
* [updateComputeDomain](docs/sdks/compute/README.md#updatecomputedomain) - Update a domain
* [updateComputeEnvvar](docs/sdks/compute/README.md#updatecomputeenvvar) - Update an envvar
* [updateComputeInstance](docs/sdks/compute/README.md#updatecomputeinstance) - Update an instance
* [updateComputeKey](docs/sdks/compute/README.md#updatecomputekey) - Update a key
* [updateComputeService](docs/sdks/compute/README.md#updatecomputeservice) - Update a service
* [updateComputeSnapshot](docs/sdks/compute/README.md#updatecomputesnapshot) - Update a snapshot
* [updateComputeTemplate](docs/sdks/compute/README.md#updatecomputetemplate) - Update a template
* [updateComputeVolume](docs/sdks/compute/README.md#updatecomputevolume) - Update a volume

### [Condition](docs/sdks/condition/README.md)

* [getFhirCondition](docs/sdks/condition/README.md#getfhircondition) - Read a Condition
* [getHealthcareCondition](docs/sdks/condition/README.md#gethealthcarecondition) - Retrieve a condition
* [listFhirConditions](docs/sdks/condition/README.md#listfhirconditions) - Search Condition resources
* [listHealthcareConditions](docs/sdks/condition/README.md#listhealthcareconditions) - List all conditions

### [Connection](docs/sdks/connection/README.md)

* [createUnifiedConnection](docs/sdks/connection/README.md#createunifiedconnection) - Create connection
* [createUnifiedConnectionReauth](docs/sdks/connection/README.md#createunifiedconnectionreauth) - Create a re-authorization token for a connection
* [getUnifiedConnection](docs/sdks/connection/README.md#getunifiedconnection) - Retrieve connection
* [listUnifiedConnections](docs/sdks/connection/README.md#listunifiedconnections) - List all connections
* [patchUnifiedConnection](docs/sdks/connection/README.md#patchunifiedconnection) - Update connection
* [removeUnifiedConnection](docs/sdks/connection/README.md#removeunifiedconnection) - Remove connection
* [updateUnifiedConnection](docs/sdks/connection/README.md#updateunifiedconnection) - Update connection

### [Contact](docs/sdks/contact/README.md)

* [createAccountingContact](docs/sdks/contact/README.md#createaccountingcontact) - Create a contact
* [createCrmContact](docs/sdks/contact/README.md#createcrmcontact) - Create a contact
* [createUcContact](docs/sdks/contact/README.md#createuccontact) - Create a contact
* [getAccountingContact](docs/sdks/contact/README.md#getaccountingcontact) - Retrieve a contact
* [getCrmContact](docs/sdks/contact/README.md#getcrmcontact) - Retrieve a contact
* [getUcContact](docs/sdks/contact/README.md#getuccontact) - Retrieve a contact
* [listAccountingContacts](docs/sdks/contact/README.md#listaccountingcontacts) - List all contacts
* [listCrmContacts](docs/sdks/contact/README.md#listcrmcontacts) - List all contacts
* [listUcContacts](docs/sdks/contact/README.md#listuccontacts) - List all contacts
* [patchAccountingContact](docs/sdks/contact/README.md#patchaccountingcontact) - Update a contact
* [patchCrmContact](docs/sdks/contact/README.md#patchcrmcontact) - Update a contact
* [patchUcContact](docs/sdks/contact/README.md#patchuccontact) - Update a contact
* [removeAccountingContact](docs/sdks/contact/README.md#removeaccountingcontact) - Remove a contact
* [removeCrmContact](docs/sdks/contact/README.md#removecrmcontact) - Remove a contact
* [removeUcContact](docs/sdks/contact/README.md#removeuccontact) - Remove a contact
* [updateAccountingContact](docs/sdks/contact/README.md#updateaccountingcontact) - Update a contact
* [updateCrmContact](docs/sdks/contact/README.md#updatecrmcontact) - Update a contact
* [updateUcContact](docs/sdks/contact/README.md#updateuccontact) - Update a contact

### [Content](docs/sdks/content/README.md)

* [createLmsContent](docs/sdks/content/README.md#createlmscontent) - Create a content
* [getLmsContent](docs/sdks/content/README.md#getlmscontent) - Retrieve a content
* [listLmsContents](docs/sdks/content/README.md#listlmscontents) - List all contents
* [patchLmsContent](docs/sdks/content/README.md#patchlmscontent) - Update a content
* [removeLmsContent](docs/sdks/content/README.md#removelmscontent) - Remove a content
* [updateLmsContent](docs/sdks/content/README.md#updatelmscontent) - Update a content

### [Conversation](docs/sdks/conversation/README.md)

* [createPropertyConversation](docs/sdks/conversation/README.md#createpropertyconversation) - Create a conversation
* [getGenaiConversation](docs/sdks/conversation/README.md#getgenaiconversation) - Retrieve a conversation
* [getPropertyConversation](docs/sdks/conversation/README.md#getpropertyconversation) - Retrieve a conversation
* [listGenaiConversations](docs/sdks/conversation/README.md#listgenaiconversations) - List all conversations
* [listPropertyConversations](docs/sdks/conversation/README.md#listpropertyconversations) - List all conversations

### [Conversion](docs/sdks/conversion/README.md)

* [createAdsConversion](docs/sdks/conversion/README.md#createadsconversion) - Create a conversion
* [getAdsConversion](docs/sdks/conversion/README.md#getadsconversion) - Retrieve a conversion
* [getAffiliateConversion](docs/sdks/conversion/README.md#getaffiliateconversion) - Retrieve a conversion
* [listAdsConversions](docs/sdks/conversion/README.md#listadsconversions) - List all conversions
* [listAffiliateConversions](docs/sdks/conversion/README.md#listaffiliateconversions) - List all conversions
* [patchAdsConversion](docs/sdks/conversion/README.md#patchadsconversion) - Update a conversion
* [removeAdsConversion](docs/sdks/conversion/README.md#removeadsconversion) - Remove a conversion
* [updateAdsConversion](docs/sdks/conversion/README.md#updateadsconversion) - Update a conversion

### [Conversionevent](docs/sdks/conversionevent/README.md)

* [createAdsConversionevent](docs/sdks/conversionevent/README.md#createadsconversionevent) - Create a conversionevent

### [Course](docs/sdks/course/README.md)

* [createLmsCourse](docs/sdks/course/README.md#createlmscourse) - Create a course
* [getLmsCourse](docs/sdks/course/README.md#getlmscourse) - Retrieve a course
* [listLmsCourses](docs/sdks/course/README.md#listlmscourses) - List all courses
* [patchLmsCourse](docs/sdks/course/README.md#patchlmscourse) - Update a course
* [removeLmsCourse](docs/sdks/course/README.md#removelmscourse) - Remove a course
* [updateLmsCourse](docs/sdks/course/README.md#updatelmscourse) - Update a course

### [Coverage](docs/sdks/coverage/README.md)

* [getFhirCoverage](docs/sdks/coverage/README.md#getfhircoverage) - Read a Coverage
* [getHealthcareCoverage](docs/sdks/coverage/README.md#gethealthcarecoverage) - Retrieve a coverage
* [listFhirCoverages](docs/sdks/coverage/README.md#listfhircoverages) - Search Coverage resources
* [listHealthcareCoverages](docs/sdks/coverage/README.md#listhealthcarecoverages) - List all coverages

### [Creative](docs/sdks/creative/README.md)

* [createAdsCreative](docs/sdks/creative/README.md#createadscreative) - Create a creative
* [getAdsCreative](docs/sdks/creative/README.md#getadscreative) - Retrieve a creative
* [listAdsCreatives](docs/sdks/creative/README.md#listadscreatives) - List all creatives
* [patchAdsCreative](docs/sdks/creative/README.md#patchadscreative) - Update a creative
* [removeAdsCreative](docs/sdks/creative/README.md#removeadscreative) - Remove a creative
* [updateAdsCreative](docs/sdks/creative/README.md#updateadscreative) - Update a creative

### [Creditmemo](docs/sdks/creditmemo/README.md)

* [createAccountingCreditmemo](docs/sdks/creditmemo/README.md#createaccountingcreditmemo) - Create a creditmemo
* [getAccountingCreditmemo](docs/sdks/creditmemo/README.md#getaccountingcreditmemo) - Retrieve a creditmemo
* [listAccountingCreditmemoes](docs/sdks/creditmemo/README.md#listaccountingcreditmemoes) - List all creditmemoes
* [patchAccountingCreditmemo](docs/sdks/creditmemo/README.md#patchaccountingcreditmemo) - Update a creditmemo
* [removeAccountingCreditmemo](docs/sdks/creditmemo/README.md#removeaccountingcreditmemo) - Remove a creditmemo
* [updateAccountingCreditmemo](docs/sdks/creditmemo/README.md#updateaccountingcreditmemo) - Update a creditmemo

### [Crm](docs/sdks/crm/README.md)

* [createCrmCompany](docs/sdks/crm/README.md#createcrmcompany) - Create a company
* [createCrmContact](docs/sdks/crm/README.md#createcrmcontact) - Create a contact
* [createCrmDeal](docs/sdks/crm/README.md#createcrmdeal) - Create a deal
* [createCrmEvent](docs/sdks/crm/README.md#createcrmevent) - Create an event
* [createCrmLead](docs/sdks/crm/README.md#createcrmlead) - Create a lead
* [createCrmPipeline](docs/sdks/crm/README.md#createcrmpipeline) - Create a pipeline
* [getCrmCompany](docs/sdks/crm/README.md#getcrmcompany) - Retrieve a company
* [getCrmContact](docs/sdks/crm/README.md#getcrmcontact) - Retrieve a contact
* [getCrmDeal](docs/sdks/crm/README.md#getcrmdeal) - Retrieve a deal
* [getCrmEvent](docs/sdks/crm/README.md#getcrmevent) - Retrieve an event
* [getCrmLead](docs/sdks/crm/README.md#getcrmlead) - Retrieve a lead
* [getCrmPipeline](docs/sdks/crm/README.md#getcrmpipeline) - Retrieve a pipeline
* [listCrmCompanies](docs/sdks/crm/README.md#listcrmcompanies) - List all companies
* [listCrmContacts](docs/sdks/crm/README.md#listcrmcontacts) - List all contacts
* [listCrmDeals](docs/sdks/crm/README.md#listcrmdeals) - List all deals
* [listCrmEvents](docs/sdks/crm/README.md#listcrmevents) - List all events
* [listCrmLeads](docs/sdks/crm/README.md#listcrmleads) - List all leads
* [listCrmPipelines](docs/sdks/crm/README.md#listcrmpipelines) - List all pipelines
* [listCrmTaxonomies](docs/sdks/crm/README.md#listcrmtaxonomies) - List all taxonomies
* [patchCrmCompany](docs/sdks/crm/README.md#patchcrmcompany) - Update a company
* [patchCrmContact](docs/sdks/crm/README.md#patchcrmcontact) - Update a contact
* [patchCrmDeal](docs/sdks/crm/README.md#patchcrmdeal) - Update a deal
* [patchCrmEvent](docs/sdks/crm/README.md#patchcrmevent) - Update an event
* [patchCrmLead](docs/sdks/crm/README.md#patchcrmlead) - Update a lead
* [patchCrmPipeline](docs/sdks/crm/README.md#patchcrmpipeline) - Update a pipeline
* [removeCrmCompany](docs/sdks/crm/README.md#removecrmcompany) - Remove a company
* [removeCrmContact](docs/sdks/crm/README.md#removecrmcontact) - Remove a contact
* [removeCrmDeal](docs/sdks/crm/README.md#removecrmdeal) - Remove a deal
* [removeCrmEvent](docs/sdks/crm/README.md#removecrmevent) - Remove an event
* [removeCrmLead](docs/sdks/crm/README.md#removecrmlead) - Remove a lead
* [removeCrmPipeline](docs/sdks/crm/README.md#removecrmpipeline) - Remove a pipeline
* [updateCrmCompany](docs/sdks/crm/README.md#updatecrmcompany) - Update a company
* [updateCrmContact](docs/sdks/crm/README.md#updatecrmcontact) - Update a contact
* [updateCrmDeal](docs/sdks/crm/README.md#updatecrmdeal) - Update a deal
* [updateCrmEvent](docs/sdks/crm/README.md#updatecrmevent) - Update an event
* [updateCrmLead](docs/sdks/crm/README.md#updatecrmlead) - Update a lead
* [updateCrmPipeline](docs/sdks/crm/README.md#updatecrmpipeline) - Update a pipeline

### [Customer](docs/sdks/customer/README.md)

* [createTicketingCustomer](docs/sdks/customer/README.md#createticketingcustomer) - Create a customer
* [getTicketingCustomer](docs/sdks/customer/README.md#getticketingcustomer) - Retrieve a customer
* [listTicketingCustomers](docs/sdks/customer/README.md#listticketingcustomers) - List all customers
* [patchTicketingCustomer](docs/sdks/customer/README.md#patchticketingcustomer) - Update a customer
* [removeTicketingCustomer](docs/sdks/customer/README.md#removeticketingcustomer) - Remove a customer
* [updateTicketingCustomer](docs/sdks/customer/README.md#updateticketingcustomer) - Update a customer

### [Cycle](docs/sdks/cycle/README.md)

* [getPerformanceCycle](docs/sdks/cycle/README.md#getperformancecycle) - Retrieve a cycle
* [listPerformanceCycles](docs/sdks/cycle/README.md#listperformancecycles) - List all cycles

### [Database](docs/sdks/database/README.md)

* [createDatastoreDatabase](docs/sdks/database/README.md#createdatastoredatabase) - Create a database
* [getDatastoreDatabase](docs/sdks/database/README.md#getdatastoredatabase) - Retrieve a database
* [listDatastoreDatabases](docs/sdks/database/README.md#listdatastoredatabases) - List all databases
* [patchDatastoreDatabase](docs/sdks/database/README.md#patchdatastoredatabase) - Update a database
* [removeDatastoreDatabase](docs/sdks/database/README.md#removedatastoredatabase) - Remove a database
* [updateDatastoreDatabase](docs/sdks/database/README.md#updatedatastoredatabase) - Update a database

### [Datastore](docs/sdks/datastore/README.md)

* [createDatastoreDatabase](docs/sdks/datastore/README.md#createdatastoredatabase) - Create a database
* [createDatastoreQuery](docs/sdks/datastore/README.md#createdatastorequery) - Create a query
* [createDatastoreRecord](docs/sdks/datastore/README.md#createdatastorerecord) - Create a record
* [createDatastoreTable](docs/sdks/datastore/README.md#createdatastoretable) - Create a table
* [getDatastoreDatabase](docs/sdks/datastore/README.md#getdatastoredatabase) - Retrieve a database
* [getDatastoreRecord](docs/sdks/datastore/README.md#getdatastorerecord) - Retrieve a record
* [getDatastoreTable](docs/sdks/datastore/README.md#getdatastoretable) - Retrieve a table
* [listDatastoreDatabases](docs/sdks/datastore/README.md#listdatastoredatabases) - List all databases
* [listDatastoreRecords](docs/sdks/datastore/README.md#listdatastorerecords) - List all records
* [listDatastoreTables](docs/sdks/datastore/README.md#listdatastoretables) - List all tables
* [patchDatastoreDatabase](docs/sdks/datastore/README.md#patchdatastoredatabase) - Update a database
* [patchDatastoreRecord](docs/sdks/datastore/README.md#patchdatastorerecord) - Update a record
* [patchDatastoreTable](docs/sdks/datastore/README.md#patchdatastoretable) - Update a table
* [removeDatastoreDatabase](docs/sdks/datastore/README.md#removedatastoredatabase) - Remove a database
* [removeDatastoreRecord](docs/sdks/datastore/README.md#removedatastorerecord) - Remove a record
* [removeDatastoreTable](docs/sdks/datastore/README.md#removedatastoretable) - Remove a table
* [updateDatastoreDatabase](docs/sdks/datastore/README.md#updatedatastoredatabase) - Update a database
* [updateDatastoreRecord](docs/sdks/datastore/README.md#updatedatastorerecord) - Update a record
* [updateDatastoreTable](docs/sdks/datastore/README.md#updatedatastoretable) - Update a table

### [Deal](docs/sdks/deal/README.md)

* [createCrmDeal](docs/sdks/deal/README.md#createcrmdeal) - Create a deal
* [getCrmDeal](docs/sdks/deal/README.md#getcrmdeal) - Retrieve a deal
* [listCrmDeals](docs/sdks/deal/README.md#listcrmdeals) - List all deals
* [patchCrmDeal](docs/sdks/deal/README.md#patchcrmdeal) - Update a deal
* [removeCrmDeal](docs/sdks/deal/README.md#removecrmdeal) - Remove a deal
* [updateCrmDeal](docs/sdks/deal/README.md#updatecrmdeal) - Update a deal

### [Decision](docs/sdks/decision/README.md)

* [createGenaiDecision](docs/sdks/decision/README.md#creategenaidecision) - Create a decision

### [Deduction](docs/sdks/deduction/README.md)

* [createHrisDeduction](docs/sdks/deduction/README.md#createhrisdeduction) - Create a deduction
* [getHrisDeduction](docs/sdks/deduction/README.md#gethrisdeduction) - Retrieve a deduction
* [listHrisDeductions](docs/sdks/deduction/README.md#listhrisdeductions) - List all deductions
* [patchHrisDeduction](docs/sdks/deduction/README.md#patchhrisdeduction) - Update a deduction
* [removeHrisDeduction](docs/sdks/deduction/README.md#removehrisdeduction) - Remove a deduction
* [updateHrisDeduction](docs/sdks/deduction/README.md#updatehrisdeduction) - Update a deduction

### [Deployment](docs/sdks/deployment/README.md)

* [createComputeDeployment](docs/sdks/deployment/README.md#createcomputedeployment) - Create a deployment
* [getComputeDeployment](docs/sdks/deployment/README.md#getcomputedeployment) - Retrieve a deployment
* [listComputeDeployments](docs/sdks/deployment/README.md#listcomputedeployments) - List all deployments
* [patchComputeDeployment](docs/sdks/deployment/README.md#patchcomputedeployment) - Update a deployment
* [removeComputeDeployment](docs/sdks/deployment/README.md#removecomputedeployment) - Remove a deployment
* [updateComputeDeployment](docs/sdks/deployment/README.md#updatecomputedeployment) - Update a deployment

### [Destination](docs/sdks/destination/README.md)

* [createCdpDestination](docs/sdks/destination/README.md#createcdpdestination) - Create a destination
* [getCdpDestination](docs/sdks/destination/README.md#getcdpdestination) - Retrieve a destination
* [listCdpDestinations](docs/sdks/destination/README.md#listcdpdestinations) - List all destinations
* [patchCdpDestination](docs/sdks/destination/README.md#patchcdpdestination) - Update a destination
* [removeCdpDestination](docs/sdks/destination/README.md#removecdpdestination) - Remove a destination
* [updateCdpDestination](docs/sdks/destination/README.md#updatecdpdestination) - Update a destination

### [Device](docs/sdks/device/README.md)

* [createHrisDevice](docs/sdks/device/README.md#createhrisdevice) - Create a device
* [getHrisDevice](docs/sdks/device/README.md#gethrisdevice) - Retrieve a device
* [listHrisDevices](docs/sdks/device/README.md#listhrisdevices) - List all devices
* [patchHrisDevice](docs/sdks/device/README.md#patchhrisdevice) - Update a device
* [removeHrisDevice](docs/sdks/device/README.md#removehrisdevice) - Remove a device
* [updateHrisDevice](docs/sdks/device/README.md#updatehrisdevice) - Update a device

### [Diagnosticreport](docs/sdks/diagnosticreport/README.md)

* [getFhirDiagnosticreport](docs/sdks/diagnosticreport/README.md#getfhirdiagnosticreport) - Read a DiagnosticReport
* [listFhirDiagnosticreports](docs/sdks/diagnosticreport/README.md#listfhirdiagnosticreports) - Search DiagnosticReport resources

### [Dms](docs/sdks/dms/README.md)

* [createDmsAppointment](docs/sdks/dms/README.md#createdmsappointment) - Create an appointment
* [createDmsOpcode](docs/sdks/dms/README.md#createdmsopcode) - Create an opcode
* [createDmsPart](docs/sdks/dms/README.md#createdmspart) - Create a part
* [createDmsPartsale](docs/sdks/dms/README.md#createdmspartsale) - Create a partsale
* [createDmsRepairorder](docs/sdks/dms/README.md#createdmsrepairorder) - Create a repairorder
* [createDmsVehicle](docs/sdks/dms/README.md#createdmsvehicle) - Create a vehicle
* [createDmsVehiclesale](docs/sdks/dms/README.md#createdmsvehiclesale) - Create a vehiclesale
* [getDmsAppointment](docs/sdks/dms/README.md#getdmsappointment) - Retrieve an appointment
* [getDmsOpcode](docs/sdks/dms/README.md#getdmsopcode) - Retrieve an opcode
* [getDmsPart](docs/sdks/dms/README.md#getdmspart) - Retrieve a part
* [getDmsPartsale](docs/sdks/dms/README.md#getdmspartsale) - Retrieve a partsale
* [getDmsRepairorder](docs/sdks/dms/README.md#getdmsrepairorder) - Retrieve a repairorder
* [getDmsVehicle](docs/sdks/dms/README.md#getdmsvehicle) - Retrieve a vehicle
* [getDmsVehiclesale](docs/sdks/dms/README.md#getdmsvehiclesale) - Retrieve a vehiclesale
* [listDmsAppointments](docs/sdks/dms/README.md#listdmsappointments) - List all appointments
* [listDmsOpcodes](docs/sdks/dms/README.md#listdmsopcodes) - List all opcodes
* [listDmsParts](docs/sdks/dms/README.md#listdmsparts) - List all parts
* [listDmsPartsales](docs/sdks/dms/README.md#listdmspartsales) - List all partsales
* [listDmsRepairorders](docs/sdks/dms/README.md#listdmsrepairorders) - List all repairorders
* [listDmsVehicles](docs/sdks/dms/README.md#listdmsvehicles) - List all vehicles
* [listDmsVehiclesales](docs/sdks/dms/README.md#listdmsvehiclesales) - List all vehiclesales
* [patchDmsAppointment](docs/sdks/dms/README.md#patchdmsappointment) - Update an appointment
* [patchDmsOpcode](docs/sdks/dms/README.md#patchdmsopcode) - Update an opcode
* [patchDmsPart](docs/sdks/dms/README.md#patchdmspart) - Update a part
* [patchDmsPartsale](docs/sdks/dms/README.md#patchdmspartsale) - Update a partsale
* [patchDmsRepairorder](docs/sdks/dms/README.md#patchdmsrepairorder) - Update a repairorder
* [patchDmsVehicle](docs/sdks/dms/README.md#patchdmsvehicle) - Update a vehicle
* [patchDmsVehiclesale](docs/sdks/dms/README.md#patchdmsvehiclesale) - Update a vehiclesale
* [removeDmsAppointment](docs/sdks/dms/README.md#removedmsappointment) - Remove an appointment
* [updateDmsAppointment](docs/sdks/dms/README.md#updatedmsappointment) - Update an appointment
* [updateDmsOpcode](docs/sdks/dms/README.md#updatedmsopcode) - Update an opcode
* [updateDmsPart](docs/sdks/dms/README.md#updatedmspart) - Update a part
* [updateDmsPartsale](docs/sdks/dms/README.md#updatedmspartsale) - Update a partsale
* [updateDmsRepairorder](docs/sdks/dms/README.md#updatedmsrepairorder) - Update a repairorder
* [updateDmsVehicle](docs/sdks/dms/README.md#updatedmsvehicle) - Update a vehicle
* [updateDmsVehiclesale](docs/sdks/dms/README.md#updatedmsvehiclesale) - Update a vehiclesale

### [Document](docs/sdks/document/README.md)

* [createAtsDocument](docs/sdks/document/README.md#createatsdocument) - Create a document
* [createHealthcareDocument](docs/sdks/document/README.md#createhealthcaredocument) - Create a document
* [createHrisDocument](docs/sdks/document/README.md#createhrisdocument) - Create a document
* [createPlmDocument](docs/sdks/document/README.md#createplmdocument) - Create a document
* [createSigningDocument](docs/sdks/document/README.md#createsigningdocument) - Create a document
* [getAtsDocument](docs/sdks/document/README.md#getatsdocument) - Retrieve a document
* [getHealthcareDocument](docs/sdks/document/README.md#gethealthcaredocument) - Retrieve a document
* [getHrisDocument](docs/sdks/document/README.md#gethrisdocument) - Retrieve a document
* [getPlmDocument](docs/sdks/document/README.md#getplmdocument) - Retrieve a document
* [getSigningDocument](docs/sdks/document/README.md#getsigningdocument) - Retrieve a document
* [listAtsDocuments](docs/sdks/document/README.md#listatsdocuments) - List all documents
* [listHealthcareDocuments](docs/sdks/document/README.md#listhealthcaredocuments) - List all documents
* [listHrisDocuments](docs/sdks/document/README.md#listhrisdocuments) - List all documents
* [listPlmDocuments](docs/sdks/document/README.md#listplmdocuments) - List all documents
* [listSigningDocuments](docs/sdks/document/README.md#listsigningdocuments) - List all documents
* [patchAtsDocument](docs/sdks/document/README.md#patchatsdocument) - Update a document
* [patchHrisDocument](docs/sdks/document/README.md#patchhrisdocument) - Update a document
* [patchPlmDocument](docs/sdks/document/README.md#patchplmdocument) - Update a document
* [patchSigningDocument](docs/sdks/document/README.md#patchsigningdocument) - Update a document
* [removeAtsDocument](docs/sdks/document/README.md#removeatsdocument) - Remove a document
* [removeHrisDocument](docs/sdks/document/README.md#removehrisdocument) - Remove a document
* [removeSigningDocument](docs/sdks/document/README.md#removesigningdocument) - Remove a document
* [updateAtsDocument](docs/sdks/document/README.md#updateatsdocument) - Update a document
* [updateHrisDocument](docs/sdks/document/README.md#updatehrisdocument) - Update a document
* [updatePlmDocument](docs/sdks/document/README.md#updateplmdocument) - Update a document
* [updateSigningDocument](docs/sdks/document/README.md#updatesigningdocument) - Update a document

### [Documentreference](docs/sdks/documentreference/README.md)

* [getFhirDocumentreference](docs/sdks/documentreference/README.md#getfhirdocumentreference) - Read a DocumentReference
* [listFhirDocumentreferences](docs/sdks/documentreference/README.md#listfhirdocumentreferences) - Search DocumentReference resources

### [Domain](docs/sdks/domain/README.md)

* [createComputeDomain](docs/sdks/domain/README.md#createcomputedomain) - Create a domain
* [getComputeDomain](docs/sdks/domain/README.md#getcomputedomain) - Retrieve a domain
* [listComputeDomains](docs/sdks/domain/README.md#listcomputedomains) - List all domains
* [patchComputeDomain](docs/sdks/domain/README.md#patchcomputedomain) - Update a domain
* [removeComputeDomain](docs/sdks/domain/README.md#removecomputedomain) - Remove a domain
* [updateComputeDomain](docs/sdks/domain/README.md#updatecomputedomain) - Update a domain

### [Earning](docs/sdks/earning/README.md)

* [createHrisEarning](docs/sdks/earning/README.md#createhrisearning) - Create an earning
* [getHrisEarning](docs/sdks/earning/README.md#gethrisearning) - Retrieve an earning
* [listHrisEarnings](docs/sdks/earning/README.md#listhrisearnings) - List all earnings
* [patchHrisEarning](docs/sdks/earning/README.md#patchhrisearning) - Update an earning
* [removeHrisEarning](docs/sdks/earning/README.md#removehrisearning) - Remove an earning
* [updateHrisEarning](docs/sdks/earning/README.md#updatehrisearning) - Update an earning

### [Embedding](docs/sdks/embedding/README.md)

* [createGenaiEmbedding](docs/sdks/embedding/README.md#creategenaiembedding) - Create an embedding

### [Employee](docs/sdks/employee/README.md)

* [createHrisEmployee](docs/sdks/employee/README.md#createhrisemployee) - Create an employee
* [getHrisEmployee](docs/sdks/employee/README.md#gethrisemployee) - Retrieve an employee
* [listHrisEmployees](docs/sdks/employee/README.md#listhrisemployees) - List all employees
* [patchHrisEmployee](docs/sdks/employee/README.md#patchhrisemployee) - Update an employee
* [removeHrisEmployee](docs/sdks/employee/README.md#removehrisemployee) - Remove an employee
* [updateHrisEmployee](docs/sdks/employee/README.md#updatehrisemployee) - Update an employee

### [Encounter](docs/sdks/encounter/README.md)

* [getFhirEncounter](docs/sdks/encounter/README.md#getfhirencounter) - Read a Encounter
* [getHealthcareEncounter](docs/sdks/encounter/README.md#gethealthcareencounter) - Retrieve an encounter
* [listFhirEncounters](docs/sdks/encounter/README.md#listfhirencounters) - Search Encounter resources
* [listHealthcareEncounters](docs/sdks/encounter/README.md#listhealthcareencounters) - List all encounters

### [Enrich](docs/sdks/enrich/README.md)

* [listEnrichCompanies](docs/sdks/enrich/README.md#listenrichcompanies) - Retrieve enrichment information for a company
* [listEnrichLocations](docs/sdks/enrich/README.md#listenrichlocations) - Retrieve geocoding information for a location
* [listEnrichPeople](docs/sdks/enrich/README.md#listenrichpeople) - Retrieve enrichment information for a person
* [searchEnrichCompanies](docs/sdks/enrich/README.md#searchenrichcompanies) - Search for companies
* [searchEnrichPeople](docs/sdks/enrich/README.md#searchenrichpeople) - Search for people

### [Environment](docs/sdks/environment/README.md)

* [createUnifiedEnvironment](docs/sdks/environment/README.md#createunifiedenvironment) - Create new environments
* [listUnifiedEnvironments](docs/sdks/environment/README.md#listunifiedenvironments) - Returns all environments
* [removeUnifiedEnvironment](docs/sdks/environment/README.md#removeunifiedenvironment) - Remove an environment

### [Envvar](docs/sdks/envvar/README.md)

* [createComputeEnvvar](docs/sdks/envvar/README.md#createcomputeenvvar) - Create an envvar
* [getComputeEnvvar](docs/sdks/envvar/README.md#getcomputeenvvar) - Retrieve an envvar
* [listComputeEnvvars](docs/sdks/envvar/README.md#listcomputeenvvars) - List all envvars
* [patchComputeEnvvar](docs/sdks/envvar/README.md#patchcomputeenvvar) - Update an envvar
* [removeComputeEnvvar](docs/sdks/envvar/README.md#removecomputeenvvar) - Remove an envvar
* [updateComputeEnvvar](docs/sdks/envvar/README.md#updatecomputeenvvar) - Update an envvar

### [Event](docs/sdks/event/README.md)

* [createAnalyticsEvent](docs/sdks/event/README.md#createanalyticsevent) - Create an event
* [createCalendarEvent](docs/sdks/event/README.md#createcalendarevent) - Create an event
* [createCdpEvent](docs/sdks/event/README.md#createcdpevent) - Create an event
* [createCrmEvent](docs/sdks/event/README.md#createcrmevent) - Create an event
* [getAnalyticsEvent](docs/sdks/event/README.md#getanalyticsevent) - Retrieve an event
* [getCalendarEvent](docs/sdks/event/README.md#getcalendarevent) - Retrieve an event
* [getCdpEvent](docs/sdks/event/README.md#getcdpevent) - Retrieve an event
* [getClubsEvent](docs/sdks/event/README.md#getclubsevent) - Retrieve an event
* [getCrmEvent](docs/sdks/event/README.md#getcrmevent) - Retrieve an event
* [listAnalyticsEvents](docs/sdks/event/README.md#listanalyticsevents) - List all events
* [listCalendarEvents](docs/sdks/event/README.md#listcalendarevents) - List all events
* [listCdpEvents](docs/sdks/event/README.md#listcdpevents) - List all events
* [listClubsEvents](docs/sdks/event/README.md#listclubsevents) - List all events
* [listCrmEvents](docs/sdks/event/README.md#listcrmevents) - List all events
* [patchCalendarEvent](docs/sdks/event/README.md#patchcalendarevent) - Update an event
* [patchCdpEvent](docs/sdks/event/README.md#patchcdpevent) - Update an event
* [patchCrmEvent](docs/sdks/event/README.md#patchcrmevent) - Update an event
* [patchMessagingEvent](docs/sdks/event/README.md#patchmessagingevent) - Update an event
* [removeCalendarEvent](docs/sdks/event/README.md#removecalendarevent) - Remove an event
* [removeCdpEvent](docs/sdks/event/README.md#removecdpevent) - Remove an event
* [removeCrmEvent](docs/sdks/event/README.md#removecrmevent) - Remove an event
* [updateCalendarEvent](docs/sdks/event/README.md#updatecalendarevent) - Update an event
* [updateCdpEvent](docs/sdks/event/README.md#updatecdpevent) - Update an event
* [updateCrmEvent](docs/sdks/event/README.md#updatecrmevent) - Update an event
* [updateMessagingEvent](docs/sdks/event/README.md#updatemessagingevent) - Update an event

### [Expense](docs/sdks/expense/README.md)

* [createAccountingExpense](docs/sdks/expense/README.md#createaccountingexpense) - Create an expense
* [createLegalExpense](docs/sdks/expense/README.md#createlegalexpense) - Create an expense
* [getAccountingExpense](docs/sdks/expense/README.md#getaccountingexpense) - Retrieve an expense
* [getLegalExpense](docs/sdks/expense/README.md#getlegalexpense) - Retrieve an expense
* [listAccountingExpenses](docs/sdks/expense/README.md#listaccountingexpenses) - List all expenses
* [listLegalExpenses](docs/sdks/expense/README.md#listlegalexpenses) - List all expenses
* [patchAccountingExpense](docs/sdks/expense/README.md#patchaccountingexpense) - Update an expense
* [patchLegalExpense](docs/sdks/expense/README.md#patchlegalexpense) - Update an expense
* [removeAccountingExpense](docs/sdks/expense/README.md#removeaccountingexpense) - Remove an expense
* [removeLegalExpense](docs/sdks/expense/README.md#removelegalexpense) - Remove an expense
* [updateAccountingExpense](docs/sdks/expense/README.md#updateaccountingexpense) - Update an expense
* [updateLegalExpense](docs/sdks/expense/README.md#updatelegalexpense) - Update an expense

### [Expensereport](docs/sdks/expensereport/README.md)

* [createAccountingExpensereport](docs/sdks/expensereport/README.md#createaccountingexpensereport) - Create an expensereport
* [getAccountingExpensereport](docs/sdks/expensereport/README.md#getaccountingexpensereport) - Retrieve an expensereport
* [listAccountingExpensereports](docs/sdks/expensereport/README.md#listaccountingexpensereports) - List all expensereports
* [patchAccountingExpensereport](docs/sdks/expensereport/README.md#patchaccountingexpensereport) - Update an expensereport
* [removeAccountingExpensereport](docs/sdks/expensereport/README.md#removeaccountingexpensereport) - Remove an expensereport
* [updateAccountingExpensereport](docs/sdks/expensereport/README.md#updateaccountingexpensereport) - Update an expensereport

### [Fax](docs/sdks/fax/README.md)

* [createUcFax](docs/sdks/fax/README.md#createucfax) - Create a fax
* [getUcFax](docs/sdks/fax/README.md#getucfax) - Retrieve a fax
* [listUcFaxes](docs/sdks/fax/README.md#listucfaxes) - List all faxes
* [removeUcFax](docs/sdks/fax/README.md#removeucfax) - Remove a fax

### [Feedback](docs/sdks/feedback/README.md)

* [createPerformanceFeedback](docs/sdks/feedback/README.md#createperformancefeedback) - Create a feedback
* [getPerformanceFeedback](docs/sdks/feedback/README.md#getperformancefeedback) - Retrieve a feedback
* [listPerformanceFeedbacks](docs/sdks/feedback/README.md#listperformancefeedbacks) - List all feedbacks

### [Fhir](docs/sdks/fhir/README.md)

* [getFhirAllergyintolerance](docs/sdks/fhir/README.md#getfhirallergyintolerance) - Read a AllergyIntolerance
* [getFhirAppointment](docs/sdks/fhir/README.md#getfhirappointment) - Read a Appointment
* [getFhirCareplan](docs/sdks/fhir/README.md#getfhircareplan) - Read a CarePlan
* [getFhirCondition](docs/sdks/fhir/README.md#getfhircondition) - Read a Condition
* [getFhirCoverage](docs/sdks/fhir/README.md#getfhircoverage) - Read a Coverage
* [getFhirDiagnosticreport](docs/sdks/fhir/README.md#getfhirdiagnosticreport) - Read a DiagnosticReport
* [getFhirDocumentreference](docs/sdks/fhir/README.md#getfhirdocumentreference) - Read a DocumentReference
* [getFhirEncounter](docs/sdks/fhir/README.md#getfhirencounter) - Read a Encounter
* [getFhirGoal](docs/sdks/fhir/README.md#getfhirgoal) - Read a Goal
* [getFhirImmunization](docs/sdks/fhir/README.md#getfhirimmunization) - Read a Immunization
* [getFhirLocation](docs/sdks/fhir/README.md#getfhirlocation) - Read a Location
* [getFhirMedicationrequest](docs/sdks/fhir/README.md#getfhirmedicationrequest) - Read a MedicationRequest
* [getFhirObservation](docs/sdks/fhir/README.md#getfhirobservation) - Read a Observation
* [getFhirPatient](docs/sdks/fhir/README.md#getfhirpatient) - Read a Patient
* [getFhirPatientDollarEverything](docs/sdks/fhir/README.md#getfhirpatientdollareverything) - Get patient everything
* [getFhirPractitioner](docs/sdks/fhir/README.md#getfhirpractitioner) - Read a Practitioner
* [getFhirProcedure](docs/sdks/fhir/README.md#getfhirprocedure) - Read a Procedure
* [listFhirAllergyintolerances](docs/sdks/fhir/README.md#listfhirallergyintolerances) - Search AllergyIntolerance resources
* [listFhirAppointments](docs/sdks/fhir/README.md#listfhirappointments) - Search Appointment resources
* [listFhirCareplans](docs/sdks/fhir/README.md#listfhircareplans) - Search CarePlan resources
* [listFhirConditions](docs/sdks/fhir/README.md#listfhirconditions) - Search Condition resources
* [listFhirCoverages](docs/sdks/fhir/README.md#listfhircoverages) - Search Coverage resources
* [listFhirDiagnosticreports](docs/sdks/fhir/README.md#listfhirdiagnosticreports) - Search DiagnosticReport resources
* [listFhirDocumentreferences](docs/sdks/fhir/README.md#listfhirdocumentreferences) - Search DocumentReference resources
* [listFhirEncounters](docs/sdks/fhir/README.md#listfhirencounters) - Search Encounter resources
* [listFhirGoals](docs/sdks/fhir/README.md#listfhirgoals) - Search Goal resources
* [listFhirImmunizations](docs/sdks/fhir/README.md#listfhirimmunizations) - Search Immunization resources
* [listFhirLocations](docs/sdks/fhir/README.md#listfhirlocations) - Search Location resources
* [listFhirMedicationrequests](docs/sdks/fhir/README.md#listfhirmedicationrequests) - Search MedicationRequest resources
* [listFhirMetadatas](docs/sdks/fhir/README.md#listfhirmetadatas) - Get the CapabilityStatement
* [listFhirObservations](docs/sdks/fhir/README.md#listfhirobservations) - Search Observation resources
* [listFhirPatients](docs/sdks/fhir/README.md#listfhirpatients) - Search Patient resources
* [listFhirPractitioners](docs/sdks/fhir/README.md#listfhirpractitioners) - Search Practitioner resources
* [listFhirProcedures](docs/sdks/fhir/README.md#listfhirprocedures) - Search Procedure resources

### [Fieldmapping](docs/sdks/fieldmapping/README.md)

* [createUnifiedFieldmapping](docs/sdks/fieldmapping/README.md#createunifiedfieldmapping) - Create field mappings for an integration and object
* [getUnifiedFieldmapping](docs/sdks/fieldmapping/README.md#getunifiedfieldmapping) - Retrieve field mappings
* [listUnifiedFieldmappings](docs/sdks/fieldmapping/README.md#listunifiedfieldmappings) - List field mappings
* [patchUnifiedFieldmapping](docs/sdks/fieldmapping/README.md#patchunifiedfieldmapping) - Update field mappings
* [removeUnifiedFieldmapping](docs/sdks/fieldmapping/README.md#removeunifiedfieldmapping) - Remove field mappings
* [updateUnifiedFieldmapping](docs/sdks/fieldmapping/README.md#updateunifiedfieldmapping) - Update field mappings

### [File](docs/sdks/file/README.md)

* [createPrintingFile](docs/sdks/file/README.md#createprintingfile) - Create a file
* [createStorageFile](docs/sdks/file/README.md#createstoragefile) - Create a file
* [getPrintingFile](docs/sdks/file/README.md#getprintingfile) - Retrieve a file
* [getStorageFile](docs/sdks/file/README.md#getstoragefile) - Retrieve a file
* [listPrintingFiles](docs/sdks/file/README.md#listprintingfiles) - List all files
* [listStorageFiles](docs/sdks/file/README.md#liststoragefiles) - List all files
* [patchStorageFile](docs/sdks/file/README.md#patchstoragefile) - Update a file
* [removeStorageFile](docs/sdks/file/README.md#removestoragefile) - Remove a file
* [updateStorageFile](docs/sdks/file/README.md#updatestoragefile) - Update a file

### [Form](docs/sdks/form/README.md)

* [createFormsForm](docs/sdks/form/README.md#createformsform) - Create a form
* [getFormsForm](docs/sdks/form/README.md#getformsform) - Retrieve a form
* [listFormsForms](docs/sdks/form/README.md#listformsforms) - List all forms
* [patchFormsForm](docs/sdks/form/README.md#patchformsform) - Update a form
* [removeFormsForm](docs/sdks/form/README.md#removeformsform) - Remove a form
* [updateFormsForm](docs/sdks/form/README.md#updateformsform) - Update a form

### [Forms](docs/sdks/forms/README.md)

* [createFormsForm](docs/sdks/forms/README.md#createformsform) - Create a form
* [getFormsForm](docs/sdks/forms/README.md#getformsform) - Retrieve a form
* [getFormsSubmission](docs/sdks/forms/README.md#getformssubmission) - Retrieve a submission
* [listFormsForms](docs/sdks/forms/README.md#listformsforms) - List all forms
* [listFormsSubmissions](docs/sdks/forms/README.md#listformssubmissions) - List all submissions
* [patchFormsForm](docs/sdks/forms/README.md#patchformsform) - Update a form
* [removeFormsForm](docs/sdks/forms/README.md#removeformsform) - Remove a form
* [updateFormsForm](docs/sdks/forms/README.md#updateformsform) - Update a form

### [Genai](docs/sdks/genai/README.md)

* [createGenaiAgent](docs/sdks/genai/README.md#creategenaiagent) - Create an agent
* [createGenaiDecision](docs/sdks/genai/README.md#creategenaidecision) - Create a decision
* [createGenaiEmbedding](docs/sdks/genai/README.md#creategenaiembedding) - Create an embedding
* [createGenaiMemory](docs/sdks/genai/README.md#creategenaimemory) - Create a memory
* [createGenaiOrganization](docs/sdks/genai/README.md#creategenaiorganization) - Create an organization
* [createGenaiPrompt](docs/sdks/genai/README.md#creategenaiprompt) - Create a prompt
* [createGenaiTask](docs/sdks/genai/README.md#creategenaitask) - Create a task
* [getGenaiAgent](docs/sdks/genai/README.md#getgenaiagent) - Retrieve an agent
* [getGenaiConversation](docs/sdks/genai/README.md#getgenaiconversation) - Retrieve a conversation
* [getGenaiMemory](docs/sdks/genai/README.md#getgenaimemory) - Retrieve a memory
* [getGenaiModel](docs/sdks/genai/README.md#getgenaimodel) - Retrieve a model
* [getGenaiOrganization](docs/sdks/genai/README.md#getgenaiorganization) - Retrieve an organization
* [getGenaiSkill](docs/sdks/genai/README.md#getgenaiskill) - Retrieve a skill
* [getGenaiTask](docs/sdks/genai/README.md#getgenaitask) - Retrieve a task
* [listGenaiAgents](docs/sdks/genai/README.md#listgenaiagents) - List all agents
* [listGenaiConversations](docs/sdks/genai/README.md#listgenaiconversations) - List all conversations
* [listGenaiMemories](docs/sdks/genai/README.md#listgenaimemories) - List all memories
* [listGenaiModels](docs/sdks/genai/README.md#listgenaimodels) - List all models
* [listGenaiOrganizations](docs/sdks/genai/README.md#listgenaiorganizations) - List all organizations
* [listGenaiSkills](docs/sdks/genai/README.md#listgenaiskills) - List all skills
* [listGenaiTasks](docs/sdks/genai/README.md#listgenaitasks) - List all tasks
* [patchGenaiAgent](docs/sdks/genai/README.md#patchgenaiagent) - Update an agent
* [patchGenaiMemory](docs/sdks/genai/README.md#patchgenaimemory) - Update a memory
* [patchGenaiOrganization](docs/sdks/genai/README.md#patchgenaiorganization) - Update an organization
* [patchGenaiTask](docs/sdks/genai/README.md#patchgenaitask) - Update a task
* [removeGenaiAgent](docs/sdks/genai/README.md#removegenaiagent) - Remove an agent
* [removeGenaiMemory](docs/sdks/genai/README.md#removegenaimemory) - Remove a memory
* [removeGenaiOrganization](docs/sdks/genai/README.md#removegenaiorganization) - Remove an organization
* [removeGenaiSkill](docs/sdks/genai/README.md#removegenaiskill) - Remove a skill
* [removeGenaiTask](docs/sdks/genai/README.md#removegenaitask) - Remove a task
* [updateGenaiAgent](docs/sdks/genai/README.md#updategenaiagent) - Update an agent
* [updateGenaiMemory](docs/sdks/genai/README.md#updategenaimemory) - Update a memory
* [updateGenaiOrganization](docs/sdks/genai/README.md#updategenaiorganization) - Update an organization
* [updateGenaiTask](docs/sdks/genai/README.md#updategenaitask) - Update a task

### [Goal](docs/sdks/goal/README.md)

* [createPerformanceGoal](docs/sdks/goal/README.md#createperformancegoal) - Create a goal
* [getFhirGoal](docs/sdks/goal/README.md#getfhirgoal) - Read a Goal
* [getHealthcareGoal](docs/sdks/goal/README.md#gethealthcaregoal) - Retrieve a goal
* [getPerformanceGoal](docs/sdks/goal/README.md#getperformancegoal) - Retrieve a goal
* [listFhirGoals](docs/sdks/goal/README.md#listfhirgoals) - Search Goal resources
* [listHealthcareGoals](docs/sdks/goal/README.md#listhealthcaregoals) - List all goals
* [listPerformanceGoals](docs/sdks/goal/README.md#listperformancegoals) - List all goals
* [patchPerformanceGoal](docs/sdks/goal/README.md#patchperformancegoal) - Update a goal
* [removePerformanceGoal](docs/sdks/goal/README.md#removeperformancegoal) - Remove a goal
* [updatePerformanceGoal](docs/sdks/goal/README.md#updateperformancegoal) - Update a goal

### [Gputype](docs/sdks/gputype/README.md)

* [getComputeGputype](docs/sdks/gputype/README.md#getcomputegputype) - Retrieve a gputype
* [listComputeGputypes](docs/sdks/gputype/README.md#listcomputegputypes) - List all gputypes

### [Group](docs/sdks/group/README.md)

* [createAdsGroup](docs/sdks/group/README.md#createadsgroup) - Create a group
* [createHrisGroup](docs/sdks/group/README.md#createhrisgroup) - Create a group
* [createScimGroups](docs/sdks/group/README.md#createscimgroups) - Create group
* [getAdsGroup](docs/sdks/group/README.md#getadsgroup) - Retrieve a group
* [getClubsGroup](docs/sdks/group/README.md#getclubsgroup) - Retrieve a group
* [getHrisGroup](docs/sdks/group/README.md#gethrisgroup) - Retrieve a group
* [getScimGroups](docs/sdks/group/README.md#getscimgroups) - Get group
* [listAdsGroups](docs/sdks/group/README.md#listadsgroups) - List all groups
* [listClubsGroups](docs/sdks/group/README.md#listclubsgroups) - List all groups
* [listHrisGroups](docs/sdks/group/README.md#listhrisgroups) - List all groups
* [listScimGroups](docs/sdks/group/README.md#listscimgroups) - List groups
* [patchAdsGroup](docs/sdks/group/README.md#patchadsgroup) - Update a group
* [patchHrisGroup](docs/sdks/group/README.md#patchhrisgroup) - Update a group
* [patchScimGroups](docs/sdks/group/README.md#patchscimgroups) - Update group
* [removeAdsGroup](docs/sdks/group/README.md#removeadsgroup) - Remove a group
* [removeHrisGroup](docs/sdks/group/README.md#removehrisgroup) - Remove a group
* [removeScimGroups](docs/sdks/group/README.md#removescimgroups) - Delete group
* [updateAdsGroup](docs/sdks/group/README.md#updateadsgroup) - Update a group
* [updateHrisGroup](docs/sdks/group/README.md#updatehrisgroup) - Update a group
* [updateScimGroups](docs/sdks/group/README.md#updatescimgroups) - Update group

### [Guest](docs/sdks/guest/README.md)

* [createPropertyGuest](docs/sdks/guest/README.md#createpropertyguest) - Create a guest
* [getPropertyGuest](docs/sdks/guest/README.md#getpropertyguest) - Retrieve a guest
* [listPropertyGuests](docs/sdks/guest/README.md#listpropertyguests) - List all guests
* [patchPropertyGuest](docs/sdks/guest/README.md#patchpropertyguest) - Update a guest
* [removePropertyGuest](docs/sdks/guest/README.md#removepropertyguest) - Remove a guest
* [updatePropertyGuest](docs/sdks/guest/README.md#updatepropertyguest) - Update a guest

### [Healthcare](docs/sdks/healthcare/README.md)

* [createHealthcareAppointment](docs/sdks/healthcare/README.md#createhealthcareappointment) - Create an appointment
* [createHealthcareDocument](docs/sdks/healthcare/README.md#createhealthcaredocument) - Create a document
* [createHealthcareObservation](docs/sdks/healthcare/README.md#createhealthcareobservation) - Create an observation
* [createHealthcarePatient](docs/sdks/healthcare/README.md#createhealthcarepatient) - Create a patient
* [getHealthcareAllergy](docs/sdks/healthcare/README.md#gethealthcareallergy) - Retrieve an allergy
* [getHealthcareAppointment](docs/sdks/healthcare/README.md#gethealthcareappointment) - Retrieve an appointment
* [getHealthcareCareplan](docs/sdks/healthcare/README.md#gethealthcarecareplan) - Retrieve a careplan
* [getHealthcareCondition](docs/sdks/healthcare/README.md#gethealthcarecondition) - Retrieve a condition
* [getHealthcareCoverage](docs/sdks/healthcare/README.md#gethealthcarecoverage) - Retrieve a coverage
* [getHealthcareDocument](docs/sdks/healthcare/README.md#gethealthcaredocument) - Retrieve a document
* [getHealthcareEncounter](docs/sdks/healthcare/README.md#gethealthcareencounter) - Retrieve an encounter
* [getHealthcareGoal](docs/sdks/healthcare/README.md#gethealthcaregoal) - Retrieve a goal
* [getHealthcareImmunization](docs/sdks/healthcare/README.md#gethealthcareimmunization) - Retrieve an immunization
* [getHealthcareLocation](docs/sdks/healthcare/README.md#gethealthcarelocation) - Retrieve a location
* [getHealthcareMedication](docs/sdks/healthcare/README.md#gethealthcaremedication) - Retrieve a medication
* [getHealthcareObservation](docs/sdks/healthcare/README.md#gethealthcareobservation) - Retrieve an observation
* [getHealthcarePatient](docs/sdks/healthcare/README.md#gethealthcarepatient) - Retrieve a patient
* [getHealthcarePatientRecord](docs/sdks/healthcare/README.md#gethealthcarepatientrecord) - Retrieve a patient record
* [getHealthcarePractitioner](docs/sdks/healthcare/README.md#gethealthcarepractitioner) - Retrieve a practitioner
* [getHealthcareProcedure](docs/sdks/healthcare/README.md#gethealthcareprocedure) - Retrieve a procedure
* [getHealthcareReport](docs/sdks/healthcare/README.md#gethealthcarereport) - Retrieve a report
* [getHealthcareSlot](docs/sdks/healthcare/README.md#gethealthcareslot) - Retrieve a slot
* [listHealthcareAllergies](docs/sdks/healthcare/README.md#listhealthcareallergies) - List all allergies
* [listHealthcareAppointments](docs/sdks/healthcare/README.md#listhealthcareappointments) - List all appointments
* [listHealthcareCareplans](docs/sdks/healthcare/README.md#listhealthcarecareplans) - List all careplans
* [listHealthcareConditions](docs/sdks/healthcare/README.md#listhealthcareconditions) - List all conditions
* [listHealthcareCoverages](docs/sdks/healthcare/README.md#listhealthcarecoverages) - List all coverages
* [listHealthcareDocuments](docs/sdks/healthcare/README.md#listhealthcaredocuments) - List all documents
* [listHealthcareEncounters](docs/sdks/healthcare/README.md#listhealthcareencounters) - List all encounters
* [listHealthcareGoals](docs/sdks/healthcare/README.md#listhealthcaregoals) - List all goals
* [listHealthcareImmunizations](docs/sdks/healthcare/README.md#listhealthcareimmunizations) - List all immunizations
* [listHealthcareLocations](docs/sdks/healthcare/README.md#listhealthcarelocations) - List all locations
* [listHealthcareMedications](docs/sdks/healthcare/README.md#listhealthcaremedications) - List all medications
* [listHealthcareObservations](docs/sdks/healthcare/README.md#listhealthcareobservations) - List all observations
* [listHealthcarePatients](docs/sdks/healthcare/README.md#listhealthcarepatients) - List all patients
* [listHealthcarePractitioners](docs/sdks/healthcare/README.md#listhealthcarepractitioners) - List all practitioners
* [listHealthcareProcedures](docs/sdks/healthcare/README.md#listhealthcareprocedures) - List all procedures
* [listHealthcareReports](docs/sdks/healthcare/README.md#listhealthcarereports) - List all reports
* [listHealthcareSlots](docs/sdks/healthcare/README.md#listhealthcareslots) - List all slots
* [patchHealthcareAppointment](docs/sdks/healthcare/README.md#patchhealthcareappointment) - Update an appointment
* [patchHealthcarePatient](docs/sdks/healthcare/README.md#patchhealthcarepatient) - Update a patient
* [removeHealthcareAppointment](docs/sdks/healthcare/README.md#removehealthcareappointment) - Remove an appointment
* [updateHealthcareAppointment](docs/sdks/healthcare/README.md#updatehealthcareappointment) - Update an appointment
* [updateHealthcarePatient](docs/sdks/healthcare/README.md#updatehealthcarepatient) - Update a patient

### [Hris](docs/sdks/hris/README.md)

* [createHrisAttendance](docs/sdks/hris/README.md#createhrisattendance) - Create an attendance
* [createHrisBankaccount](docs/sdks/hris/README.md#createhrisbankaccount) - Create a bankaccount
* [createHrisBenefit](docs/sdks/hris/README.md#createhrisbenefit) - Create a benefit
* [createHrisCompany](docs/sdks/hris/README.md#createhriscompany) - Create a company
* [createHrisDeduction](docs/sdks/hris/README.md#createhrisdeduction) - Create a deduction
* [createHrisDevice](docs/sdks/hris/README.md#createhrisdevice) - Create a device
* [createHrisDocument](docs/sdks/hris/README.md#createhrisdocument) - Create a document
* [createHrisEarning](docs/sdks/hris/README.md#createhrisearning) - Create an earning
* [createHrisEmployee](docs/sdks/hris/README.md#createhrisemployee) - Create an employee
* [createHrisGroup](docs/sdks/hris/README.md#createhrisgroup) - Create a group
* [createHrisJob](docs/sdks/hris/README.md#createhrisjob) - Create a job
* [createHrisLocation](docs/sdks/hris/README.md#createhrislocation) - Create a location
* [createHrisTaxonomy](docs/sdks/hris/README.md#createhristaxonomy) - Create a taxonomy
* [createHrisTaxwithholding](docs/sdks/hris/README.md#createhristaxwithholding) - Create a taxwithholding
* [createHrisTimeoff](docs/sdks/hris/README.md#createhristimeoff) - Create a timeoff
* [createHrisTimeshift](docs/sdks/hris/README.md#createhristimeshift) - Create a timeshift
* [getHrisAttendance](docs/sdks/hris/README.md#gethrisattendance) - Retrieve an attendance
* [getHrisBankaccount](docs/sdks/hris/README.md#gethrisbankaccount) - Retrieve a bankaccount
* [getHrisBenefit](docs/sdks/hris/README.md#gethrisbenefit) - Retrieve a benefit
* [getHrisCompany](docs/sdks/hris/README.md#gethriscompany) - Retrieve a company
* [getHrisDeduction](docs/sdks/hris/README.md#gethrisdeduction) - Retrieve a deduction
* [getHrisDevice](docs/sdks/hris/README.md#gethrisdevice) - Retrieve a device
* [getHrisDocument](docs/sdks/hris/README.md#gethrisdocument) - Retrieve a document
* [getHrisEarning](docs/sdks/hris/README.md#gethrisearning) - Retrieve an earning
* [getHrisEmployee](docs/sdks/hris/README.md#gethrisemployee) - Retrieve an employee
* [getHrisGroup](docs/sdks/hris/README.md#gethrisgroup) - Retrieve a group
* [getHrisJob](docs/sdks/hris/README.md#gethrisjob) - Retrieve a job
* [getHrisLocation](docs/sdks/hris/README.md#gethrislocation) - Retrieve a location
* [getHrisPaycode](docs/sdks/hris/README.md#gethrispaycode) - Retrieve a paycode
* [getHrisPayroll](docs/sdks/hris/README.md#gethrispayroll) - Retrieve a payroll
* [getHrisPayslip](docs/sdks/hris/README.md#gethrispayslip) - Retrieve a payslip
* [getHrisTaxonomy](docs/sdks/hris/README.md#gethristaxonomy) - Retrieve a taxonomy
* [getHrisTaxwithholding](docs/sdks/hris/README.md#gethristaxwithholding) - Retrieve a taxwithholding
* [getHrisTimeoff](docs/sdks/hris/README.md#gethristimeoff) - Retrieve a timeoff
* [getHrisTimeshift](docs/sdks/hris/README.md#gethristimeshift) - Retrieve a timeshift
* [listHrisAttendances](docs/sdks/hris/README.md#listhrisattendances) - List all attendances
* [listHrisBankaccounts](docs/sdks/hris/README.md#listhrisbankaccounts) - List all bankaccounts
* [listHrisBenefits](docs/sdks/hris/README.md#listhrisbenefits) - List all benefits
* [listHrisCompanies](docs/sdks/hris/README.md#listhriscompanies) - List all companies
* [listHrisDeductions](docs/sdks/hris/README.md#listhrisdeductions) - List all deductions
* [listHrisDevices](docs/sdks/hris/README.md#listhrisdevices) - List all devices
* [listHrisDocuments](docs/sdks/hris/README.md#listhrisdocuments) - List all documents
* [listHrisEarnings](docs/sdks/hris/README.md#listhrisearnings) - List all earnings
* [listHrisEmployees](docs/sdks/hris/README.md#listhrisemployees) - List all employees
* [listHrisGroups](docs/sdks/hris/README.md#listhrisgroups) - List all groups
* [listHrisJobs](docs/sdks/hris/README.md#listhrisjobs) - List all jobs
* [listHrisLocations](docs/sdks/hris/README.md#listhrislocations) - List all locations
* [listHrisPaycodes](docs/sdks/hris/README.md#listhrispaycodes) - List all paycodes
* [listHrisPayrolls](docs/sdks/hris/README.md#listhrispayrolls) - List all payrolls
* [listHrisPayslips](docs/sdks/hris/README.md#listhrispayslips) - List all payslips
* [listHrisTaxonomies](docs/sdks/hris/README.md#listhristaxonomies) - List all taxonomies
* [listHrisTaxwithholdings](docs/sdks/hris/README.md#listhristaxwithholdings) - List all taxwithholdings
* [listHrisTimeoffs](docs/sdks/hris/README.md#listhristimeoffs) - List all timeoffs
* [listHrisTimeshifts](docs/sdks/hris/README.md#listhristimeshifts) - List all timeshifts
* [patchHrisAttendance](docs/sdks/hris/README.md#patchhrisattendance) - Update an attendance
* [patchHrisBankaccount](docs/sdks/hris/README.md#patchhrisbankaccount) - Update a bankaccount
* [patchHrisBenefit](docs/sdks/hris/README.md#patchhrisbenefit) - Update a benefit
* [patchHrisCompany](docs/sdks/hris/README.md#patchhriscompany) - Update a company
* [patchHrisDeduction](docs/sdks/hris/README.md#patchhrisdeduction) - Update a deduction
* [patchHrisDevice](docs/sdks/hris/README.md#patchhrisdevice) - Update a device
* [patchHrisDocument](docs/sdks/hris/README.md#patchhrisdocument) - Update a document
* [patchHrisEarning](docs/sdks/hris/README.md#patchhrisearning) - Update an earning
* [patchHrisEmployee](docs/sdks/hris/README.md#patchhrisemployee) - Update an employee
* [patchHrisGroup](docs/sdks/hris/README.md#patchhrisgroup) - Update a group
* [patchHrisJob](docs/sdks/hris/README.md#patchhrisjob) - Update a job
* [patchHrisLocation](docs/sdks/hris/README.md#patchhrislocation) - Update a location
* [patchHrisTaxonomy](docs/sdks/hris/README.md#patchhristaxonomy) - Update a taxonomy
* [patchHrisTaxwithholding](docs/sdks/hris/README.md#patchhristaxwithholding) - Update a taxwithholding
* [patchHrisTimeoff](docs/sdks/hris/README.md#patchhristimeoff) - Update a timeoff
* [patchHrisTimeshift](docs/sdks/hris/README.md#patchhristimeshift) - Update a timeshift
* [removeHrisAttendance](docs/sdks/hris/README.md#removehrisattendance) - Remove an attendance
* [removeHrisBankaccount](docs/sdks/hris/README.md#removehrisbankaccount) - Remove a bankaccount
* [removeHrisBenefit](docs/sdks/hris/README.md#removehrisbenefit) - Remove a benefit
* [removeHrisCompany](docs/sdks/hris/README.md#removehriscompany) - Remove a company
* [removeHrisDeduction](docs/sdks/hris/README.md#removehrisdeduction) - Remove a deduction
* [removeHrisDevice](docs/sdks/hris/README.md#removehrisdevice) - Remove a device
* [removeHrisDocument](docs/sdks/hris/README.md#removehrisdocument) - Remove a document
* [removeHrisEarning](docs/sdks/hris/README.md#removehrisearning) - Remove an earning
* [removeHrisEmployee](docs/sdks/hris/README.md#removehrisemployee) - Remove an employee
* [removeHrisGroup](docs/sdks/hris/README.md#removehrisgroup) - Remove a group
* [removeHrisJob](docs/sdks/hris/README.md#removehrisjob) - Remove a job
* [removeHrisLocation](docs/sdks/hris/README.md#removehrislocation) - Remove a location
* [removeHrisTaxonomy](docs/sdks/hris/README.md#removehristaxonomy) - Remove a taxonomy
* [removeHrisTaxwithholding](docs/sdks/hris/README.md#removehristaxwithholding) - Remove a taxwithholding
* [removeHrisTimeoff](docs/sdks/hris/README.md#removehristimeoff) - Remove a timeoff
* [removeHrisTimeshift](docs/sdks/hris/README.md#removehristimeshift) - Remove a timeshift
* [updateHrisAttendance](docs/sdks/hris/README.md#updatehrisattendance) - Update an attendance
* [updateHrisBankaccount](docs/sdks/hris/README.md#updatehrisbankaccount) - Update a bankaccount
* [updateHrisBenefit](docs/sdks/hris/README.md#updatehrisbenefit) - Update a benefit
* [updateHrisCompany](docs/sdks/hris/README.md#updatehriscompany) - Update a company
* [updateHrisDeduction](docs/sdks/hris/README.md#updatehrisdeduction) - Update a deduction
* [updateHrisDevice](docs/sdks/hris/README.md#updatehrisdevice) - Update a device
* [updateHrisDocument](docs/sdks/hris/README.md#updatehrisdocument) - Update a document
* [updateHrisEarning](docs/sdks/hris/README.md#updatehrisearning) - Update an earning
* [updateHrisEmployee](docs/sdks/hris/README.md#updatehrisemployee) - Update an employee
* [updateHrisGroup](docs/sdks/hris/README.md#updatehrisgroup) - Update a group
* [updateHrisJob](docs/sdks/hris/README.md#updatehrisjob) - Update a job
* [updateHrisLocation](docs/sdks/hris/README.md#updatehrislocation) - Update a location
* [updateHrisTaxonomy](docs/sdks/hris/README.md#updatehristaxonomy) - Update a taxonomy
* [updateHrisTaxwithholding](docs/sdks/hris/README.md#updatehristaxwithholding) - Update a taxwithholding
* [updateHrisTimeoff](docs/sdks/hris/README.md#updatehristimeoff) - Update a timeoff
* [updateHrisTimeshift](docs/sdks/hris/README.md#updatehristimeshift) - Update a timeshift

### [Immunization](docs/sdks/immunization/README.md)

* [getFhirImmunization](docs/sdks/immunization/README.md#getfhirimmunization) - Read a Immunization
* [getHealthcareImmunization](docs/sdks/immunization/README.md#gethealthcareimmunization) - Retrieve an immunization
* [listFhirImmunizations](docs/sdks/immunization/README.md#listfhirimmunizations) - Search Immunization resources
* [listHealthcareImmunizations](docs/sdks/immunization/README.md#listhealthcareimmunizations) - List all immunizations

### [Insertionorder](docs/sdks/insertionorder/README.md)

* [createAdsInsertionorder](docs/sdks/insertionorder/README.md#createadsinsertionorder) - Create an insertionorder
* [getAdsInsertionorder](docs/sdks/insertionorder/README.md#getadsinsertionorder) - Retrieve an insertionorder
* [listAdsInsertionorders](docs/sdks/insertionorder/README.md#listadsinsertionorders) - List all insertionorders
* [patchAdsInsertionorder](docs/sdks/insertionorder/README.md#patchadsinsertionorder) - Update an insertionorder
* [removeAdsInsertionorder](docs/sdks/insertionorder/README.md#removeadsinsertionorder) - Remove an insertionorder
* [updateAdsInsertionorder](docs/sdks/insertionorder/README.md#updateadsinsertionorder) - Update an insertionorder

### [Insight](docs/sdks/insight/README.md)

* [getSocialInsight](docs/sdks/insight/README.md#getsocialinsight) - Retrieve an insight
* [listSocialInsights](docs/sdks/insight/README.md#listsocialinsights) - List all insights

### [Inspection](docs/sdks/inspection/README.md)

* [createQmsInspection](docs/sdks/inspection/README.md#createqmsinspection) - Create an inspection
* [getQmsInspection](docs/sdks/inspection/README.md#getqmsinspection) - Retrieve an inspection
* [listQmsInspections](docs/sdks/inspection/README.md#listqmsinspections) - List all inspections
* [patchQmsInspection](docs/sdks/inspection/README.md#patchqmsinspection) - Update an inspection
* [updateQmsInspection](docs/sdks/inspection/README.md#updateqmsinspection) - Update an inspection

### [Instance](docs/sdks/instance/README.md)

* [createComputeInstance](docs/sdks/instance/README.md#createcomputeinstance) - Create an instance
* [getComputeInstance](docs/sdks/instance/README.md#getcomputeinstance) - Retrieve an instance
* [listComputeInstances](docs/sdks/instance/README.md#listcomputeinstances) - List all instances
* [patchComputeInstance](docs/sdks/instance/README.md#patchcomputeinstance) - Update an instance
* [removeComputeInstance](docs/sdks/instance/README.md#removecomputeinstance) - Remove an instance
* [updateComputeInstance](docs/sdks/instance/README.md#updatecomputeinstance) - Update an instance

### [Instructor](docs/sdks/instructor/README.md)

* [createLmsInstructor](docs/sdks/instructor/README.md#createlmsinstructor) - Create an instructor
* [getLmsInstructor](docs/sdks/instructor/README.md#getlmsinstructor) - Retrieve an instructor
* [listLmsInstructors](docs/sdks/instructor/README.md#listlmsinstructors) - List all instructors
* [patchLmsInstructor](docs/sdks/instructor/README.md#patchlmsinstructor) - Update an instructor
* [removeLmsInstructor](docs/sdks/instructor/README.md#removelmsinstructor) - Remove an instructor
* [updateLmsInstructor](docs/sdks/instructor/README.md#updatelmsinstructor) - Update an instructor

### [Integration](docs/sdks/integration/README.md)

* [getUnifiedIntegrationAuth](docs/sdks/integration/README.md#getunifiedintegrationauth) - Authorize or re-authorize a connection
* [listUnifiedIntegrationWorkspaces](docs/sdks/integration/README.md#listunifiedintegrationworkspaces) - Returns all activated integrations in a workspace
* [listUnifiedIntegrations](docs/sdks/integration/README.md#listunifiedintegrations) - Returns all integrations

### [Interview](docs/sdks/interview/README.md)

* [createAtsInterview](docs/sdks/interview/README.md#createatsinterview) - Create an interview
* [getAtsInterview](docs/sdks/interview/README.md#getatsinterview) - Retrieve an interview
* [listAtsInterviews](docs/sdks/interview/README.md#listatsinterviews) - List all interviews
* [patchAtsInterview](docs/sdks/interview/README.md#patchatsinterview) - Update an interview
* [removeAtsInterview](docs/sdks/interview/README.md#removeatsinterview) - Remove an interview
* [updateAtsInterview](docs/sdks/interview/README.md#updateatsinterview) - Update an interview

### [Inventory](docs/sdks/inventory/README.md)

* [createCommerceInventory](docs/sdks/inventory/README.md#createcommerceinventory) - Create an inventory
* [getAdsInventory](docs/sdks/inventory/README.md#getadsinventory) - Retrieve an inventory
* [getCommerceInventory](docs/sdks/inventory/README.md#getcommerceinventory) - Retrieve an inventory
* [listAdsInventories](docs/sdks/inventory/README.md#listadsinventories) - List all inventories
* [listCommerceInventories](docs/sdks/inventory/README.md#listcommerceinventories) - List all inventories
* [patchCommerceInventory](docs/sdks/inventory/README.md#patchcommerceinventory) - Update an inventory
* [removeCommerceInventory](docs/sdks/inventory/README.md#removecommerceinventory) - Remove an inventory
* [updateCommerceInventory](docs/sdks/inventory/README.md#updatecommerceinventory) - Update an inventory

### [Invoice](docs/sdks/invoice/README.md)

* [createAccountingInvoice](docs/sdks/invoice/README.md#createaccountinginvoice) - Create an invoice
* [getAccountingInvoice](docs/sdks/invoice/README.md#getaccountinginvoice) - Retrieve an invoice
* [listAccountingInvoices](docs/sdks/invoice/README.md#listaccountinginvoices) - List all invoices
* [patchAccountingInvoice](docs/sdks/invoice/README.md#patchaccountinginvoice) - Update an invoice
* [removeAccountingInvoice](docs/sdks/invoice/README.md#removeaccountinginvoice) - Remove an invoice
* [updateAccountingInvoice](docs/sdks/invoice/README.md#updateaccountinginvoice) - Update an invoice

### [Issue](docs/sdks/issue/README.md)

* [createQmsIssue](docs/sdks/issue/README.md#createqmsissue) - Create an issue
* [getQmsIssue](docs/sdks/issue/README.md#getqmsissue) - Retrieve an issue
* [getUnifiedIssue](docs/sdks/issue/README.md#getunifiedissue) - Retrieve support issue
* [listQmsIssues](docs/sdks/issue/README.md#listqmsissues) - List all issues
* [listUnifiedIssues](docs/sdks/issue/README.md#listunifiedissues) - List support issues
* [patchQmsIssue](docs/sdks/issue/README.md#patchqmsissue) - Update an issue
* [updateQmsIssue](docs/sdks/issue/README.md#updateqmsissue) - Update an issue

### [Item](docs/sdks/item/README.md)

* [createCommerceItem](docs/sdks/item/README.md#createcommerceitem) - Create an item
* [getCommerceItem](docs/sdks/item/README.md#getcommerceitem) - Retrieve an item
* [listCommerceItems](docs/sdks/item/README.md#listcommerceitems) - List all items
* [patchCommerceItem](docs/sdks/item/README.md#patchcommerceitem) - Update an item
* [removeCommerceItem](docs/sdks/item/README.md#removecommerceitem) - Remove an item
* [updateCommerceItem](docs/sdks/item/README.md#updatecommerceitem) - Update an item

### [Itemvariant](docs/sdks/itemvariant/README.md)

* [createCommerceItemvariant](docs/sdks/itemvariant/README.md#createcommerceitemvariant) - Create an itemvariant
* [getCommerceItemvariant](docs/sdks/itemvariant/README.md#getcommerceitemvariant) - Retrieve an itemvariant
* [listCommerceItemvariants](docs/sdks/itemvariant/README.md#listcommerceitemvariants) - List all itemvariants
* [patchCommerceItemvariant](docs/sdks/itemvariant/README.md#patchcommerceitemvariant) - Update an itemvariant
* [removeCommerceItemvariant](docs/sdks/itemvariant/README.md#removecommerceitemvariant) - Remove an itemvariant
* [updateCommerceItemvariant](docs/sdks/itemvariant/README.md#updatecommerceitemvariant) - Update an itemvariant

### [Job](docs/sdks/job/README.md)

* [createAtsJob](docs/sdks/job/README.md#createatsjob) - Create a job
* [createHrisJob](docs/sdks/job/README.md#createhrisjob) - Create a job
* [getAtsJob](docs/sdks/job/README.md#getatsjob) - Retrieve a job
* [getHrisJob](docs/sdks/job/README.md#gethrisjob) - Retrieve a job
* [listAtsJobs](docs/sdks/job/README.md#listatsjobs) - List all jobs
* [listHrisJobs](docs/sdks/job/README.md#listhrisjobs) - List all jobs
* [patchAtsJob](docs/sdks/job/README.md#patchatsjob) - Update a job
* [patchHrisJob](docs/sdks/job/README.md#patchhrisjob) - Update a job
* [removeAtsJob](docs/sdks/job/README.md#removeatsjob) - Remove a job
* [removeHrisJob](docs/sdks/job/README.md#removehrisjob) - Remove a job
* [updateAtsJob](docs/sdks/job/README.md#updateatsjob) - Update a job
* [updateHrisJob](docs/sdks/job/README.md#updatehrisjob) - Update a job

### [Journal](docs/sdks/journal/README.md)

* [createAccountingJournal](docs/sdks/journal/README.md#createaccountingjournal) - Create a journal
* [getAccountingJournal](docs/sdks/journal/README.md#getaccountingjournal) - Retrieve a journal
* [listAccountingJournals](docs/sdks/journal/README.md#listaccountingjournals) - List all journals
* [patchAccountingJournal](docs/sdks/journal/README.md#patchaccountingjournal) - Update a journal
* [removeAccountingJournal](docs/sdks/journal/README.md#removeaccountingjournal) - Remove a journal
* [updateAccountingJournal](docs/sdks/journal/README.md#updateaccountingjournal) - Update a journal

### [Key](docs/sdks/key/README.md)

* [createComputeKey](docs/sdks/key/README.md#createcomputekey) - Create a key
* [getComputeKey](docs/sdks/key/README.md#getcomputekey) - Retrieve a key
* [listComputeKeys](docs/sdks/key/README.md#listcomputekeys) - List all keys
* [patchComputeKey](docs/sdks/key/README.md#patchcomputekey) - Update a key
* [removeComputeKey](docs/sdks/key/README.md#removecomputekey) - Remove a key
* [updateComputeKey](docs/sdks/key/README.md#updatecomputekey) - Update a key

### [Keyword](docs/sdks/keyword/README.md)

* [createAdsKeyword](docs/sdks/keyword/README.md#createadskeyword) - Create a keyword
* [getAdsKeyword](docs/sdks/keyword/README.md#getadskeyword) - Retrieve a keyword
* [listAdsKeywords](docs/sdks/keyword/README.md#listadskeywords) - List all keywords
* [patchAdsKeyword](docs/sdks/keyword/README.md#patchadskeyword) - Update a keyword
* [removeAdsKeyword](docs/sdks/keyword/README.md#removeadskeyword) - Remove a keyword
* [updateAdsKeyword](docs/sdks/keyword/README.md#updateadskeyword) - Update a keyword

### [Kms](docs/sdks/kms/README.md)

* [createKmsComment](docs/sdks/kms/README.md#createkmscomment) - Create a comment
* [createKmsPage](docs/sdks/kms/README.md#createkmspage) - Create a page
* [createKmsSpace](docs/sdks/kms/README.md#createkmsspace) - Create a space
* [getKmsComment](docs/sdks/kms/README.md#getkmscomment) - Retrieve a comment
* [getKmsPage](docs/sdks/kms/README.md#getkmspage) - Retrieve a page
* [getKmsSpace](docs/sdks/kms/README.md#getkmsspace) - Retrieve a space
* [listKmsComments](docs/sdks/kms/README.md#listkmscomments) - List all comments
* [listKmsPages](docs/sdks/kms/README.md#listkmspages) - List all pages
* [listKmsSpaces](docs/sdks/kms/README.md#listkmsspaces) - List all spaces
* [patchKmsComment](docs/sdks/kms/README.md#patchkmscomment) - Update a comment
* [patchKmsPage](docs/sdks/kms/README.md#patchkmspage) - Update a page
* [patchKmsSpace](docs/sdks/kms/README.md#patchkmsspace) - Update a space
* [removeKmsComment](docs/sdks/kms/README.md#removekmscomment) - Remove a comment
* [removeKmsPage](docs/sdks/kms/README.md#removekmspage) - Remove a page
* [removeKmsSpace](docs/sdks/kms/README.md#removekmsspace) - Remove a space
* [updateKmsComment](docs/sdks/kms/README.md#updatekmscomment) - Update a comment
* [updateKmsPage](docs/sdks/kms/README.md#updatekmspage) - Update a page
* [updateKmsSpace](docs/sdks/kms/README.md#updatekmsspace) - Update a space

### [Label](docs/sdks/label/README.md)

* [createShippingLabel](docs/sdks/label/README.md#createshippinglabel) - Create a label
* [getShippingLabel](docs/sdks/label/README.md#getshippinglabel) - Retrieve a label
* [listShippingLabels](docs/sdks/label/README.md#listshippinglabels) - List all labels
* [patchShippingLabel](docs/sdks/label/README.md#patchshippinglabel) - Update a label
* [removeShippingLabel](docs/sdks/label/README.md#removeshippinglabel) - Remove a label
* [updateShippingLabel](docs/sdks/label/README.md#updateshippinglabel) - Update a label

### [Lead](docs/sdks/lead/README.md)

* [createCrmLead](docs/sdks/lead/README.md#createcrmlead) - Create a lead
* [getCrmLead](docs/sdks/lead/README.md#getcrmlead) - Retrieve a lead
* [listCrmLeads](docs/sdks/lead/README.md#listcrmleads) - List all leads
* [patchCrmLead](docs/sdks/lead/README.md#patchcrmlead) - Update a lead
* [removeCrmLead](docs/sdks/lead/README.md#removecrmlead) - Remove a lead
* [updateCrmLead](docs/sdks/lead/README.md#updatecrmlead) - Update a lead

### [Lease](docs/sdks/lease/README.md)

* [createPropertyLease](docs/sdks/lease/README.md#createpropertylease) - Create a lease
* [getPropertyLease](docs/sdks/lease/README.md#getpropertylease) - Retrieve a lease
* [listPropertyLeases](docs/sdks/lease/README.md#listpropertyleases) - List all leases
* [patchPropertyLease](docs/sdks/lease/README.md#patchpropertylease) - Update a lease
* [removePropertyLease](docs/sdks/lease/README.md#removepropertylease) - Remove a lease
* [updatePropertyLease](docs/sdks/lease/README.md#updatepropertylease) - Update a lease

### [Legal](docs/sdks/legal/README.md)

* [createLegalExpense](docs/sdks/legal/README.md#createlegalexpense) - Create an expense
* [createLegalMatter](docs/sdks/legal/README.md#createlegalmatter) - Create a matter
* [createLegalPracticearea](docs/sdks/legal/README.md#createlegalpracticearea) - Create a practicearea
* [createLegalTimeentry](docs/sdks/legal/README.md#createlegaltimeentry) - Create a timeentry
* [getLegalExpense](docs/sdks/legal/README.md#getlegalexpense) - Retrieve an expense
* [getLegalMatter](docs/sdks/legal/README.md#getlegalmatter) - Retrieve a matter
* [getLegalPracticearea](docs/sdks/legal/README.md#getlegalpracticearea) - Retrieve a practicearea
* [getLegalTimeentry](docs/sdks/legal/README.md#getlegaltimeentry) - Retrieve a timeentry
* [listLegalExpenses](docs/sdks/legal/README.md#listlegalexpenses) - List all expenses
* [listLegalMatters](docs/sdks/legal/README.md#listlegalmatters) - List all matters
* [listLegalPracticeareas](docs/sdks/legal/README.md#listlegalpracticeareas) - List all practiceareas
* [listLegalTimeentries](docs/sdks/legal/README.md#listlegaltimeentries) - List all timeentries
* [patchLegalExpense](docs/sdks/legal/README.md#patchlegalexpense) - Update an expense
* [patchLegalMatter](docs/sdks/legal/README.md#patchlegalmatter) - Update a matter
* [patchLegalPracticearea](docs/sdks/legal/README.md#patchlegalpracticearea) - Update a practicearea
* [patchLegalTimeentry](docs/sdks/legal/README.md#patchlegaltimeentry) - Update a timeentry
* [removeLegalExpense](docs/sdks/legal/README.md#removelegalexpense) - Remove an expense
* [removeLegalMatter](docs/sdks/legal/README.md#removelegalmatter) - Remove a matter
* [removeLegalPracticearea](docs/sdks/legal/README.md#removelegalpracticearea) - Remove a practicearea
* [removeLegalTimeentry](docs/sdks/legal/README.md#removelegaltimeentry) - Remove a timeentry
* [updateLegalExpense](docs/sdks/legal/README.md#updatelegalexpense) - Update an expense
* [updateLegalMatter](docs/sdks/legal/README.md#updatelegalmatter) - Update a matter
* [updateLegalPracticearea](docs/sdks/legal/README.md#updatelegalpracticearea) - Update a practicearea
* [updateLegalTimeentry](docs/sdks/legal/README.md#updatelegaltimeentry) - Update a timeentry

### [Link](docs/sdks/link/README.md)

* [createCalendarLink](docs/sdks/link/README.md#createcalendarlink) - Create a link
* [createPaymentLink](docs/sdks/link/README.md#createpaymentlink) - Create a link
* [getCalendarLink](docs/sdks/link/README.md#getcalendarlink) - Retrieve a link
* [getPaymentLink](docs/sdks/link/README.md#getpaymentlink) - Retrieve a link
* [listCalendarLinks](docs/sdks/link/README.md#listcalendarlinks) - List all links
* [listPaymentLinks](docs/sdks/link/README.md#listpaymentlinks) - List all links
* [patchCalendarLink](docs/sdks/link/README.md#patchcalendarlink) - Update a link
* [patchPaymentLink](docs/sdks/link/README.md#patchpaymentlink) - Update a link
* [removeCalendarLink](docs/sdks/link/README.md#removecalendarlink) - Remove a link
* [removePaymentLink](docs/sdks/link/README.md#removepaymentlink) - Remove a link
* [updateCalendarLink](docs/sdks/link/README.md#updatecalendarlink) - Update a link
* [updatePaymentLink](docs/sdks/link/README.md#updatepaymentlink) - Update a link

### [List](docs/sdks/list/README.md)

* [createMartechList](docs/sdks/list/README.md#createmartechlist) - Create a list
* [getMartechList](docs/sdks/list/README.md#getmartechlist) - Retrieve a list
* [listMartechLists](docs/sdks/list/README.md#listmartechlists) - List all lists
* [patchMartechList](docs/sdks/list/README.md#patchmartechlist) - Update a list
* [removeMartechList](docs/sdks/list/README.md#removemartechlist) - Remove a list
* [updateMartechList](docs/sdks/list/README.md#updatemartechlist) - Update a list

### [Listing](docs/sdks/listing/README.md)

* [createPropertyListing](docs/sdks/listing/README.md#createpropertylisting) - Create a listing
* [getPropertyListing](docs/sdks/listing/README.md#getpropertylisting) - Retrieve a listing
* [listPropertyListings](docs/sdks/listing/README.md#listpropertylistings) - List all listings
* [patchPropertyListing](docs/sdks/listing/README.md#patchpropertylisting) - Update a listing
* [removePropertyListing](docs/sdks/listing/README.md#removepropertylisting) - Remove a listing
* [updatePropertyListing](docs/sdks/listing/README.md#updatepropertylisting) - Update a listing

### [Lms](docs/sdks/lms/README.md)

* [createLmsActivity](docs/sdks/lms/README.md#createlmsactivity) - Create an activity
* [createLmsClass](docs/sdks/lms/README.md#createlmsclass) - Create a class
* [createLmsCollection](docs/sdks/lms/README.md#createlmscollection) - Create a collection
* [createLmsContent](docs/sdks/lms/README.md#createlmscontent) - Create a content
* [createLmsCourse](docs/sdks/lms/README.md#createlmscourse) - Create a course
* [createLmsInstructor](docs/sdks/lms/README.md#createlmsinstructor) - Create an instructor
* [createLmsStudent](docs/sdks/lms/README.md#createlmsstudent) - Create a student
* [getLmsActivity](docs/sdks/lms/README.md#getlmsactivity) - Retrieve an activity
* [getLmsClass](docs/sdks/lms/README.md#getlmsclass) - Retrieve a class
* [getLmsCollection](docs/sdks/lms/README.md#getlmscollection) - Retrieve a collection
* [getLmsContent](docs/sdks/lms/README.md#getlmscontent) - Retrieve a content
* [getLmsCourse](docs/sdks/lms/README.md#getlmscourse) - Retrieve a course
* [getLmsInstructor](docs/sdks/lms/README.md#getlmsinstructor) - Retrieve an instructor
* [getLmsStudent](docs/sdks/lms/README.md#getlmsstudent) - Retrieve a student
* [listLmsActivities](docs/sdks/lms/README.md#listlmsactivities) - List all activities
* [listLmsClasses](docs/sdks/lms/README.md#listlmsclasses) - List all classes
* [listLmsCollections](docs/sdks/lms/README.md#listlmscollections) - List all collections
* [listLmsContents](docs/sdks/lms/README.md#listlmscontents) - List all contents
* [listLmsCourses](docs/sdks/lms/README.md#listlmscourses) - List all courses
* [listLmsInstructors](docs/sdks/lms/README.md#listlmsinstructors) - List all instructors
* [listLmsStudents](docs/sdks/lms/README.md#listlmsstudents) - List all students
* [patchLmsActivity](docs/sdks/lms/README.md#patchlmsactivity) - Update an activity
* [patchLmsClass](docs/sdks/lms/README.md#patchlmsclass) - Update a class
* [patchLmsCollection](docs/sdks/lms/README.md#patchlmscollection) - Update a collection
* [patchLmsContent](docs/sdks/lms/README.md#patchlmscontent) - Update a content
* [patchLmsCourse](docs/sdks/lms/README.md#patchlmscourse) - Update a course
* [patchLmsInstructor](docs/sdks/lms/README.md#patchlmsinstructor) - Update an instructor
* [patchLmsStudent](docs/sdks/lms/README.md#patchlmsstudent) - Update a student
* [removeLmsActivity](docs/sdks/lms/README.md#removelmsactivity) - Remove an activity
* [removeLmsClass](docs/sdks/lms/README.md#removelmsclass) - Remove a class
* [removeLmsCollection](docs/sdks/lms/README.md#removelmscollection) - Remove a collection
* [removeLmsContent](docs/sdks/lms/README.md#removelmscontent) - Remove a content
* [removeLmsCourse](docs/sdks/lms/README.md#removelmscourse) - Remove a course
* [removeLmsInstructor](docs/sdks/lms/README.md#removelmsinstructor) - Remove an instructor
* [removeLmsStudent](docs/sdks/lms/README.md#removelmsstudent) - Remove a student
* [updateLmsActivity](docs/sdks/lms/README.md#updatelmsactivity) - Update an activity
* [updateLmsClass](docs/sdks/lms/README.md#updatelmsclass) - Update a class
* [updateLmsCollection](docs/sdks/lms/README.md#updatelmscollection) - Update a collection
* [updateLmsContent](docs/sdks/lms/README.md#updatelmscontent) - Update a content
* [updateLmsCourse](docs/sdks/lms/README.md#updatelmscourse) - Update a course
* [updateLmsInstructor](docs/sdks/lms/README.md#updatelmsinstructor) - Update an instructor
* [updateLmsStudent](docs/sdks/lms/README.md#updatelmsstudent) - Update a student

### [Location](docs/sdks/location/README.md)

* [createCommerceLocation](docs/sdks/location/README.md#createcommercelocation) - Create a location
* [createHrisLocation](docs/sdks/location/README.md#createhrislocation) - Create a location
* [getCalendarLocation](docs/sdks/location/README.md#getcalendarlocation) - Retrieve a location
* [getClubsLocation](docs/sdks/location/README.md#getclubslocation) - Retrieve a location
* [getCommerceLocation](docs/sdks/location/README.md#getcommercelocation) - Retrieve a location
* [getFhirLocation](docs/sdks/location/README.md#getfhirlocation) - Read a Location
* [getHealthcareLocation](docs/sdks/location/README.md#gethealthcarelocation) - Retrieve a location
* [getHrisLocation](docs/sdks/location/README.md#gethrislocation) - Retrieve a location
* [listCalendarLocations](docs/sdks/location/README.md#listcalendarlocations) - List all locations
* [listClubsLocations](docs/sdks/location/README.md#listclubslocations) - List all locations
* [listCommerceLocations](docs/sdks/location/README.md#listcommercelocations) - List all locations
* [listEnrichLocations](docs/sdks/location/README.md#listenrichlocations) - Retrieve geocoding information for a location
* [listFhirLocations](docs/sdks/location/README.md#listfhirlocations) - Search Location resources
* [listHealthcareLocations](docs/sdks/location/README.md#listhealthcarelocations) - List all locations
* [listHrisLocations](docs/sdks/location/README.md#listhrislocations) - List all locations
* [patchCommerceLocation](docs/sdks/location/README.md#patchcommercelocation) - Update a location
* [patchHrisLocation](docs/sdks/location/README.md#patchhrislocation) - Update a location
* [removeCommerceLocation](docs/sdks/location/README.md#removecommercelocation) - Remove a location
* [removeHrisLocation](docs/sdks/location/README.md#removehrislocation) - Remove a location
* [updateCommerceLocation](docs/sdks/location/README.md#updatecommercelocation) - Update a location
* [updateHrisLocation](docs/sdks/location/README.md#updatehrislocation) - Update a location

### [Login](docs/sdks/login/README.md)

* [getUnifiedIntegrationLogin](docs/sdks/login/README.md#getunifiedintegrationlogin) - Sign in a user

### [Martech](docs/sdks/martech/README.md)

* [createMartechCampaign](docs/sdks/martech/README.md#createmartechcampaign) - Create a campaign
* [createMartechList](docs/sdks/martech/README.md#createmartechlist) - Create a list
* [createMartechMember](docs/sdks/martech/README.md#createmartechmember) - Create a member
* [getMartechCampaign](docs/sdks/martech/README.md#getmartechcampaign) - Retrieve a campaign
* [getMartechList](docs/sdks/martech/README.md#getmartechlist) - Retrieve a list
* [getMartechMember](docs/sdks/martech/README.md#getmartechmember) - Retrieve a member
* [listMartechCampaigns](docs/sdks/martech/README.md#listmartechcampaigns) - List all campaigns
* [listMartechLists](docs/sdks/martech/README.md#listmartechlists) - List all lists
* [listMartechMembers](docs/sdks/martech/README.md#listmartechmembers) - List all members
* [listMartechReports](docs/sdks/martech/README.md#listmartechreports) - List all reports
* [patchMartechCampaign](docs/sdks/martech/README.md#patchmartechcampaign) - Update a campaign
* [patchMartechList](docs/sdks/martech/README.md#patchmartechlist) - Update a list
* [patchMartechMember](docs/sdks/martech/README.md#patchmartechmember) - Update a member
* [removeMartechCampaign](docs/sdks/martech/README.md#removemartechcampaign) - Remove a campaign
* [removeMartechList](docs/sdks/martech/README.md#removemartechlist) - Remove a list
* [removeMartechMember](docs/sdks/martech/README.md#removemartechmember) - Remove a member
* [updateMartechCampaign](docs/sdks/martech/README.md#updatemartechcampaign) - Update a campaign
* [updateMartechList](docs/sdks/martech/README.md#updatemartechlist) - Update a list
* [updateMartechMember](docs/sdks/martech/README.md#updatemartechmember) - Update a member

### [Matter](docs/sdks/matter/README.md)

* [createLegalMatter](docs/sdks/matter/README.md#createlegalmatter) - Create a matter
* [getLegalMatter](docs/sdks/matter/README.md#getlegalmatter) - Retrieve a matter
* [listLegalMatters](docs/sdks/matter/README.md#listlegalmatters) - List all matters
* [patchLegalMatter](docs/sdks/matter/README.md#patchlegalmatter) - Update a matter
* [removeLegalMatter](docs/sdks/matter/README.md#removelegalmatter) - Remove a matter
* [updateLegalMatter](docs/sdks/matter/README.md#updatelegalmatter) - Update a matter

### [Medication](docs/sdks/medication/README.md)

* [getHealthcareMedication](docs/sdks/medication/README.md#gethealthcaremedication) - Retrieve a medication
* [listHealthcareMedications](docs/sdks/medication/README.md#listhealthcaremedications) - List all medications

### [Medicationrequest](docs/sdks/medicationrequest/README.md)

* [getFhirMedicationrequest](docs/sdks/medicationrequest/README.md#getfhirmedicationrequest) - Read a MedicationRequest
* [listFhirMedicationrequests](docs/sdks/medicationrequest/README.md#listfhirmedicationrequests) - Search MedicationRequest resources

### [Member](docs/sdks/member/README.md)

* [createMartechMember](docs/sdks/member/README.md#createmartechmember) - Create a member
* [getClubsMember](docs/sdks/member/README.md#getclubsmember) - Retrieve a member
* [getMartechMember](docs/sdks/member/README.md#getmartechmember) - Retrieve a member
* [listClubsMembers](docs/sdks/member/README.md#listclubsmembers) - List all members
* [listMartechMembers](docs/sdks/member/README.md#listmartechmembers) - List all members
* [patchMartechMember](docs/sdks/member/README.md#patchmartechmember) - Update a member
* [removeMartechMember](docs/sdks/member/README.md#removemartechmember) - Remove a member
* [updateMartechMember](docs/sdks/member/README.md#updatemartechmember) - Update a member

### [Memory](docs/sdks/memory/README.md)

* [createGenaiMemory](docs/sdks/memory/README.md#creategenaimemory) - Create a memory
* [getGenaiMemory](docs/sdks/memory/README.md#getgenaimemory) - Retrieve a memory
* [listGenaiMemories](docs/sdks/memory/README.md#listgenaimemories) - List all memories
* [patchGenaiMemory](docs/sdks/memory/README.md#patchgenaimemory) - Update a memory
* [removeGenaiMemory](docs/sdks/memory/README.md#removegenaimemory) - Remove a memory
* [updateGenaiMemory](docs/sdks/memory/README.md#updategenaimemory) - Update a memory

### [Message](docs/sdks/message/README.md)

* [createMessagingMessage](docs/sdks/message/README.md#createmessagingmessage) - Create a message
* [getMessagingMessage](docs/sdks/message/README.md#getmessagingmessage) - Retrieve a message
* [listMessagingMessages](docs/sdks/message/README.md#listmessagingmessages) - List all messages
* [patchMessagingMessage](docs/sdks/message/README.md#patchmessagingmessage) - Update a message
* [removeMessagingMessage](docs/sdks/message/README.md#removemessagingmessage) - Remove a message
* [updateMessagingMessage](docs/sdks/message/README.md#updatemessagingmessage) - Update a message

### [Messaging](docs/sdks/messaging/README.md)

* [createMessagingChannel](docs/sdks/messaging/README.md#createmessagingchannel) - Create a channel
* [createMessagingMessage](docs/sdks/messaging/README.md#createmessagingmessage) - Create a message
* [getMessagingChannel](docs/sdks/messaging/README.md#getmessagingchannel) - Retrieve a channel
* [getMessagingMessage](docs/sdks/messaging/README.md#getmessagingmessage) - Retrieve a message
* [listMessagingChannels](docs/sdks/messaging/README.md#listmessagingchannels) - List all channels
* [listMessagingMessages](docs/sdks/messaging/README.md#listmessagingmessages) - List all messages
* [patchMessagingChannel](docs/sdks/messaging/README.md#patchmessagingchannel) - Update a channel
* [patchMessagingEvent](docs/sdks/messaging/README.md#patchmessagingevent) - Update an event
* [patchMessagingMessage](docs/sdks/messaging/README.md#patchmessagingmessage) - Update a message
* [removeMessagingChannel](docs/sdks/messaging/README.md#removemessagingchannel) - Remove a channel
* [removeMessagingMessage](docs/sdks/messaging/README.md#removemessagingmessage) - Remove a message
* [updateMessagingChannel](docs/sdks/messaging/README.md#updatemessagingchannel) - Update a channel
* [updateMessagingEvent](docs/sdks/messaging/README.md#updatemessagingevent) - Update an event
* [updateMessagingMessage](docs/sdks/messaging/README.md#updatemessagingmessage) - Update a message

### [Metadata](docs/sdks/metadata/README.md)

* [createMetadataMetadata](docs/sdks/metadata/README.md#createmetadatametadata) - Create a metadata
* [getMetadataMetadata](docs/sdks/metadata/README.md#getmetadatametadata) - Retrieve a metadata
* [listFhirMetadatas](docs/sdks/metadata/README.md#listfhirmetadatas) - Get the CapabilityStatement
* [listMetadataMetadatas](docs/sdks/metadata/README.md#listmetadatametadatas) - List all metadatas
* [patchMetadataMetadata](docs/sdks/metadata/README.md#patchmetadatametadata) - Update a metadata
* [removeMetadataMetadata](docs/sdks/metadata/README.md#removemetadatametadata) - Remove a metadata
* [updateMetadataMetadata](docs/sdks/metadata/README.md#updatemetadatametadata) - Update a metadata

### [Model](docs/sdks/model/README.md)

* [getGenaiModel](docs/sdks/model/README.md#getgenaimodel) - Retrieve a model
* [listGenaiModels](docs/sdks/model/README.md#listgenaimodels) - List all models

### [Note](docs/sdks/note/README.md)

* [createTicketingNote](docs/sdks/note/README.md#createticketingnote) - Create a note
* [getTicketingNote](docs/sdks/note/README.md#getticketingnote) - Retrieve a note
* [listTicketingNotes](docs/sdks/note/README.md#listticketingnotes) - List all notes
* [patchTicketingNote](docs/sdks/note/README.md#patchticketingnote) - Update a note
* [removeTicketingNote](docs/sdks/note/README.md#removeticketingnote) - Remove a note
* [updateTicketingNote](docs/sdks/note/README.md#updateticketingnote) - Update a note

### [Notification](docs/sdks/notification/README.md)

* [listUnifiedNotifications](docs/sdks/notification/README.md#listunifiednotifications) - List event notifications

### [Observation](docs/sdks/observation/README.md)

* [createHealthcareObservation](docs/sdks/observation/README.md#createhealthcareobservation) - Create an observation
* [getFhirObservation](docs/sdks/observation/README.md#getfhirobservation) - Read a Observation
* [getHealthcareObservation](docs/sdks/observation/README.md#gethealthcareobservation) - Retrieve an observation
* [listFhirObservations](docs/sdks/observation/README.md#listfhirobservations) - Search Observation resources
* [listHealthcareObservations](docs/sdks/observation/README.md#listhealthcareobservations) - List all observations

### [Opcode](docs/sdks/opcode/README.md)

* [createDmsOpcode](docs/sdks/opcode/README.md#createdmsopcode) - Create an opcode
* [getDmsOpcode](docs/sdks/opcode/README.md#getdmsopcode) - Retrieve an opcode
* [listDmsOpcodes](docs/sdks/opcode/README.md#listdmsopcodes) - List all opcodes
* [patchDmsOpcode](docs/sdks/opcode/README.md#patchdmsopcode) - Update an opcode
* [updateDmsOpcode](docs/sdks/opcode/README.md#updatedmsopcode) - Update an opcode

### [Order](docs/sdks/order/README.md)

* [~~createAccountingOrder~~](docs/sdks/order/README.md#createaccountingorder) - Create an order :warning: **Deprecated**
* [createAssessmentOrder](docs/sdks/order/README.md#createassessmentorder) - Create an order
* [createPrintingOrder](docs/sdks/order/README.md#createprintingorder) - Create an order
* [~~getAccountingOrder~~](docs/sdks/order/README.md#getaccountingorder) - Retrieve an order :warning: **Deprecated**
* [getAssessmentOrder](docs/sdks/order/README.md#getassessmentorder) - Retrieve an order
* [getPrintingOrder](docs/sdks/order/README.md#getprintingorder) - Retrieve an order
* [~~listAccountingOrders~~](docs/sdks/order/README.md#listaccountingorders) - List all orders :warning: **Deprecated**
* [listPrintingOrders](docs/sdks/order/README.md#listprintingorders) - List all orders
* [~~patchAccountingOrder~~](docs/sdks/order/README.md#patchaccountingorder) - Update an order :warning: **Deprecated**
* [patchAssessmentOrder](docs/sdks/order/README.md#patchassessmentorder) - Update an order
* [patchPrintingOrder](docs/sdks/order/README.md#patchprintingorder) - Update an order
* [~~removeAccountingOrder~~](docs/sdks/order/README.md#removeaccountingorder) - Remove an order :warning: **Deprecated**
* [removePrintingOrder](docs/sdks/order/README.md#removeprintingorder) - Remove an order
* [~~updateAccountingOrder~~](docs/sdks/order/README.md#updateaccountingorder) - Update an order :warning: **Deprecated**
* [updateAssessmentOrder](docs/sdks/order/README.md#updateassessmentorder) - Update an order
* [updatePrintingOrder](docs/sdks/order/README.md#updateprintingorder) - Update an order

### [Organization](docs/sdks/organization/README.md)

* [createAdsOrganization](docs/sdks/organization/README.md#createadsorganization) - Create an organization
* [createGenaiOrganization](docs/sdks/organization/README.md#creategenaiorganization) - Create an organization
* [createRepoOrganization](docs/sdks/organization/README.md#createrepoorganization) - Create an organization
* [getAccountingOrganization](docs/sdks/organization/README.md#getaccountingorganization) - Retrieve an organization
* [getAdsOrganization](docs/sdks/organization/README.md#getadsorganization) - Retrieve an organization
* [getGenaiOrganization](docs/sdks/organization/README.md#getgenaiorganization) - Retrieve an organization
* [getRepoOrganization](docs/sdks/organization/README.md#getrepoorganization) - Retrieve an organization
* [listAccountingOrganizations](docs/sdks/organization/README.md#listaccountingorganizations) - List all organizations
* [listAdsOrganizations](docs/sdks/organization/README.md#listadsorganizations) - List all organizations
* [listGenaiOrganizations](docs/sdks/organization/README.md#listgenaiorganizations) - List all organizations
* [listRepoOrganizations](docs/sdks/organization/README.md#listrepoorganizations) - List all organizations
* [patchAdsOrganization](docs/sdks/organization/README.md#patchadsorganization) - Update an organization
* [patchGenaiOrganization](docs/sdks/organization/README.md#patchgenaiorganization) - Update an organization
* [patchRepoOrganization](docs/sdks/organization/README.md#patchrepoorganization) - Update an organization
* [removeAdsOrganization](docs/sdks/organization/README.md#removeadsorganization) - Remove an organization
* [removeGenaiOrganization](docs/sdks/organization/README.md#removegenaiorganization) - Remove an organization
* [removeRepoOrganization](docs/sdks/organization/README.md#removerepoorganization) - Remove an organization
* [updateAdsOrganization](docs/sdks/organization/README.md#updateadsorganization) - Update an organization
* [updateGenaiOrganization](docs/sdks/organization/README.md#updategenaiorganization) - Update an organization
* [updateRepoOrganization](docs/sdks/organization/README.md#updaterepoorganization) - Update an organization

### [Package](docs/sdks/package/README.md)

* [createAssessmentPackage](docs/sdks/package/README.md#createassessmentpackage) - Create an assessment package
* [getAssessmentPackage](docs/sdks/package/README.md#getassessmentpackage) - Get an assessment package
* [getVerificationPackage](docs/sdks/package/README.md#getverificationpackage) - Retrieve a package
* [listAssessmentPackages](docs/sdks/package/README.md#listassessmentpackages) - List assessment packages
* [listVerificationPackages](docs/sdks/package/README.md#listverificationpackages) - List all packages
* [patchAssessmentPackage](docs/sdks/package/README.md#patchassessmentpackage) - Update an assessment package
* [removeAssessmentPackage](docs/sdks/package/README.md#removeassessmentpackage) - Delete an assessment package
* [updateAssessmentPackage](docs/sdks/package/README.md#updateassessmentpackage) - Update an assessment package

### [Page](docs/sdks/page/README.md)

* [createKmsPage](docs/sdks/page/README.md#createkmspage) - Create a page
* [getKmsPage](docs/sdks/page/README.md#getkmspage) - Retrieve a page
* [listKmsPages](docs/sdks/page/README.md#listkmspages) - List all pages
* [patchKmsPage](docs/sdks/page/README.md#patchkmspage) - Update a page
* [removeKmsPage](docs/sdks/page/README.md#removekmspage) - Remove a page
* [updateKmsPage](docs/sdks/page/README.md#updatekmspage) - Update a page

### [Part](docs/sdks/part/README.md)

* [createDmsPart](docs/sdks/part/README.md#createdmspart) - Create a part
* [createPlmPart](docs/sdks/part/README.md#createplmpart) - Create a part
* [getDmsPart](docs/sdks/part/README.md#getdmspart) - Retrieve a part
* [getPlmPart](docs/sdks/part/README.md#getplmpart) - Retrieve a part
* [listDmsParts](docs/sdks/part/README.md#listdmsparts) - List all parts
* [listPlmParts](docs/sdks/part/README.md#listplmparts) - List all parts
* [patchDmsPart](docs/sdks/part/README.md#patchdmspart) - Update a part
* [patchPlmPart](docs/sdks/part/README.md#patchplmpart) - Update a part
* [removePlmPart](docs/sdks/part/README.md#removeplmpart) - Remove a part
* [updateDmsPart](docs/sdks/part/README.md#updatedmspart) - Update a part
* [updatePlmPart](docs/sdks/part/README.md#updateplmpart) - Update a part

### [Partner](docs/sdks/partner/README.md)

* [createAffiliatePartner](docs/sdks/partner/README.md#createaffiliatepartner) - Create a partner
* [getAffiliatePartner](docs/sdks/partner/README.md#getaffiliatepartner) - Retrieve a partner
* [listAffiliatePartners](docs/sdks/partner/README.md#listaffiliatepartners) - List all partners
* [patchAffiliatePartner](docs/sdks/partner/README.md#patchaffiliatepartner) - Update a partner
* [removeAffiliatePartner](docs/sdks/partner/README.md#removeaffiliatepartner) - Remove a partner
* [updateAffiliatePartner](docs/sdks/partner/README.md#updateaffiliatepartner) - Update a partner

### [Partsale](docs/sdks/partsale/README.md)

* [createDmsPartsale](docs/sdks/partsale/README.md#createdmspartsale) - Create a partsale
* [getDmsPartsale](docs/sdks/partsale/README.md#getdmspartsale) - Retrieve a partsale
* [listDmsPartsales](docs/sdks/partsale/README.md#listdmspartsales) - List all partsales
* [patchDmsPartsale](docs/sdks/partsale/README.md#patchdmspartsale) - Update a partsale
* [updateDmsPartsale](docs/sdks/partsale/README.md#updatedmspartsale) - Update a partsale

### [Passthrough](docs/sdks/passthrough/README.md)

* [createPassthroughJson](docs/sdks/passthrough/README.md#createpassthroughjson) - Passthrough POST
* [createPassthroughRaw](docs/sdks/passthrough/README.md#createpassthroughraw) - Passthrough POST
* [listPassthroughs](docs/sdks/passthrough/README.md#listpassthroughs) - Passthrough GET
* [patchPassthroughJson](docs/sdks/passthrough/README.md#patchpassthroughjson) - Passthrough PUT
* [patchPassthroughRaw](docs/sdks/passthrough/README.md#patchpassthroughraw) - Passthrough PUT
* [removePassthrough](docs/sdks/passthrough/README.md#removepassthrough) - Passthrough DELETE
* [updatePassthroughJson](docs/sdks/passthrough/README.md#updatepassthroughjson) - Passthrough PUT
* [updatePassthroughRaw](docs/sdks/passthrough/README.md#updatepassthroughraw) - Passthrough PUT

### [Patient](docs/sdks/patient/README.md)

* [createHealthcarePatient](docs/sdks/patient/README.md#createhealthcarepatient) - Create a patient
* [getFhirPatient](docs/sdks/patient/README.md#getfhirpatient) - Read a Patient
* [getFhirPatientDollarEverything](docs/sdks/patient/README.md#getfhirpatientdollareverything) - Get patient everything
* [getHealthcarePatient](docs/sdks/patient/README.md#gethealthcarepatient) - Retrieve a patient
* [getHealthcarePatientRecord](docs/sdks/patient/README.md#gethealthcarepatientrecord) - Retrieve a patient record
* [listFhirPatients](docs/sdks/patient/README.md#listfhirpatients) - Search Patient resources
* [listHealthcarePatients](docs/sdks/patient/README.md#listhealthcarepatients) - List all patients
* [patchHealthcarePatient](docs/sdks/patient/README.md#patchhealthcarepatient) - Update a patient
* [updateHealthcarePatient](docs/sdks/patient/README.md#updatehealthcarepatient) - Update a patient

### [Paycode](docs/sdks/paycode/README.md)

* [getHrisPaycode](docs/sdks/paycode/README.md#gethrispaycode) - Retrieve a paycode
* [listHrisPaycodes](docs/sdks/paycode/README.md#listhrispaycodes) - List all paycodes

### [Payment](docs/sdks/payment/README.md)

* [createPaymentLink](docs/sdks/payment/README.md#createpaymentlink) - Create a link
* [createPaymentPayment](docs/sdks/payment/README.md#createpaymentpayment) - Create a payment
* [createPaymentSubscription](docs/sdks/payment/README.md#createpaymentsubscription) - Create a subscription
* [createPropertyPayment](docs/sdks/payment/README.md#createpropertypayment) - Create a payment
* [getPaymentLink](docs/sdks/payment/README.md#getpaymentlink) - Retrieve a link
* [getPaymentPayment](docs/sdks/payment/README.md#getpaymentpayment) - Retrieve a payment
* [getPaymentPayout](docs/sdks/payment/README.md#getpaymentpayout) - Retrieve a payout
* [getPaymentRefund](docs/sdks/payment/README.md#getpaymentrefund) - Retrieve a refund
* [getPaymentSubscription](docs/sdks/payment/README.md#getpaymentsubscription) - Retrieve a subscription
* [getPropertyPayment](docs/sdks/payment/README.md#getpropertypayment) - Retrieve a payment
* [listPaymentLinks](docs/sdks/payment/README.md#listpaymentlinks) - List all links
* [listPaymentPayments](docs/sdks/payment/README.md#listpaymentpayments) - List all payments
* [listPaymentPayouts](docs/sdks/payment/README.md#listpaymentpayouts) - List all payouts
* [listPaymentRefunds](docs/sdks/payment/README.md#listpaymentrefunds) - List all refunds
* [listPaymentSubscriptions](docs/sdks/payment/README.md#listpaymentsubscriptions) - List all subscriptions
* [listPropertyPayments](docs/sdks/payment/README.md#listpropertypayments) - List all payments
* [patchPaymentLink](docs/sdks/payment/README.md#patchpaymentlink) - Update a link
* [patchPaymentPayment](docs/sdks/payment/README.md#patchpaymentpayment) - Update a payment
* [patchPaymentSubscription](docs/sdks/payment/README.md#patchpaymentsubscription) - Update a subscription
* [patchPropertyPayment](docs/sdks/payment/README.md#patchpropertypayment) - Update a payment
* [removePaymentLink](docs/sdks/payment/README.md#removepaymentlink) - Remove a link
* [removePaymentPayment](docs/sdks/payment/README.md#removepaymentpayment) - Remove a payment
* [removePaymentSubscription](docs/sdks/payment/README.md#removepaymentsubscription) - Remove a subscription
* [removePropertyPayment](docs/sdks/payment/README.md#removepropertypayment) - Remove a payment
* [updatePaymentLink](docs/sdks/payment/README.md#updatepaymentlink) - Update a link
* [updatePaymentPayment](docs/sdks/payment/README.md#updatepaymentpayment) - Update a payment
* [updatePaymentSubscription](docs/sdks/payment/README.md#updatepaymentsubscription) - Update a subscription
* [updatePropertyPayment](docs/sdks/payment/README.md#updatepropertypayment) - Update a payment

### [Paymentterm](docs/sdks/paymentterm/README.md)

* [createAccountingPaymentterm](docs/sdks/paymentterm/README.md#createaccountingpaymentterm) - Create a paymentterm
* [getAccountingPaymentterm](docs/sdks/paymentterm/README.md#getaccountingpaymentterm) - Retrieve a paymentterm
* [listAccountingPaymentterms](docs/sdks/paymentterm/README.md#listaccountingpaymentterms) - List all paymentterms
* [patchAccountingPaymentterm](docs/sdks/paymentterm/README.md#patchaccountingpaymentterm) - Update a paymentterm
* [removeAccountingPaymentterm](docs/sdks/paymentterm/README.md#removeaccountingpaymentterm) - Remove a paymentterm
* [updateAccountingPaymentterm](docs/sdks/paymentterm/README.md#updateaccountingpaymentterm) - Update a paymentterm

### [Payout](docs/sdks/payout/README.md)

* [getPaymentPayout](docs/sdks/payout/README.md#getpaymentpayout) - Retrieve a payout
* [listPaymentPayouts](docs/sdks/payout/README.md#listpaymentpayouts) - List all payouts

### [Payroll](docs/sdks/payroll/README.md)

* [getHrisPayroll](docs/sdks/payroll/README.md#gethrispayroll) - Retrieve a payroll
* [listHrisPayrolls](docs/sdks/payroll/README.md#listhrispayrolls) - List all payrolls

### [Payslip](docs/sdks/payslip/README.md)

* [getHrisPayslip](docs/sdks/payslip/README.md#gethrispayslip) - Retrieve a payslip
* [listHrisPayslips](docs/sdks/payslip/README.md#listhrispayslips) - List all payslips

### [Performance](docs/sdks/performance/README.md)

* [createPerformanceFeedback](docs/sdks/performance/README.md#createperformancefeedback) - Create a feedback
* [createPerformanceGoal](docs/sdks/performance/README.md#createperformancegoal) - Create a goal
* [getPerformanceCycle](docs/sdks/performance/README.md#getperformancecycle) - Retrieve a cycle
* [getPerformanceFeedback](docs/sdks/performance/README.md#getperformancefeedback) - Retrieve a feedback
* [getPerformanceGoal](docs/sdks/performance/README.md#getperformancegoal) - Retrieve a goal
* [getPerformanceReview](docs/sdks/performance/README.md#getperformancereview) - Retrieve a review
* [listPerformanceCycles](docs/sdks/performance/README.md#listperformancecycles) - List all cycles
* [listPerformanceFeedbacks](docs/sdks/performance/README.md#listperformancefeedbacks) - List all feedbacks
* [listPerformanceGoals](docs/sdks/performance/README.md#listperformancegoals) - List all goals
* [listPerformanceReviews](docs/sdks/performance/README.md#listperformancereviews) - List all reviews
* [patchPerformanceGoal](docs/sdks/performance/README.md#patchperformancegoal) - Update a goal
* [removePerformanceGoal](docs/sdks/performance/README.md#removeperformancegoal) - Remove a goal
* [updatePerformanceGoal](docs/sdks/performance/README.md#updateperformancegoal) - Update a goal

### [Person](docs/sdks/person/README.md)

* [getUnifiedPerson](docs/sdks/person/README.md#getunifiedperson) - Retrieve a person by ID
* [listEnrichPeople](docs/sdks/person/README.md#listenrichpeople) - Retrieve enrichment information for a person
* [listUnifiedPeople](docs/sdks/person/README.md#listunifiedpeople) - Search for persons by email addresses
* [removeUnifiedPerson](docs/sdks/person/README.md#removeunifiedperson) - Erase email addresses from the unified persons
* [searchEnrichPeople](docs/sdks/person/README.md#searchenrichpeople) - Search for people

### [Pipeline](docs/sdks/pipeline/README.md)

* [createCrmPipeline](docs/sdks/pipeline/README.md#createcrmpipeline) - Create a pipeline
* [getCrmPipeline](docs/sdks/pipeline/README.md#getcrmpipeline) - Retrieve a pipeline
* [listCrmPipelines](docs/sdks/pipeline/README.md#listcrmpipelines) - List all pipelines
* [patchCrmPipeline](docs/sdks/pipeline/README.md#patchcrmpipeline) - Update a pipeline
* [removeCrmPipeline](docs/sdks/pipeline/README.md#removecrmpipeline) - Remove a pipeline
* [updateCrmPipeline](docs/sdks/pipeline/README.md#updatecrmpipeline) - Update a pipeline

### [Plm](docs/sdks/plm/README.md)

* [createPlmBomline](docs/sdks/plm/README.md#createplmbomline) - Create a bomline
* [createPlmChange](docs/sdks/plm/README.md#createplmchange) - Create a change
* [createPlmDocument](docs/sdks/plm/README.md#createplmdocument) - Create a document
* [createPlmPart](docs/sdks/plm/README.md#createplmpart) - Create a part
* [getPlmBomline](docs/sdks/plm/README.md#getplmbomline) - Retrieve a bomline
* [getPlmCategory](docs/sdks/plm/README.md#getplmcategory) - Retrieve a category
* [getPlmChange](docs/sdks/plm/README.md#getplmchange) - Retrieve a change
* [getPlmDocument](docs/sdks/plm/README.md#getplmdocument) - Retrieve a document
* [getPlmPart](docs/sdks/plm/README.md#getplmpart) - Retrieve a part
* [listPlmBomlines](docs/sdks/plm/README.md#listplmbomlines) - List all bomlines
* [listPlmCategories](docs/sdks/plm/README.md#listplmcategories) - List all categories
* [listPlmChanges](docs/sdks/plm/README.md#listplmchanges) - List all changes
* [listPlmDocuments](docs/sdks/plm/README.md#listplmdocuments) - List all documents
* [listPlmParts](docs/sdks/plm/README.md#listplmparts) - List all parts
* [patchPlmBomline](docs/sdks/plm/README.md#patchplmbomline) - Update a bomline
* [patchPlmChange](docs/sdks/plm/README.md#patchplmchange) - Update a change
* [patchPlmDocument](docs/sdks/plm/README.md#patchplmdocument) - Update a document
* [patchPlmPart](docs/sdks/plm/README.md#patchplmpart) - Update a part
* [removePlmBomline](docs/sdks/plm/README.md#removeplmbomline) - Remove a bomline
* [removePlmPart](docs/sdks/plm/README.md#removeplmpart) - Remove a part
* [updatePlmBomline](docs/sdks/plm/README.md#updateplmbomline) - Update a bomline
* [updatePlmChange](docs/sdks/plm/README.md#updateplmchange) - Update a change
* [updatePlmDocument](docs/sdks/plm/README.md#updateplmdocument) - Update a document
* [updatePlmPart](docs/sdks/plm/README.md#updateplmpart) - Update a part

### [Post](docs/sdks/post/README.md)

* [createSocialPost](docs/sdks/post/README.md#createsocialpost) - Create a post
* [getSocialPost](docs/sdks/post/README.md#getsocialpost) - Retrieve a post
* [listSocialPosts](docs/sdks/post/README.md#listsocialposts) - List all posts
* [patchSocialPost](docs/sdks/post/README.md#patchsocialpost) - Update a post
* [removeSocialPost](docs/sdks/post/README.md#removesocialpost) - Remove a post
* [updateSocialPost](docs/sdks/post/README.md#updatesocialpost) - Update a post

### [Practicearea](docs/sdks/practicearea/README.md)

* [createLegalPracticearea](docs/sdks/practicearea/README.md#createlegalpracticearea) - Create a practicearea
* [getLegalPracticearea](docs/sdks/practicearea/README.md#getlegalpracticearea) - Retrieve a practicearea
* [listLegalPracticeareas](docs/sdks/practicearea/README.md#listlegalpracticeareas) - List all practiceareas
* [patchLegalPracticearea](docs/sdks/practicearea/README.md#patchlegalpracticearea) - Update a practicearea
* [removeLegalPracticearea](docs/sdks/practicearea/README.md#removelegalpracticearea) - Remove a practicearea
* [updateLegalPracticearea](docs/sdks/practicearea/README.md#updatelegalpracticearea) - Update a practicearea

### [Practitioner](docs/sdks/practitioner/README.md)

* [getFhirPractitioner](docs/sdks/practitioner/README.md#getfhirpractitioner) - Read a Practitioner
* [getHealthcarePractitioner](docs/sdks/practitioner/README.md#gethealthcarepractitioner) - Retrieve a practitioner
* [listFhirPractitioners](docs/sdks/practitioner/README.md#listfhirpractitioners) - Search Practitioner resources
* [listHealthcarePractitioners](docs/sdks/practitioner/README.md#listhealthcarepractitioners) - List all practitioners

### [Printing](docs/sdks/printing/README.md)

* [createPrintingFile](docs/sdks/printing/README.md#createprintingfile) - Create a file
* [createPrintingOrder](docs/sdks/printing/README.md#createprintingorder) - Create an order
* [createPrintingQuote](docs/sdks/printing/README.md#createprintingquote) - Create a quote
* [getPrintingFile](docs/sdks/printing/README.md#getprintingfile) - Retrieve a file
* [getPrintingOrder](docs/sdks/printing/README.md#getprintingorder) - Retrieve an order
* [getPrintingProduct](docs/sdks/printing/README.md#getprintingproduct) - Retrieve a product
* [getPrintingTemplate](docs/sdks/printing/README.md#getprintingtemplate) - Retrieve a template
* [listPrintingFiles](docs/sdks/printing/README.md#listprintingfiles) - List all files
* [listPrintingOrders](docs/sdks/printing/README.md#listprintingorders) - List all orders
* [listPrintingProducts](docs/sdks/printing/README.md#listprintingproducts) - List all products
* [listPrintingTemplates](docs/sdks/printing/README.md#listprintingtemplates) - List all templates
* [patchPrintingOrder](docs/sdks/printing/README.md#patchprintingorder) - Update an order
* [removePrintingOrder](docs/sdks/printing/README.md#removeprintingorder) - Remove an order
* [updatePrintingOrder](docs/sdks/printing/README.md#updateprintingorder) - Update an order

### [Procedure](docs/sdks/procedure/README.md)

* [getFhirProcedure](docs/sdks/procedure/README.md#getfhirprocedure) - Read a Procedure
* [getHealthcareProcedure](docs/sdks/procedure/README.md#gethealthcareprocedure) - Retrieve a procedure
* [listFhirProcedures](docs/sdks/procedure/README.md#listfhirprocedures) - Search Procedure resources
* [listHealthcareProcedures](docs/sdks/procedure/README.md#listhealthcareprocedures) - List all procedures

### [Product](docs/sdks/product/README.md)

* [getPrintingProduct](docs/sdks/product/README.md#getprintingproduct) - Retrieve a product
* [listPrintingProducts](docs/sdks/product/README.md#listprintingproducts) - List all products

### [Profile](docs/sdks/profile/README.md)

* [createCdpProfile](docs/sdks/profile/README.md#createcdpprofile) - Create a profile
* [getCdpProfile](docs/sdks/profile/README.md#getcdpprofile) - Retrieve a profile
* [getSocialProfile](docs/sdks/profile/README.md#getsocialprofile) - Retrieve a profile
* [listCdpProfiles](docs/sdks/profile/README.md#listcdpprofiles) - List all profiles
* [listSocialProfiles](docs/sdks/profile/README.md#listsocialprofiles) - List all profiles
* [patchCdpProfile](docs/sdks/profile/README.md#patchcdpprofile) - Update a profile
* [removeCdpProfile](docs/sdks/profile/README.md#removecdpprofile) - Remove a profile
* [updateCdpProfile](docs/sdks/profile/README.md#updatecdpprofile) - Update a profile

### [Profitloss](docs/sdks/profitloss/README.md)

* [getAccountingProfitloss](docs/sdks/profitloss/README.md#getaccountingprofitloss) - Retrieve a profitloss
* [listAccountingProfitlosses](docs/sdks/profitloss/README.md#listaccountingprofitlosses) - List all profitlosses

### [Program](docs/sdks/program/README.md)

* [createAffiliateProgram](docs/sdks/program/README.md#createaffiliateprogram) - Create a program
* [getAffiliateProgram](docs/sdks/program/README.md#getaffiliateprogram) - Retrieve a program
* [listAffiliatePrograms](docs/sdks/program/README.md#listaffiliateprograms) - List all programs
* [patchAffiliateProgram](docs/sdks/program/README.md#patchaffiliateprogram) - Update a program
* [removeAffiliateProgram](docs/sdks/program/README.md#removeaffiliateprogram) - Remove a program
* [updateAffiliateProgram](docs/sdks/program/README.md#updateaffiliateprogram) - Update a program

### [Project](docs/sdks/project/README.md)

* [createAccountingProject](docs/sdks/project/README.md#createaccountingproject) - Create a project
* [createTaskProject](docs/sdks/project/README.md#createtaskproject) - Create a project
* [getAccountingProject](docs/sdks/project/README.md#getaccountingproject) - Retrieve a project
* [getTaskProject](docs/sdks/project/README.md#gettaskproject) - Retrieve a project
* [listAccountingProjects](docs/sdks/project/README.md#listaccountingprojects) - List all projects
* [listTaskProjects](docs/sdks/project/README.md#listtaskprojects) - List all projects
* [patchAccountingProject](docs/sdks/project/README.md#patchaccountingproject) - Update a project
* [patchTaskProject](docs/sdks/project/README.md#patchtaskproject) - Update a project
* [removeAccountingProject](docs/sdks/project/README.md#removeaccountingproject) - Remove a project
* [removeTaskProject](docs/sdks/project/README.md#removetaskproject) - Remove a project
* [updateAccountingProject](docs/sdks/project/README.md#updateaccountingproject) - Update a project
* [updateTaskProject](docs/sdks/project/README.md#updatetaskproject) - Update a project

### [Promoted](docs/sdks/promoted/README.md)

* [getAdsPromoted](docs/sdks/promoted/README.md#getadspromoted) - Retrieve a promoted
* [listAdsPromoteds](docs/sdks/promoted/README.md#listadspromoteds) - List all promoteds

### [Prompt](docs/sdks/prompt/README.md)

* [createGenaiPrompt](docs/sdks/prompt/README.md#creategenaiprompt) - Create a prompt

### [Property](docs/sdks/property/README.md)

* [createAnalyticsProperty](docs/sdks/property/README.md#createanalyticsproperty) - Create a property
* [createPropertyBuilding](docs/sdks/property/README.md#createpropertybuilding) - Create a building
* [createPropertyCharge](docs/sdks/property/README.md#createpropertycharge) - Create a charge
* [createPropertyConversation](docs/sdks/property/README.md#createpropertyconversation) - Create a conversation
* [createPropertyGuest](docs/sdks/property/README.md#createpropertyguest) - Create a guest
* [createPropertyLease](docs/sdks/property/README.md#createpropertylease) - Create a lease
* [createPropertyListing](docs/sdks/property/README.md#createpropertylisting) - Create a listing
* [createPropertyPayment](docs/sdks/property/README.md#createpropertypayment) - Create a payment
* [createPropertyProspect](docs/sdks/property/README.md#createpropertyprospect) - Create a prospect
* [createPropertyQuote](docs/sdks/property/README.md#createpropertyquote) - Create a quote
* [createPropertyReservation](docs/sdks/property/README.md#createpropertyreservation) - Create a reservation
* [createPropertyResident](docs/sdks/property/README.md#createpropertyresident) - Create a resident
* [createPropertyUnit](docs/sdks/property/README.md#createpropertyunit) - Create an unit
* [createPropertyWorkorder](docs/sdks/property/README.md#createpropertyworkorder) - Create a workorder
* [getAnalyticsProperty](docs/sdks/property/README.md#getanalyticsproperty) - Retrieve a property
* [getPropertyBuilding](docs/sdks/property/README.md#getpropertybuilding) - Retrieve a building
* [getPropertyCharge](docs/sdks/property/README.md#getpropertycharge) - Retrieve a charge
* [getPropertyConversation](docs/sdks/property/README.md#getpropertyconversation) - Retrieve a conversation
* [getPropertyGuest](docs/sdks/property/README.md#getpropertyguest) - Retrieve a guest
* [getPropertyLease](docs/sdks/property/README.md#getpropertylease) - Retrieve a lease
* [getPropertyListing](docs/sdks/property/README.md#getpropertylisting) - Retrieve a listing
* [getPropertyPayment](docs/sdks/property/README.md#getpropertypayment) - Retrieve a payment
* [getPropertyProspect](docs/sdks/property/README.md#getpropertyprospect) - Retrieve a prospect
* [getPropertyRateplan](docs/sdks/property/README.md#getpropertyrateplan) - Retrieve a rateplan
* [getPropertyReservation](docs/sdks/property/README.md#getpropertyreservation) - Retrieve a reservation
* [getPropertyResident](docs/sdks/property/README.md#getpropertyresident) - Retrieve a resident
* [getPropertyReview](docs/sdks/property/README.md#getpropertyreview) - Retrieve a review
* [getPropertyUnit](docs/sdks/property/README.md#getpropertyunit) - Retrieve an unit
* [getPropertyUnittype](docs/sdks/property/README.md#getpropertyunittype) - Retrieve an unittype
* [getPropertyWorkorder](docs/sdks/property/README.md#getpropertyworkorder) - Retrieve a workorder
* [listAnalyticsProperties](docs/sdks/property/README.md#listanalyticsproperties) - List all properties
* [listPropertyAvailabilities](docs/sdks/property/README.md#listpropertyavailabilities) - List all availabilities
* [listPropertyBuildings](docs/sdks/property/README.md#listpropertybuildings) - List all buildings
* [listPropertyCharges](docs/sdks/property/README.md#listpropertycharges) - List all charges
* [listPropertyConversations](docs/sdks/property/README.md#listpropertyconversations) - List all conversations
* [listPropertyGuests](docs/sdks/property/README.md#listpropertyguests) - List all guests
* [listPropertyLeases](docs/sdks/property/README.md#listpropertyleases) - List all leases
* [listPropertyListings](docs/sdks/property/README.md#listpropertylistings) - List all listings
* [listPropertyPayments](docs/sdks/property/README.md#listpropertypayments) - List all payments
* [listPropertyProspects](docs/sdks/property/README.md#listpropertyprospects) - List all prospects
* [listPropertyRateplans](docs/sdks/property/README.md#listpropertyrateplans) - List all rateplans
* [listPropertyReservations](docs/sdks/property/README.md#listpropertyreservations) - List all reservations
* [listPropertyResidents](docs/sdks/property/README.md#listpropertyresidents) - List all residents
* [listPropertyReviews](docs/sdks/property/README.md#listpropertyreviews) - List all reviews
* [listPropertyUnits](docs/sdks/property/README.md#listpropertyunits) - List all units
* [listPropertyUnittypes](docs/sdks/property/README.md#listpropertyunittypes) - List all unittypes
* [listPropertyWorkorders](docs/sdks/property/README.md#listpropertyworkorders) - List all workorders
* [patchAnalyticsProperty](docs/sdks/property/README.md#patchanalyticsproperty) - Update a property
* [patchPropertyBuilding](docs/sdks/property/README.md#patchpropertybuilding) - Update a building
* [patchPropertyCharge](docs/sdks/property/README.md#patchpropertycharge) - Update a charge
* [patchPropertyGuest](docs/sdks/property/README.md#patchpropertyguest) - Update a guest
* [patchPropertyLease](docs/sdks/property/README.md#patchpropertylease) - Update a lease
* [patchPropertyListing](docs/sdks/property/README.md#patchpropertylisting) - Update a listing
* [patchPropertyPayment](docs/sdks/property/README.md#patchpropertypayment) - Update a payment
* [patchPropertyProspect](docs/sdks/property/README.md#patchpropertyprospect) - Update a prospect
* [patchPropertyReservation](docs/sdks/property/README.md#patchpropertyreservation) - Update a reservation
* [patchPropertyResident](docs/sdks/property/README.md#patchpropertyresident) - Update a resident
* [patchPropertyReview](docs/sdks/property/README.md#patchpropertyreview) - Update a review
* [patchPropertyUnit](docs/sdks/property/README.md#patchpropertyunit) - Update an unit
* [patchPropertyWorkorder](docs/sdks/property/README.md#patchpropertyworkorder) - Update a workorder
* [removeAnalyticsProperty](docs/sdks/property/README.md#removeanalyticsproperty) - Remove a property
* [removePropertyBuilding](docs/sdks/property/README.md#removepropertybuilding) - Remove a building
* [removePropertyCharge](docs/sdks/property/README.md#removepropertycharge) - Remove a charge
* [removePropertyGuest](docs/sdks/property/README.md#removepropertyguest) - Remove a guest
* [removePropertyLease](docs/sdks/property/README.md#removepropertylease) - Remove a lease
* [removePropertyListing](docs/sdks/property/README.md#removepropertylisting) - Remove a listing
* [removePropertyPayment](docs/sdks/property/README.md#removepropertypayment) - Remove a payment
* [removePropertyProspect](docs/sdks/property/README.md#removepropertyprospect) - Remove a prospect
* [removePropertyReservation](docs/sdks/property/README.md#removepropertyreservation) - Remove a reservation
* [removePropertyResident](docs/sdks/property/README.md#removepropertyresident) - Remove a resident
* [removePropertyUnit](docs/sdks/property/README.md#removepropertyunit) - Remove an unit
* [removePropertyWorkorder](docs/sdks/property/README.md#removepropertyworkorder) - Remove a workorder
* [updateAnalyticsProperty](docs/sdks/property/README.md#updateanalyticsproperty) - Update a property
* [updatePropertyBuilding](docs/sdks/property/README.md#updatepropertybuilding) - Update a building
* [updatePropertyCharge](docs/sdks/property/README.md#updatepropertycharge) - Update a charge
* [updatePropertyGuest](docs/sdks/property/README.md#updatepropertyguest) - Update a guest
* [updatePropertyLease](docs/sdks/property/README.md#updatepropertylease) - Update a lease
* [updatePropertyListing](docs/sdks/property/README.md#updatepropertylisting) - Update a listing
* [updatePropertyPayment](docs/sdks/property/README.md#updatepropertypayment) - Update a payment
* [updatePropertyProspect](docs/sdks/property/README.md#updatepropertyprospect) - Update a prospect
* [updatePropertyReservation](docs/sdks/property/README.md#updatepropertyreservation) - Update a reservation
* [updatePropertyResident](docs/sdks/property/README.md#updatepropertyresident) - Update a resident
* [updatePropertyReview](docs/sdks/property/README.md#updatepropertyreview) - Update a review
* [updatePropertyUnit](docs/sdks/property/README.md#updatepropertyunit) - Update an unit
* [updatePropertyWorkorder](docs/sdks/property/README.md#updatepropertyworkorder) - Update a workorder

### [Prospect](docs/sdks/prospect/README.md)

* [createPropertyProspect](docs/sdks/prospect/README.md#createpropertyprospect) - Create a prospect
* [getPropertyProspect](docs/sdks/prospect/README.md#getpropertyprospect) - Retrieve a prospect
* [listPropertyProspects](docs/sdks/prospect/README.md#listpropertyprospects) - List all prospects
* [patchPropertyProspect](docs/sdks/prospect/README.md#patchpropertyprospect) - Update a prospect
* [removePropertyProspect](docs/sdks/prospect/README.md#removepropertyprospect) - Remove a prospect
* [updatePropertyProspect](docs/sdks/prospect/README.md#updatepropertyprospect) - Update a prospect

### [Pullrequest](docs/sdks/pullrequest/README.md)

* [createRepoPullrequest](docs/sdks/pullrequest/README.md#createrepopullrequest) - Create a pullrequest
* [getRepoPullrequest](docs/sdks/pullrequest/README.md#getrepopullrequest) - Retrieve a pullrequest
* [listRepoPullrequests](docs/sdks/pullrequest/README.md#listrepopullrequests) - List all pullrequests
* [patchRepoPullrequest](docs/sdks/pullrequest/README.md#patchrepopullrequest) - Update a pullrequest
* [removeRepoPullrequest](docs/sdks/pullrequest/README.md#removerepopullrequest) - Remove a pullrequest
* [updateRepoPullrequest](docs/sdks/pullrequest/README.md#updaterepopullrequest) - Update a pullrequest

### [Purchaseorder](docs/sdks/purchaseorder/README.md)

* [createAccountingPurchaseorder](docs/sdks/purchaseorder/README.md#createaccountingpurchaseorder) - Create a purchaseorder
* [getAccountingPurchaseorder](docs/sdks/purchaseorder/README.md#getaccountingpurchaseorder) - Retrieve a purchaseorder
* [listAccountingPurchaseorders](docs/sdks/purchaseorder/README.md#listaccountingpurchaseorders) - List all purchaseorders
* [patchAccountingPurchaseorder](docs/sdks/purchaseorder/README.md#patchaccountingpurchaseorder) - Update a purchaseorder
* [removeAccountingPurchaseorder](docs/sdks/purchaseorder/README.md#removeaccountingpurchaseorder) - Remove a purchaseorder
* [updateAccountingPurchaseorder](docs/sdks/purchaseorder/README.md#updateaccountingpurchaseorder) - Update a purchaseorder

### [Purchasereceipt](docs/sdks/purchasereceipt/README.md)

* [getAccountingPurchasereceipt](docs/sdks/purchasereceipt/README.md#getaccountingpurchasereceipt) - Retrieve a purchasereceipt
* [listAccountingPurchasereceipts](docs/sdks/purchasereceipt/README.md#listaccountingpurchasereceipts) - List all purchasereceipts

### [Qms](docs/sdks/qms/README.md)

* [createQmsAction](docs/sdks/qms/README.md#createqmsaction) - Create an action
* [createQmsAudit](docs/sdks/qms/README.md#createqmsaudit) - Create an audit
* [createQmsInspection](docs/sdks/qms/README.md#createqmsinspection) - Create an inspection
* [createQmsIssue](docs/sdks/qms/README.md#createqmsissue) - Create an issue
* [getQmsAction](docs/sdks/qms/README.md#getqmsaction) - Retrieve an action
* [getQmsAudit](docs/sdks/qms/README.md#getqmsaudit) - Retrieve an audit
* [getQmsInspection](docs/sdks/qms/README.md#getqmsinspection) - Retrieve an inspection
* [getQmsIssue](docs/sdks/qms/README.md#getqmsissue) - Retrieve an issue
* [listQmsActions](docs/sdks/qms/README.md#listqmsactions) - List all actions
* [listQmsAudits](docs/sdks/qms/README.md#listqmsaudits) - List all audits
* [listQmsInspections](docs/sdks/qms/README.md#listqmsinspections) - List all inspections
* [listQmsIssues](docs/sdks/qms/README.md#listqmsissues) - List all issues
* [patchQmsAction](docs/sdks/qms/README.md#patchqmsaction) - Update an action
* [patchQmsAudit](docs/sdks/qms/README.md#patchqmsaudit) - Update an audit
* [patchQmsInspection](docs/sdks/qms/README.md#patchqmsinspection) - Update an inspection
* [patchQmsIssue](docs/sdks/qms/README.md#patchqmsissue) - Update an issue
* [updateQmsAction](docs/sdks/qms/README.md#updateqmsaction) - Update an action
* [updateQmsAudit](docs/sdks/qms/README.md#updateqmsaudit) - Update an audit
* [updateQmsInspection](docs/sdks/qms/README.md#updateqmsinspection) - Update an inspection
* [updateQmsIssue](docs/sdks/qms/README.md#updateqmsissue) - Update an issue

### [Query](docs/sdks/query/README.md)

* [createDatastoreQuery](docs/sdks/query/README.md#createdatastorequery) - Create a query

### [Quote](docs/sdks/quote/README.md)

* [createAccountingQuote](docs/sdks/quote/README.md#createaccountingquote) - Create a quote
* [createPrintingQuote](docs/sdks/quote/README.md#createprintingquote) - Create a quote
* [createPropertyQuote](docs/sdks/quote/README.md#createpropertyquote) - Create a quote
* [getAccountingQuote](docs/sdks/quote/README.md#getaccountingquote) - Retrieve a quote
* [listAccountingQuotes](docs/sdks/quote/README.md#listaccountingquotes) - List all quotes
* [patchAccountingQuote](docs/sdks/quote/README.md#patchaccountingquote) - Update a quote
* [removeAccountingQuote](docs/sdks/quote/README.md#removeaccountingquote) - Remove a quote
* [updateAccountingQuote](docs/sdks/quote/README.md#updateaccountingquote) - Update a quote

### [Rate](docs/sdks/rate/README.md)

* [createShippingRate](docs/sdks/rate/README.md#createshippingrate) - Create a rate

### [Rateplan](docs/sdks/rateplan/README.md)

* [getPropertyRateplan](docs/sdks/rateplan/README.md#getpropertyrateplan) - Retrieve a rateplan
* [listPropertyRateplans](docs/sdks/rateplan/README.md#listpropertyrateplans) - List all rateplans

### [Record](docs/sdks/record/README.md)

* [createDatastoreRecord](docs/sdks/record/README.md#createdatastorerecord) - Create a record
* [getDatastoreRecord](docs/sdks/record/README.md#getdatastorerecord) - Retrieve a record
* [listDatastoreRecords](docs/sdks/record/README.md#listdatastorerecords) - List all records
* [patchDatastoreRecord](docs/sdks/record/README.md#patchdatastorerecord) - Update a record
* [removeDatastoreRecord](docs/sdks/record/README.md#removedatastorerecord) - Remove a record
* [updateDatastoreRecord](docs/sdks/record/README.md#updatedatastorerecord) - Update a record

### [Recording](docs/sdks/recording/README.md)

* [createUcRecording](docs/sdks/recording/README.md#createucrecording) - Create a recording
* [getCalendarRecording](docs/sdks/recording/README.md#getcalendarrecording) - Retrieve a recording
* [getUcRecording](docs/sdks/recording/README.md#getucrecording) - Retrieve a recording
* [listCalendarRecordings](docs/sdks/recording/README.md#listcalendarrecordings) - List all recordings
* [listUcRecordings](docs/sdks/recording/README.md#listucrecordings) - List all recordings
* [patchUcRecording](docs/sdks/recording/README.md#patchucrecording) - Update a recording
* [removeUcRecording](docs/sdks/recording/README.md#removeucrecording) - Remove a recording
* [updateUcRecording](docs/sdks/recording/README.md#updateucrecording) - Update a recording

### [Refund](docs/sdks/refund/README.md)

* [getPaymentRefund](docs/sdks/refund/README.md#getpaymentrefund) - Retrieve a refund
* [listPaymentRefunds](docs/sdks/refund/README.md#listpaymentrefunds) - List all refunds

### [Region](docs/sdks/region/README.md)

* [getComputeRegion](docs/sdks/region/README.md#getcomputeregion) - Retrieve a region
* [listComputeRegions](docs/sdks/region/README.md#listcomputeregions) - List all regions

### [Repairorder](docs/sdks/repairorder/README.md)

* [createDmsRepairorder](docs/sdks/repairorder/README.md#createdmsrepairorder) - Create a repairorder
* [getDmsRepairorder](docs/sdks/repairorder/README.md#getdmsrepairorder) - Retrieve a repairorder
* [listDmsRepairorders](docs/sdks/repairorder/README.md#listdmsrepairorders) - List all repairorders
* [patchDmsRepairorder](docs/sdks/repairorder/README.md#patchdmsrepairorder) - Update a repairorder
* [updateDmsRepairorder](docs/sdks/repairorder/README.md#updatedmsrepairorder) - Update a repairorder

### [Repo](docs/sdks/repo/README.md)

* [createRepoBranch](docs/sdks/repo/README.md#createrepobranch) - Create a branch
* [createRepoCommit](docs/sdks/repo/README.md#createrepocommit) - Create a commit
* [createRepoOrganization](docs/sdks/repo/README.md#createrepoorganization) - Create an organization
* [createRepoPullrequest](docs/sdks/repo/README.md#createrepopullrequest) - Create a pullrequest
* [createRepoRepository](docs/sdks/repo/README.md#createreporepository) - Create a repository
* [getRepoBranch](docs/sdks/repo/README.md#getrepobranch) - Retrieve a branch
* [getRepoCommit](docs/sdks/repo/README.md#getrepocommit) - Retrieve a commit
* [getRepoOrganization](docs/sdks/repo/README.md#getrepoorganization) - Retrieve an organization
* [getRepoPullrequest](docs/sdks/repo/README.md#getrepopullrequest) - Retrieve a pullrequest
* [getRepoRepository](docs/sdks/repo/README.md#getreporepository) - Retrieve a repository
* [listRepoBranches](docs/sdks/repo/README.md#listrepobranches) - List all branches
* [listRepoCommits](docs/sdks/repo/README.md#listrepocommits) - List all commits
* [listRepoOrganizations](docs/sdks/repo/README.md#listrepoorganizations) - List all organizations
* [listRepoPullrequests](docs/sdks/repo/README.md#listrepopullrequests) - List all pullrequests
* [listRepoRepositories](docs/sdks/repo/README.md#listreporepositories) - List all repositories
* [patchRepoBranch](docs/sdks/repo/README.md#patchrepobranch) - Update a branch
* [patchRepoCommit](docs/sdks/repo/README.md#patchrepocommit) - Update a commit
* [patchRepoOrganization](docs/sdks/repo/README.md#patchrepoorganization) - Update an organization
* [patchRepoPullrequest](docs/sdks/repo/README.md#patchrepopullrequest) - Update a pullrequest
* [patchRepoRepository](docs/sdks/repo/README.md#patchreporepository) - Update a repository
* [removeRepoBranch](docs/sdks/repo/README.md#removerepobranch) - Remove a branch
* [removeRepoCommit](docs/sdks/repo/README.md#removerepocommit) - Remove a commit
* [removeRepoOrganization](docs/sdks/repo/README.md#removerepoorganization) - Remove an organization
* [removeRepoPullrequest](docs/sdks/repo/README.md#removerepopullrequest) - Remove a pullrequest
* [removeRepoRepository](docs/sdks/repo/README.md#removereporepository) - Remove a repository
* [updateRepoBranch](docs/sdks/repo/README.md#updaterepobranch) - Update a branch
* [updateRepoCommit](docs/sdks/repo/README.md#updaterepocommit) - Update a commit
* [updateRepoOrganization](docs/sdks/repo/README.md#updaterepoorganization) - Update an organization
* [updateRepoPullrequest](docs/sdks/repo/README.md#updaterepopullrequest) - Update a pullrequest
* [updateRepoRepository](docs/sdks/repo/README.md#updatereporepository) - Update a repository

### [Report](docs/sdks/report/README.md)

* [getHealthcareReport](docs/sdks/report/README.md#gethealthcarereport) - Retrieve a report
* [listAdsReports](docs/sdks/report/README.md#listadsreports) - List all reports
* [listAffiliateReports](docs/sdks/report/README.md#listaffiliatereports) - List all reports
* [listAnalyticsReports](docs/sdks/report/README.md#listanalyticsreports) - List all reports
* [listHealthcareReports](docs/sdks/report/README.md#listhealthcarereports) - List all reports
* [listMartechReports](docs/sdks/report/README.md#listmartechreports) - List all reports

### [Repository](docs/sdks/repository/README.md)

* [createRepoRepository](docs/sdks/repository/README.md#createreporepository) - Create a repository
* [getRepoRepository](docs/sdks/repository/README.md#getreporepository) - Retrieve a repository
* [listRepoRepositories](docs/sdks/repository/README.md#listreporepositories) - List all repositories
* [patchRepoRepository](docs/sdks/repository/README.md#patchreporepository) - Update a repository
* [removeRepoRepository](docs/sdks/repository/README.md#removereporepository) - Remove a repository
* [updateRepoRepository](docs/sdks/repository/README.md#updatereporepository) - Update a repository

### [Request](docs/sdks/request/README.md)

* [createVerificationRequest](docs/sdks/request/README.md#createverificationrequest) - Create a request
* [getVerificationRequest](docs/sdks/request/README.md#getverificationrequest) - Retrieve a request
* [listVerificationRequests](docs/sdks/request/README.md#listverificationrequests) - List all requests
* [patchVerificationRequest](docs/sdks/request/README.md#patchverificationrequest) - Update a request
* [removeVerificationRequest](docs/sdks/request/README.md#removeverificationrequest) - Remove a request
* [updateVerificationRequest](docs/sdks/request/README.md#updateverificationrequest) - Update a request

### [Reservation](docs/sdks/reservation/README.md)

* [createCommerceReservation](docs/sdks/reservation/README.md#createcommercereservation) - Create a reservation
* [createPropertyReservation](docs/sdks/reservation/README.md#createpropertyreservation) - Create a reservation
* [getCommerceReservation](docs/sdks/reservation/README.md#getcommercereservation) - Retrieve a reservation
* [getPropertyReservation](docs/sdks/reservation/README.md#getpropertyreservation) - Retrieve a reservation
* [listCommerceReservations](docs/sdks/reservation/README.md#listcommercereservations) - List all reservations
* [listPropertyReservations](docs/sdks/reservation/README.md#listpropertyreservations) - List all reservations
* [patchCommerceReservation](docs/sdks/reservation/README.md#patchcommercereservation) - Update a reservation
* [patchPropertyReservation](docs/sdks/reservation/README.md#patchpropertyreservation) - Update a reservation
* [removeCommerceReservation](docs/sdks/reservation/README.md#removecommercereservation) - Remove a reservation
* [removePropertyReservation](docs/sdks/reservation/README.md#removepropertyreservation) - Remove a reservation
* [updateCommerceReservation](docs/sdks/reservation/README.md#updatecommercereservation) - Update a reservation
* [updatePropertyReservation](docs/sdks/reservation/README.md#updatepropertyreservation) - Update a reservation

### [Resident](docs/sdks/resident/README.md)

* [createPropertyResident](docs/sdks/resident/README.md#createpropertyresident) - Create a resident
* [getPropertyResident](docs/sdks/resident/README.md#getpropertyresident) - Retrieve a resident
* [listPropertyResidents](docs/sdks/resident/README.md#listpropertyresidents) - List all residents
* [patchPropertyResident](docs/sdks/resident/README.md#patchpropertyresident) - Update a resident
* [removePropertyResident](docs/sdks/resident/README.md#removepropertyresident) - Remove a resident
* [updatePropertyResident](docs/sdks/resident/README.md#updatepropertyresident) - Update a resident

### [Return](docs/sdks/return/README.md)

* [getCommerceReturn](docs/sdks/return/README.md#getcommercereturn) - Retrieve a return
* [listCommerceReturns](docs/sdks/return/README.md#listcommercereturns) - List all returns

### [Review](docs/sdks/review/README.md)

* [createCommerceReview](docs/sdks/review/README.md#createcommercereview) - Create a review
* [getCommerceReview](docs/sdks/review/README.md#getcommercereview) - Retrieve a review
* [getPerformanceReview](docs/sdks/review/README.md#getperformancereview) - Retrieve a review
* [getPropertyReview](docs/sdks/review/README.md#getpropertyreview) - Retrieve a review
* [getSocialReview](docs/sdks/review/README.md#getsocialreview) - Retrieve a review
* [listCommerceReviews](docs/sdks/review/README.md#listcommercereviews) - List all reviews
* [listPerformanceReviews](docs/sdks/review/README.md#listperformancereviews) - List all reviews
* [listPropertyReviews](docs/sdks/review/README.md#listpropertyreviews) - List all reviews
* [listSocialReviews](docs/sdks/review/README.md#listsocialreviews) - List all reviews
* [patchCommerceReview](docs/sdks/review/README.md#patchcommercereview) - Update a review
* [patchPropertyReview](docs/sdks/review/README.md#patchpropertyreview) - Update a review
* [patchSocialReview](docs/sdks/review/README.md#patchsocialreview) - Update a review
* [removeCommerceReview](docs/sdks/review/README.md#removecommercereview) - Remove a review
* [updateCommerceReview](docs/sdks/review/README.md#updatecommercereview) - Update a review
* [updatePropertyReview](docs/sdks/review/README.md#updatepropertyreview) - Update a review
* [updateSocialReview](docs/sdks/review/README.md#updatesocialreview) - Update a review

### [Room](docs/sdks/room/README.md)

* [getCalendarRoom](docs/sdks/room/README.md#getcalendarroom) - Retrieve a room
* [listCalendarRooms](docs/sdks/room/README.md#listcalendarrooms) - List all rooms

### [Saleschannel](docs/sdks/saleschannel/README.md)

* [createCommerceSaleschannel](docs/sdks/saleschannel/README.md#createcommercesaleschannel) - Create a saleschannel
* [getCommerceSaleschannel](docs/sdks/saleschannel/README.md#getcommercesaleschannel) - Retrieve a saleschannel
* [listCommerceSaleschannels](docs/sdks/saleschannel/README.md#listcommercesaleschannels) - List all saleschannels
* [patchCommerceSaleschannel](docs/sdks/saleschannel/README.md#patchcommercesaleschannel) - Update a saleschannel
* [removeCommerceSaleschannel](docs/sdks/saleschannel/README.md#removecommercesaleschannel) - Remove a saleschannel
* [updateCommerceSaleschannel](docs/sdks/saleschannel/README.md#updatecommercesaleschannel) - Update a saleschannel

### [Salesorder](docs/sdks/salesorder/README.md)

* [createAccountingSalesorder](docs/sdks/salesorder/README.md#createaccountingsalesorder) - Create a salesorder
* [getAccountingSalesorder](docs/sdks/salesorder/README.md#getaccountingsalesorder) - Retrieve a salesorder
* [listAccountingSalesorders](docs/sdks/salesorder/README.md#listaccountingsalesorders) - List all salesorders
* [patchAccountingSalesorder](docs/sdks/salesorder/README.md#patchaccountingsalesorder) - Update a salesorder
* [removeAccountingSalesorder](docs/sdks/salesorder/README.md#removeaccountingsalesorder) - Remove a salesorder
* [updateAccountingSalesorder](docs/sdks/salesorder/README.md#updateaccountingsalesorder) - Update a salesorder

### [Salesreceipt](docs/sdks/salesreceipt/README.md)

* [getAccountingSalesreceipt](docs/sdks/salesreceipt/README.md#getaccountingsalesreceipt) - Retrieve a salesreceipt
* [listAccountingSalesreceipts](docs/sdks/salesreceipt/README.md#listaccountingsalesreceipts) - List all salesreceipts

### [Saml](docs/sdks/saml/README.md)

* [getUnifiedIntegrationSaml](docs/sdks/saml/README.md#getunifiedintegrationsaml) - Sign in a user via SAML

### [Scim](docs/sdks/scim/README.md)

* [createScimGroups](docs/sdks/scim/README.md#createscimgroups) - Create group
* [createScimUsers](docs/sdks/scim/README.md#createscimusers) - Create user
* [getScimGroups](docs/sdks/scim/README.md#getscimgroups) - Get group
* [getScimUsers](docs/sdks/scim/README.md#getscimusers) - Get user
* [listScimGroups](docs/sdks/scim/README.md#listscimgroups) - List groups
* [listScimUsers](docs/sdks/scim/README.md#listscimusers) - List users
* [patchScimGroups](docs/sdks/scim/README.md#patchscimgroups) - Update group
* [patchScimUsers](docs/sdks/scim/README.md#patchscimusers) - Update user
* [removeScimGroups](docs/sdks/scim/README.md#removescimgroups) - Delete group
* [removeScimUsers](docs/sdks/scim/README.md#removescimusers) - Delete user
* [updateScimGroups](docs/sdks/scim/README.md#updatescimgroups) - Update group
* [updateScimUsers](docs/sdks/scim/README.md#updatescimusers) - Update user

### [Scorecard](docs/sdks/scorecard/README.md)

* [createAtsScorecard](docs/sdks/scorecard/README.md#createatsscorecard) - Create a scorecard
* [getAtsScorecard](docs/sdks/scorecard/README.md#getatsscorecard) - Retrieve a scorecard
* [getUcScorecard](docs/sdks/scorecard/README.md#getucscorecard) - Retrieve a scorecard
* [listAtsScorecards](docs/sdks/scorecard/README.md#listatsscorecards) - List all scorecards
* [listUcScorecards](docs/sdks/scorecard/README.md#listucscorecards) - List all scorecards
* [patchAtsScorecard](docs/sdks/scorecard/README.md#patchatsscorecard) - Update a scorecard
* [removeAtsScorecard](docs/sdks/scorecard/README.md#removeatsscorecard) - Remove a scorecard
* [updateAtsScorecard](docs/sdks/scorecard/README.md#updateatsscorecard) - Update a scorecard

### [Scorecardtemplate](docs/sdks/scorecardtemplate/README.md)

* [getUcScorecardtemplate](docs/sdks/scorecardtemplate/README.md#getucscorecardtemplate) - Retrieve a scorecardtemplate
* [listUcScorecardtemplates](docs/sdks/scorecardtemplate/README.md#listucscorecardtemplates) - List all scorecardtemplates

### [Secretsmanager](docs/sdks/secretsmanager/README.md)

* [createUnifiedSecretsmanager](docs/sdks/secretsmanager/README.md#createunifiedsecretsmanager) - Create secrets manager
* [getUnifiedSecretsmanager](docs/sdks/secretsmanager/README.md#getunifiedsecretsmanager) - Retrieve secrets manager
* [listUnifiedSecretsmanagerInstructions](docs/sdks/secretsmanager/README.md#listunifiedsecretsmanagerinstructions) - List secrets manager setup instructions
* [listUnifiedSecretsmanagerSecrets](docs/sdks/secretsmanager/README.md#listunifiedsecretsmanagersecrets) - List secrets in a secrets manager
* [listUnifiedSecretsmanagers](docs/sdks/secretsmanager/README.md#listunifiedsecretsmanagers) - List secrets managers
* [patchUnifiedSecretsmanager](docs/sdks/secretsmanager/README.md#patchunifiedsecretsmanager) - Update secrets manager
* [removeUnifiedSecretsmanager](docs/sdks/secretsmanager/README.md#removeunifiedsecretsmanager) - Remove secrets manager
* [updateUnifiedSecretsmanager](docs/sdks/secretsmanager/README.md#updateunifiedsecretsmanager) - Update secrets manager

### [Segment](docs/sdks/segment/README.md)

* [createCdpSegment](docs/sdks/segment/README.md#createcdpsegment) - Create a segment
* [getCdpSegment](docs/sdks/segment/README.md#getcdpsegment) - Retrieve a segment
* [listCdpSegments](docs/sdks/segment/README.md#listcdpsegments) - List all segments
* [patchCdpSegment](docs/sdks/segment/README.md#patchcdpsegment) - Update a segment
* [removeCdpSegment](docs/sdks/segment/README.md#removecdpsegment) - Remove a segment
* [updateCdpSegment](docs/sdks/segment/README.md#updatecdpsegment) - Update a segment

### [Service](docs/sdks/service/README.md)

* [createComputeService](docs/sdks/service/README.md#createcomputeservice) - Create a service
* [getComputeService](docs/sdks/service/README.md#getcomputeservice) - Retrieve a service
* [listComputeServices](docs/sdks/service/README.md#listcomputeservices) - List all services
* [patchComputeService](docs/sdks/service/README.md#patchcomputeservice) - Update a service
* [removeComputeService](docs/sdks/service/README.md#removecomputeservice) - Remove a service
* [updateComputeService](docs/sdks/service/README.md#updatecomputeservice) - Update a service

### [Session](docs/sdks/session/README.md)

* [getAnalyticsSession](docs/sdks/session/README.md#getanalyticssession) - Retrieve a session
* [listAnalyticsSessions](docs/sdks/session/README.md#listanalyticssessions) - List all sessions

### [Shipment](docs/sdks/shipment/README.md)

* [createShippingShipment](docs/sdks/shipment/README.md#createshippingshipment) - Create a shipment
* [getShippingShipment](docs/sdks/shipment/README.md#getshippingshipment) - Retrieve a shipment
* [listShippingShipments](docs/sdks/shipment/README.md#listshippingshipments) - List all shipments
* [patchShippingShipment](docs/sdks/shipment/README.md#patchshippingshipment) - Update a shipment
* [removeShippingShipment](docs/sdks/shipment/README.md#removeshippingshipment) - Remove a shipment
* [updateShippingShipment](docs/sdks/shipment/README.md#updateshippingshipment) - Update a shipment

### [Shipping](docs/sdks/shipping/README.md)

* [createShippingLabel](docs/sdks/shipping/README.md#createshippinglabel) - Create a label
* [createShippingRate](docs/sdks/shipping/README.md#createshippingrate) - Create a rate
* [createShippingShipment](docs/sdks/shipping/README.md#createshippingshipment) - Create a shipment
* [getShippingCarrier](docs/sdks/shipping/README.md#getshippingcarrier) - Retrieve a carrier
* [getShippingLabel](docs/sdks/shipping/README.md#getshippinglabel) - Retrieve a label
* [getShippingShipment](docs/sdks/shipping/README.md#getshippingshipment) - Retrieve a shipment
* [getShippingTracking](docs/sdks/shipping/README.md#getshippingtracking) - Retrieve a tracking
* [listShippingCarriers](docs/sdks/shipping/README.md#listshippingcarriers) - List all carriers
* [listShippingLabels](docs/sdks/shipping/README.md#listshippinglabels) - List all labels
* [listShippingShipments](docs/sdks/shipping/README.md#listshippingshipments) - List all shipments
* [listShippingTrackings](docs/sdks/shipping/README.md#listshippingtrackings) - List all trackings
* [patchShippingLabel](docs/sdks/shipping/README.md#patchshippinglabel) - Update a label
* [patchShippingShipment](docs/sdks/shipping/README.md#patchshippingshipment) - Update a shipment
* [removeShippingLabel](docs/sdks/shipping/README.md#removeshippinglabel) - Remove a label
* [removeShippingShipment](docs/sdks/shipping/README.md#removeshippingshipment) - Remove a shipment
* [updateShippingLabel](docs/sdks/shipping/README.md#updateshippinglabel) - Update a label
* [updateShippingShipment](docs/sdks/shipping/README.md#updateshippingshipment) - Update a shipment

### [Signatory](docs/sdks/signatory/README.md)

* [createSigningSignatory](docs/sdks/signatory/README.md#createsigningsignatory) - Create a signatory
* [getSigningSignatory](docs/sdks/signatory/README.md#getsigningsignatory) - Retrieve a signatory
* [listSigningSignatories](docs/sdks/signatory/README.md#listsigningsignatories) - List all signatories
* [patchSigningSignatory](docs/sdks/signatory/README.md#patchsigningsignatory) - Update a signatory
* [removeSigningSignatory](docs/sdks/signatory/README.md#removesigningsignatory) - Remove a signatory
* [updateSigningSignatory](docs/sdks/signatory/README.md#updatesigningsignatory) - Update a signatory

### [Signing](docs/sdks/signing/README.md)

* [createSigningDocument](docs/sdks/signing/README.md#createsigningdocument) - Create a document
* [createSigningSignatory](docs/sdks/signing/README.md#createsigningsignatory) - Create a signatory
* [getSigningDocument](docs/sdks/signing/README.md#getsigningdocument) - Retrieve a document
* [getSigningSignatory](docs/sdks/signing/README.md#getsigningsignatory) - Retrieve a signatory
* [getSigningTemplate](docs/sdks/signing/README.md#getsigningtemplate) - Retrieve a template
* [listSigningDocuments](docs/sdks/signing/README.md#listsigningdocuments) - List all documents
* [listSigningSignatories](docs/sdks/signing/README.md#listsigningsignatories) - List all signatories
* [listSigningTemplates](docs/sdks/signing/README.md#listsigningtemplates) - List all templates
* [patchSigningDocument](docs/sdks/signing/README.md#patchsigningdocument) - Update a document
* [patchSigningSignatory](docs/sdks/signing/README.md#patchsigningsignatory) - Update a signatory
* [removeSigningDocument](docs/sdks/signing/README.md#removesigningdocument) - Remove a document
* [removeSigningSignatory](docs/sdks/signing/README.md#removesigningsignatory) - Remove a signatory
* [updateSigningDocument](docs/sdks/signing/README.md#updatesigningdocument) - Update a document
* [updateSigningSignatory](docs/sdks/signing/README.md#updatesigningsignatory) - Update a signatory

### [Skill](docs/sdks/skill/README.md)

* [getGenaiSkill](docs/sdks/skill/README.md#getgenaiskill) - Retrieve a skill
* [listGenaiSkills](docs/sdks/skill/README.md#listgenaiskills) - List all skills
* [removeGenaiSkill](docs/sdks/skill/README.md#removegenaiskill) - Remove a skill

### [Slot](docs/sdks/slot/README.md)

* [getHealthcareSlot](docs/sdks/slot/README.md#gethealthcareslot) - Retrieve a slot
* [listHealthcareSlots](docs/sdks/slot/README.md#listhealthcareslots) - List all slots

### [Snapshot](docs/sdks/snapshot/README.md)

* [createComputeSnapshot](docs/sdks/snapshot/README.md#createcomputesnapshot) - Create a snapshot
* [getComputeSnapshot](docs/sdks/snapshot/README.md#getcomputesnapshot) - Retrieve a snapshot
* [listComputeSnapshots](docs/sdks/snapshot/README.md#listcomputesnapshots) - List all snapshots
* [patchComputeSnapshot](docs/sdks/snapshot/README.md#patchcomputesnapshot) - Update a snapshot
* [removeComputeSnapshot](docs/sdks/snapshot/README.md#removecomputesnapshot) - Remove a snapshot
* [updateComputeSnapshot](docs/sdks/snapshot/README.md#updatecomputesnapshot) - Update a snapshot

### [Social](docs/sdks/social/README.md)

* [createSocialComment](docs/sdks/social/README.md#createsocialcomment) - Create a comment
* [createSocialPost](docs/sdks/social/README.md#createsocialpost) - Create a post
* [getSocialComment](docs/sdks/social/README.md#getsocialcomment) - Retrieve a comment
* [getSocialInsight](docs/sdks/social/README.md#getsocialinsight) - Retrieve an insight
* [getSocialPost](docs/sdks/social/README.md#getsocialpost) - Retrieve a post
* [getSocialProfile](docs/sdks/social/README.md#getsocialprofile) - Retrieve a profile
* [getSocialReview](docs/sdks/social/README.md#getsocialreview) - Retrieve a review
* [listSocialComments](docs/sdks/social/README.md#listsocialcomments) - List all comments
* [listSocialInsights](docs/sdks/social/README.md#listsocialinsights) - List all insights
* [listSocialPosts](docs/sdks/social/README.md#listsocialposts) - List all posts
* [listSocialProfiles](docs/sdks/social/README.md#listsocialprofiles) - List all profiles
* [listSocialReviews](docs/sdks/social/README.md#listsocialreviews) - List all reviews
* [patchSocialComment](docs/sdks/social/README.md#patchsocialcomment) - Update a comment
* [patchSocialPost](docs/sdks/social/README.md#patchsocialpost) - Update a post
* [patchSocialReview](docs/sdks/social/README.md#patchsocialreview) - Update a review
* [removeSocialComment](docs/sdks/social/README.md#removesocialcomment) - Remove a comment
* [removeSocialPost](docs/sdks/social/README.md#removesocialpost) - Remove a post
* [updateSocialComment](docs/sdks/social/README.md#updatesocialcomment) - Update a comment
* [updateSocialPost](docs/sdks/social/README.md#updatesocialpost) - Update a post
* [updateSocialReview](docs/sdks/social/README.md#updatesocialreview) - Update a review

### [Source](docs/sdks/source/README.md)

* [createCdpSource](docs/sdks/source/README.md#createcdpsource) - Create a source
* [getCdpSource](docs/sdks/source/README.md#getcdpsource) - Retrieve a source
* [listCdpSources](docs/sdks/source/README.md#listcdpsources) - List all sources
* [patchCdpSource](docs/sdks/source/README.md#patchcdpsource) - Update a source
* [removeCdpSource](docs/sdks/source/README.md#removecdpsource) - Remove a source
* [updateCdpSource](docs/sdks/source/README.md#updatecdpsource) - Update a source

### [Space](docs/sdks/space/README.md)

* [createKmsSpace](docs/sdks/space/README.md#createkmsspace) - Create a space
* [getKmsSpace](docs/sdks/space/README.md#getkmsspace) - Retrieve a space
* [listKmsSpaces](docs/sdks/space/README.md#listkmsspaces) - List all spaces
* [patchKmsSpace](docs/sdks/space/README.md#patchkmsspace) - Update a space
* [removeKmsSpace](docs/sdks/space/README.md#removekmsspace) - Remove a space
* [updateKmsSpace](docs/sdks/space/README.md#updatekmsspace) - Update a space

### [Storage](docs/sdks/storage/README.md)

* [createStorageFile](docs/sdks/storage/README.md#createstoragefile) - Create a file
* [getStorageFile](docs/sdks/storage/README.md#getstoragefile) - Retrieve a file
* [listStorageFiles](docs/sdks/storage/README.md#liststoragefiles) - List all files
* [patchStorageFile](docs/sdks/storage/README.md#patchstoragefile) - Update a file
* [removeStorageFile](docs/sdks/storage/README.md#removestoragefile) - Remove a file
* [updateStorageFile](docs/sdks/storage/README.md#updatestoragefile) - Update a file

### [Student](docs/sdks/student/README.md)

* [createLmsStudent](docs/sdks/student/README.md#createlmsstudent) - Create a student
* [getLmsStudent](docs/sdks/student/README.md#getlmsstudent) - Retrieve a student
* [listLmsStudents](docs/sdks/student/README.md#listlmsstudents) - List all students
* [patchLmsStudent](docs/sdks/student/README.md#patchlmsstudent) - Update a student
* [removeLmsStudent](docs/sdks/student/README.md#removelmsstudent) - Remove a student
* [updateLmsStudent](docs/sdks/student/README.md#updatelmsstudent) - Update a student

### [Submission](docs/sdks/submission/README.md)

* [getFormsSubmission](docs/sdks/submission/README.md#getformssubmission) - Retrieve a submission
* [listFormsSubmissions](docs/sdks/submission/README.md#listformssubmissions) - List all submissions

### [Subscription](docs/sdks/subscription/README.md)

* [createPaymentSubscription](docs/sdks/subscription/README.md#createpaymentsubscription) - Create a subscription
* [getPaymentSubscription](docs/sdks/subscription/README.md#getpaymentsubscription) - Retrieve a subscription
* [listPaymentSubscriptions](docs/sdks/subscription/README.md#listpaymentsubscriptions) - List all subscriptions
* [patchPaymentSubscription](docs/sdks/subscription/README.md#patchpaymentsubscription) - Update a subscription
* [removePaymentSubscription](docs/sdks/subscription/README.md#removepaymentsubscription) - Remove a subscription
* [updatePaymentSubscription](docs/sdks/subscription/README.md#updatepaymentsubscription) - Update a subscription

### [Table](docs/sdks/table/README.md)

* [createDatastoreTable](docs/sdks/table/README.md#createdatastoretable) - Create a table
* [getCommerceTable](docs/sdks/table/README.md#getcommercetable) - Retrieve a table
* [getDatastoreTable](docs/sdks/table/README.md#getdatastoretable) - Retrieve a table
* [listCommerceTables](docs/sdks/table/README.md#listcommercetables) - List all tables
* [listDatastoreTables](docs/sdks/table/README.md#listdatastoretables) - List all tables
* [patchDatastoreTable](docs/sdks/table/README.md#patchdatastoretable) - Update a table
* [removeDatastoreTable](docs/sdks/table/README.md#removedatastoretable) - Remove a table
* [updateDatastoreTable](docs/sdks/table/README.md#updatedatastoretable) - Update a table

### [Target](docs/sdks/target/README.md)

* [getAdsTarget](docs/sdks/target/README.md#getadstarget) - Retrieve a target
* [listAdsTargets](docs/sdks/target/README.md#listadstargets) - List all targets

### [Task](docs/sdks/task/README.md)

* [createGenaiTask](docs/sdks/task/README.md#creategenaitask) - Create a task
* [createTaskComment](docs/sdks/task/README.md#createtaskcomment) - Create a comment
* [createTaskProject](docs/sdks/task/README.md#createtaskproject) - Create a project
* [createTaskTask](docs/sdks/task/README.md#createtasktask) - Create a task
* [getGenaiTask](docs/sdks/task/README.md#getgenaitask) - Retrieve a task
* [getTaskChange](docs/sdks/task/README.md#gettaskchange) - Retrieve a change
* [getTaskComment](docs/sdks/task/README.md#gettaskcomment) - Retrieve a comment
* [getTaskProject](docs/sdks/task/README.md#gettaskproject) - Retrieve a project
* [getTaskTask](docs/sdks/task/README.md#gettasktask) - Retrieve a task
* [listGenaiTasks](docs/sdks/task/README.md#listgenaitasks) - List all tasks
* [listTaskChanges](docs/sdks/task/README.md#listtaskchanges) - List all changes
* [listTaskComments](docs/sdks/task/README.md#listtaskcomments) - List all comments
* [listTaskProjects](docs/sdks/task/README.md#listtaskprojects) - List all projects
* [listTaskTasks](docs/sdks/task/README.md#listtasktasks) - List all tasks
* [patchGenaiTask](docs/sdks/task/README.md#patchgenaitask) - Update a task
* [patchTaskComment](docs/sdks/task/README.md#patchtaskcomment) - Update a comment
* [patchTaskProject](docs/sdks/task/README.md#patchtaskproject) - Update a project
* [patchTaskTask](docs/sdks/task/README.md#patchtasktask) - Update a task
* [removeGenaiTask](docs/sdks/task/README.md#removegenaitask) - Remove a task
* [removeTaskComment](docs/sdks/task/README.md#removetaskcomment) - Remove a comment
* [removeTaskProject](docs/sdks/task/README.md#removetaskproject) - Remove a project
* [removeTaskTask](docs/sdks/task/README.md#removetasktask) - Remove a task
* [updateGenaiTask](docs/sdks/task/README.md#updategenaitask) - Update a task
* [updateTaskComment](docs/sdks/task/README.md#updatetaskcomment) - Update a comment
* [updateTaskProject](docs/sdks/task/README.md#updatetaskproject) - Update a project
* [updateTaskTask](docs/sdks/task/README.md#updatetasktask) - Update a task

### [Taxonomy](docs/sdks/taxonomy/README.md)

* [createHrisTaxonomy](docs/sdks/taxonomy/README.md#createhristaxonomy) - Create a taxonomy
* [getHrisTaxonomy](docs/sdks/taxonomy/README.md#gethristaxonomy) - Retrieve a taxonomy
* [listCrmTaxonomies](docs/sdks/taxonomy/README.md#listcrmtaxonomies) - List all taxonomies
* [listHrisTaxonomies](docs/sdks/taxonomy/README.md#listhristaxonomies) - List all taxonomies
* [patchHrisTaxonomy](docs/sdks/taxonomy/README.md#patchhristaxonomy) - Update a taxonomy
* [removeHrisTaxonomy](docs/sdks/taxonomy/README.md#removehristaxonomy) - Remove a taxonomy
* [updateHrisTaxonomy](docs/sdks/taxonomy/README.md#updatehristaxonomy) - Update a taxonomy

### [Taxrate](docs/sdks/taxrate/README.md)

* [createAccountingTaxrate](docs/sdks/taxrate/README.md#createaccountingtaxrate) - Create a taxrate
* [getAccountingTaxrate](docs/sdks/taxrate/README.md#getaccountingtaxrate) - Retrieve a taxrate
* [listAccountingTaxrates](docs/sdks/taxrate/README.md#listaccountingtaxrates) - List all taxrates
* [patchAccountingTaxrate](docs/sdks/taxrate/README.md#patchaccountingtaxrate) - Update a taxrate
* [removeAccountingTaxrate](docs/sdks/taxrate/README.md#removeaccountingtaxrate) - Remove a taxrate
* [updateAccountingTaxrate](docs/sdks/taxrate/README.md#updateaccountingtaxrate) - Update a taxrate

### [Taxwithholding](docs/sdks/taxwithholding/README.md)

* [createHrisTaxwithholding](docs/sdks/taxwithholding/README.md#createhristaxwithholding) - Create a taxwithholding
* [getHrisTaxwithholding](docs/sdks/taxwithholding/README.md#gethristaxwithholding) - Retrieve a taxwithholding
* [listHrisTaxwithholdings](docs/sdks/taxwithholding/README.md#listhristaxwithholdings) - List all taxwithholdings
* [patchHrisTaxwithholding](docs/sdks/taxwithholding/README.md#patchhristaxwithholding) - Update a taxwithholding
* [removeHrisTaxwithholding](docs/sdks/taxwithholding/README.md#removehristaxwithholding) - Remove a taxwithholding
* [updateHrisTaxwithholding](docs/sdks/taxwithholding/README.md#updatehristaxwithholding) - Update a taxwithholding

### [Template](docs/sdks/template/README.md)

* [createComputeTemplate](docs/sdks/template/README.md#createcomputetemplate) - Create a template
* [getComputeTemplate](docs/sdks/template/README.md#getcomputetemplate) - Retrieve a template
* [getPrintingTemplate](docs/sdks/template/README.md#getprintingtemplate) - Retrieve a template
* [getSigningTemplate](docs/sdks/template/README.md#getsigningtemplate) - Retrieve a template
* [listComputeTemplates](docs/sdks/template/README.md#listcomputetemplates) - List all templates
* [listPrintingTemplates](docs/sdks/template/README.md#listprintingtemplates) - List all templates
* [listSigningTemplates](docs/sdks/template/README.md#listsigningtemplates) - List all templates
* [patchComputeTemplate](docs/sdks/template/README.md#patchcomputetemplate) - Update a template
* [removeComputeTemplate](docs/sdks/template/README.md#removecomputetemplate) - Remove a template
* [updateComputeTemplate](docs/sdks/template/README.md#updatecomputetemplate) - Update a template

### [Ticket](docs/sdks/ticket/README.md)

* [createTicketingTicket](docs/sdks/ticket/README.md#createticketingticket) - Create a ticket
* [getTicketingTicket](docs/sdks/ticket/README.md#getticketingticket) - Retrieve a ticket
* [listTicketingTickets](docs/sdks/ticket/README.md#listticketingtickets) - List all tickets
* [patchTicketingTicket](docs/sdks/ticket/README.md#patchticketingticket) - Update a ticket
* [removeTicketingTicket](docs/sdks/ticket/README.md#removeticketingticket) - Remove a ticket
* [updateTicketingTicket](docs/sdks/ticket/README.md#updateticketingticket) - Update a ticket

### [Ticketing](docs/sdks/ticketing/README.md)

* [createTicketingCategory](docs/sdks/ticketing/README.md#createticketingcategory) - Create a category
* [createTicketingCustomer](docs/sdks/ticketing/README.md#createticketingcustomer) - Create a customer
* [createTicketingNote](docs/sdks/ticketing/README.md#createticketingnote) - Create a note
* [createTicketingTicket](docs/sdks/ticketing/README.md#createticketingticket) - Create a ticket
* [getTicketingCategory](docs/sdks/ticketing/README.md#getticketingcategory) - Retrieve a category
* [getTicketingCustomer](docs/sdks/ticketing/README.md#getticketingcustomer) - Retrieve a customer
* [getTicketingNote](docs/sdks/ticketing/README.md#getticketingnote) - Retrieve a note
* [getTicketingTicket](docs/sdks/ticketing/README.md#getticketingticket) - Retrieve a ticket
* [listTicketingCategories](docs/sdks/ticketing/README.md#listticketingcategories) - List all categories
* [listTicketingCustomers](docs/sdks/ticketing/README.md#listticketingcustomers) - List all customers
* [listTicketingNotes](docs/sdks/ticketing/README.md#listticketingnotes) - List all notes
* [listTicketingTickets](docs/sdks/ticketing/README.md#listticketingtickets) - List all tickets
* [patchTicketingCategory](docs/sdks/ticketing/README.md#patchticketingcategory) - Update a category
* [patchTicketingCustomer](docs/sdks/ticketing/README.md#patchticketingcustomer) - Update a customer
* [patchTicketingNote](docs/sdks/ticketing/README.md#patchticketingnote) - Update a note
* [patchTicketingTicket](docs/sdks/ticketing/README.md#patchticketingticket) - Update a ticket
* [removeTicketingCategory](docs/sdks/ticketing/README.md#removeticketingcategory) - Remove a category
* [removeTicketingCustomer](docs/sdks/ticketing/README.md#removeticketingcustomer) - Remove a customer
* [removeTicketingNote](docs/sdks/ticketing/README.md#removeticketingnote) - Remove a note
* [removeTicketingTicket](docs/sdks/ticketing/README.md#removeticketingticket) - Remove a ticket
* [updateTicketingCategory](docs/sdks/ticketing/README.md#updateticketingcategory) - Update a category
* [updateTicketingCustomer](docs/sdks/ticketing/README.md#updateticketingcustomer) - Update a customer
* [updateTicketingNote](docs/sdks/ticketing/README.md#updateticketingnote) - Update a note
* [updateTicketingTicket](docs/sdks/ticketing/README.md#updateticketingticket) - Update a ticket

### [Timeentry](docs/sdks/timeentry/README.md)

* [createLegalTimeentry](docs/sdks/timeentry/README.md#createlegaltimeentry) - Create a timeentry
* [getLegalTimeentry](docs/sdks/timeentry/README.md#getlegaltimeentry) - Retrieve a timeentry
* [listLegalTimeentries](docs/sdks/timeentry/README.md#listlegaltimeentries) - List all timeentries
* [patchLegalTimeentry](docs/sdks/timeentry/README.md#patchlegaltimeentry) - Update a timeentry
* [removeLegalTimeentry](docs/sdks/timeentry/README.md#removelegaltimeentry) - Remove a timeentry
* [updateLegalTimeentry](docs/sdks/timeentry/README.md#updatelegaltimeentry) - Update a timeentry

### [Timeoff](docs/sdks/timeoff/README.md)

* [createHrisTimeoff](docs/sdks/timeoff/README.md#createhristimeoff) - Create a timeoff
* [getHrisTimeoff](docs/sdks/timeoff/README.md#gethristimeoff) - Retrieve a timeoff
* [listHrisTimeoffs](docs/sdks/timeoff/README.md#listhristimeoffs) - List all timeoffs
* [patchHrisTimeoff](docs/sdks/timeoff/README.md#patchhristimeoff) - Update a timeoff
* [removeHrisTimeoff](docs/sdks/timeoff/README.md#removehristimeoff) - Remove a timeoff
* [updateHrisTimeoff](docs/sdks/timeoff/README.md#updatehristimeoff) - Update a timeoff

### [Timeshift](docs/sdks/timeshift/README.md)

* [createHrisTimeshift](docs/sdks/timeshift/README.md#createhristimeshift) - Create a timeshift
* [getHrisTimeshift](docs/sdks/timeshift/README.md#gethristimeshift) - Retrieve a timeshift
* [listHrisTimeshifts](docs/sdks/timeshift/README.md#listhristimeshifts) - List all timeshifts
* [patchHrisTimeshift](docs/sdks/timeshift/README.md#patchhristimeshift) - Update a timeshift
* [removeHrisTimeshift](docs/sdks/timeshift/README.md#removehristimeshift) - Remove a timeshift
* [updateHrisTimeshift](docs/sdks/timeshift/README.md#updatehristimeshift) - Update a timeshift

### [Tracking](docs/sdks/tracking/README.md)

* [getShippingTracking](docs/sdks/tracking/README.md#getshippingtracking) - Retrieve a tracking
* [listShippingTrackings](docs/sdks/tracking/README.md#listshippingtrackings) - List all trackings

### [Transaction](docs/sdks/transaction/README.md)

* [createAccountingTransaction](docs/sdks/transaction/README.md#createaccountingtransaction) - Create a transaction
* [getAccountingTransaction](docs/sdks/transaction/README.md#getaccountingtransaction) - Retrieve a transaction
* [listAccountingTransactions](docs/sdks/transaction/README.md#listaccountingtransactions) - List all transactions
* [patchAccountingTransaction](docs/sdks/transaction/README.md#patchaccountingtransaction) - Update a transaction
* [removeAccountingTransaction](docs/sdks/transaction/README.md#removeaccountingtransaction) - Remove a transaction
* [updateAccountingTransaction](docs/sdks/transaction/README.md#updateaccountingtransaction) - Update a transaction

### [Trialbalance](docs/sdks/trialbalance/README.md)

* [getAccountingTrialbalance](docs/sdks/trialbalance/README.md#getaccountingtrialbalance) - Retrieve a trialbalance
* [listAccountingTrialbalances](docs/sdks/trialbalance/README.md#listaccountingtrialbalances) - List all trialbalances

### [Uc](docs/sdks/uc/README.md)

* [createUcCall](docs/sdks/uc/README.md#createuccall) - Create a call
* [createUcComment](docs/sdks/uc/README.md#createuccomment) - Create a comment
* [createUcContact](docs/sdks/uc/README.md#createuccontact) - Create a contact
* [createUcFax](docs/sdks/uc/README.md#createucfax) - Create a fax
* [createUcRecording](docs/sdks/uc/README.md#createucrecording) - Create a recording
* [getUcCall](docs/sdks/uc/README.md#getuccall) - Retrieve a call
* [getUcComment](docs/sdks/uc/README.md#getuccomment) - Retrieve a comment
* [getUcContact](docs/sdks/uc/README.md#getuccontact) - Retrieve a contact
* [getUcFax](docs/sdks/uc/README.md#getucfax) - Retrieve a fax
* [getUcRecording](docs/sdks/uc/README.md#getucrecording) - Retrieve a recording
* [getUcScorecard](docs/sdks/uc/README.md#getucscorecard) - Retrieve a scorecard
* [getUcScorecardtemplate](docs/sdks/uc/README.md#getucscorecardtemplate) - Retrieve a scorecardtemplate
* [listUcCalls](docs/sdks/uc/README.md#listuccalls) - List all calls
* [listUcComments](docs/sdks/uc/README.md#listuccomments) - List all comments
* [listUcContacts](docs/sdks/uc/README.md#listuccontacts) - List all contacts
* [listUcFaxes](docs/sdks/uc/README.md#listucfaxes) - List all faxes
* [listUcRecordings](docs/sdks/uc/README.md#listucrecordings) - List all recordings
* [listUcScorecards](docs/sdks/uc/README.md#listucscorecards) - List all scorecards
* [listUcScorecardtemplates](docs/sdks/uc/README.md#listucscorecardtemplates) - List all scorecardtemplates
* [patchUcCall](docs/sdks/uc/README.md#patchuccall) - Update a call
* [patchUcComment](docs/sdks/uc/README.md#patchuccomment) - Update a comment
* [patchUcContact](docs/sdks/uc/README.md#patchuccontact) - Update a contact
* [patchUcRecording](docs/sdks/uc/README.md#patchucrecording) - Update a recording
* [removeUcComment](docs/sdks/uc/README.md#removeuccomment) - Remove a comment
* [removeUcContact](docs/sdks/uc/README.md#removeuccontact) - Remove a contact
* [removeUcFax](docs/sdks/uc/README.md#removeucfax) - Remove a fax
* [removeUcRecording](docs/sdks/uc/README.md#removeucrecording) - Remove a recording
* [updateUcCall](docs/sdks/uc/README.md#updateuccall) - Update a call
* [updateUcComment](docs/sdks/uc/README.md#updateuccomment) - Update a comment
* [updateUcContact](docs/sdks/uc/README.md#updateuccontact) - Update a contact
* [updateUcRecording](docs/sdks/uc/README.md#updateucrecording) - Update a recording

### [Unified](docs/sdks/unified/README.md)

* [createUnifiedConnection](docs/sdks/unified/README.md#createunifiedconnection) - Create connection
* [createUnifiedConnectionReauth](docs/sdks/unified/README.md#createunifiedconnectionreauth) - Create a re-authorization token for a connection
* [createUnifiedEnvironment](docs/sdks/unified/README.md#createunifiedenvironment) - Create new environments
* [createUnifiedFieldmapping](docs/sdks/unified/README.md#createunifiedfieldmapping) - Create field mappings for an integration and object
* [createUnifiedSecretsmanager](docs/sdks/unified/README.md#createunifiedsecretsmanager) - Create secrets manager
* [createUnifiedWebhook](docs/sdks/unified/README.md#createunifiedwebhook) - Create webhook subscription
* [createUnifiedWorkspaceintegration](docs/sdks/unified/README.md#createunifiedworkspaceintegration) - Create workspace integration
* [getUnifiedApicall](docs/sdks/unified/README.md#getunifiedapicall) - Retrieve specific API Call by its ID
* [getUnifiedConnection](docs/sdks/unified/README.md#getunifiedconnection) - Retrieve connection
* [getUnifiedFieldmapping](docs/sdks/unified/README.md#getunifiedfieldmapping) - Retrieve field mappings
* [getUnifiedIntegrationAuth](docs/sdks/unified/README.md#getunifiedintegrationauth) - Authorize or re-authorize a connection
* [getUnifiedIssue](docs/sdks/unified/README.md#getunifiedissue) - Retrieve support issue
* [getUnifiedPerson](docs/sdks/unified/README.md#getunifiedperson) - Retrieve a person by ID
* [getUnifiedSecretsmanager](docs/sdks/unified/README.md#getunifiedsecretsmanager) - Retrieve secrets manager
* [getUnifiedWebhook](docs/sdks/unified/README.md#getunifiedwebhook) - Retrieve webhook by its ID
* [getUnifiedWorkspaceintegration](docs/sdks/unified/README.md#getunifiedworkspaceintegration) - Retrieve workspace integration
* [listUnifiedApicalls](docs/sdks/unified/README.md#listunifiedapicalls) - Returns API Calls
* [listUnifiedApicallusages](docs/sdks/unified/README.md#listunifiedapicallusages) - Returns API call usage
* [listUnifiedConnections](docs/sdks/unified/README.md#listunifiedconnections) - List all connections
* [listUnifiedEnvironments](docs/sdks/unified/README.md#listunifiedenvironments) - Returns all environments
* [listUnifiedFieldmappings](docs/sdks/unified/README.md#listunifiedfieldmappings) - List field mappings
* [listUnifiedIntegrationWorkspaces](docs/sdks/unified/README.md#listunifiedintegrationworkspaces) - Returns all activated integrations in a workspace
* [listUnifiedIntegrations](docs/sdks/unified/README.md#listunifiedintegrations) - Returns all integrations
* [listUnifiedIssues](docs/sdks/unified/README.md#listunifiedissues) - List support issues
* [listUnifiedNotifications](docs/sdks/unified/README.md#listunifiednotifications) - List event notifications
* [listUnifiedPeople](docs/sdks/unified/README.md#listunifiedpeople) - Search for persons by email addresses
* [listUnifiedSecretsmanagerInstructions](docs/sdks/unified/README.md#listunifiedsecretsmanagerinstructions) - List secrets manager setup instructions
* [listUnifiedSecretsmanagerSecrets](docs/sdks/unified/README.md#listunifiedsecretsmanagersecrets) - List secrets in a secrets manager
* [listUnifiedSecretsmanagers](docs/sdks/unified/README.md#listunifiedsecretsmanagers) - List secrets managers
* [listUnifiedWebhooks](docs/sdks/unified/README.md#listunifiedwebhooks) - Returns all registered webhooks
* [listUnifiedWorkspaceintegrations](docs/sdks/unified/README.md#listunifiedworkspaceintegrations) - List workspace integrations
* [patchUnifiedConnection](docs/sdks/unified/README.md#patchunifiedconnection) - Update connection
* [patchUnifiedFieldmapping](docs/sdks/unified/README.md#patchunifiedfieldmapping) - Update field mappings
* [patchUnifiedSecretsmanager](docs/sdks/unified/README.md#patchunifiedsecretsmanager) - Update secrets manager
* [patchUnifiedWebhook](docs/sdks/unified/README.md#patchunifiedwebhook) - Update webhook subscription
* [patchUnifiedWebhookResume](docs/sdks/unified/README.md#patchunifiedwebhookresume) - Resume an unhealthy webhook subscription
* [patchUnifiedWebhookTrigger](docs/sdks/unified/README.md#patchunifiedwebhooktrigger) - Trigger webhook
* [patchUnifiedWorkspaceintegration](docs/sdks/unified/README.md#patchunifiedworkspaceintegration) - Update workspace integration
* [removeUnifiedConnection](docs/sdks/unified/README.md#removeunifiedconnection) - Remove connection
* [removeUnifiedEnvironment](docs/sdks/unified/README.md#removeunifiedenvironment) - Remove an environment
* [removeUnifiedFieldmapping](docs/sdks/unified/README.md#removeunifiedfieldmapping) - Remove field mappings
* [removeUnifiedPerson](docs/sdks/unified/README.md#removeunifiedperson) - Erase email addresses from the unified persons
* [removeUnifiedSecretsmanager](docs/sdks/unified/README.md#removeunifiedsecretsmanager) - Remove secrets manager
* [removeUnifiedWebhook](docs/sdks/unified/README.md#removeunifiedwebhook) - Remove webhook subscription
* [removeUnifiedWorkspaceintegration](docs/sdks/unified/README.md#removeunifiedworkspaceintegration) - Remove workspace integration
* [updateUnifiedConnection](docs/sdks/unified/README.md#updateunifiedconnection) - Update connection
* [updateUnifiedFieldmapping](docs/sdks/unified/README.md#updateunifiedfieldmapping) - Update field mappings
* [updateUnifiedSecretsmanager](docs/sdks/unified/README.md#updateunifiedsecretsmanager) - Update secrets manager
* [updateUnifiedWebhook](docs/sdks/unified/README.md#updateunifiedwebhook) - Update webhook subscription
* [updateUnifiedWebhookResume](docs/sdks/unified/README.md#updateunifiedwebhookresume) - Resume an unhealthy webhook subscription
* [updateUnifiedWebhookTrigger](docs/sdks/unified/README.md#updateunifiedwebhooktrigger) - Trigger webhook
* [updateUnifiedWorkspaceintegration](docs/sdks/unified/README.md#updateunifiedworkspaceintegration) - Update workspace integration

### [Unit](docs/sdks/unit/README.md)

* [createPropertyUnit](docs/sdks/unit/README.md#createpropertyunit) - Create an unit
* [getPropertyUnit](docs/sdks/unit/README.md#getpropertyunit) - Retrieve an unit
* [listPropertyUnits](docs/sdks/unit/README.md#listpropertyunits) - List all units
* [patchPropertyUnit](docs/sdks/unit/README.md#patchpropertyunit) - Update an unit
* [removePropertyUnit](docs/sdks/unit/README.md#removepropertyunit) - Remove an unit
* [updatePropertyUnit](docs/sdks/unit/README.md#updatepropertyunit) - Update an unit

### [Unittype](docs/sdks/unittype/README.md)

* [getPropertyUnittype](docs/sdks/unittype/README.md#getpropertyunittype) - Retrieve an unittype
* [listPropertyUnittypes](docs/sdks/unittype/README.md#listpropertyunittypes) - List all unittypes

### [Usage](docs/sdks/usage/README.md)

* [listComputeUsages](docs/sdks/usage/README.md#listcomputeusages) - List all usages

### [User](docs/sdks/user/README.md)

* [createScimUsers](docs/sdks/user/README.md#createscimusers) - Create user
* [getScimUsers](docs/sdks/user/README.md#getscimusers) - Get user
* [listScimUsers](docs/sdks/user/README.md#listscimusers) - List users
* [patchScimUsers](docs/sdks/user/README.md#patchscimusers) - Update user
* [removeScimUsers](docs/sdks/user/README.md#removescimusers) - Delete user
* [updateScimUsers](docs/sdks/user/README.md#updatescimusers) - Update user

### [Vehicle](docs/sdks/vehicle/README.md)

* [createDmsVehicle](docs/sdks/vehicle/README.md#createdmsvehicle) - Create a vehicle
* [getDmsVehicle](docs/sdks/vehicle/README.md#getdmsvehicle) - Retrieve a vehicle
* [listDmsVehicles](docs/sdks/vehicle/README.md#listdmsvehicles) - List all vehicles
* [patchDmsVehicle](docs/sdks/vehicle/README.md#patchdmsvehicle) - Update a vehicle
* [updateDmsVehicle](docs/sdks/vehicle/README.md#updatedmsvehicle) - Update a vehicle

### [Vehiclesale](docs/sdks/vehiclesale/README.md)

* [createDmsVehiclesale](docs/sdks/vehiclesale/README.md#createdmsvehiclesale) - Create a vehiclesale
* [getDmsVehiclesale](docs/sdks/vehiclesale/README.md#getdmsvehiclesale) - Retrieve a vehiclesale
* [listDmsVehiclesales](docs/sdks/vehiclesale/README.md#listdmsvehiclesales) - List all vehiclesales
* [patchDmsVehiclesale](docs/sdks/vehiclesale/README.md#patchdmsvehiclesale) - Update a vehiclesale
* [updateDmsVehiclesale](docs/sdks/vehiclesale/README.md#updatedmsvehiclesale) - Update a vehiclesale

### [Vendorcredit](docs/sdks/vendorcredit/README.md)

* [createAccountingVendorcredit](docs/sdks/vendorcredit/README.md#createaccountingvendorcredit) - Create a vendorcredit
* [getAccountingVendorcredit](docs/sdks/vendorcredit/README.md#getaccountingvendorcredit) - Retrieve a vendorcredit
* [listAccountingVendorcredits](docs/sdks/vendorcredit/README.md#listaccountingvendorcredits) - List all vendorcredits
* [patchAccountingVendorcredit](docs/sdks/vendorcredit/README.md#patchaccountingvendorcredit) - Update a vendorcredit
* [removeAccountingVendorcredit](docs/sdks/vendorcredit/README.md#removeaccountingvendorcredit) - Remove a vendorcredit
* [updateAccountingVendorcredit](docs/sdks/vendorcredit/README.md#updateaccountingvendorcredit) - Update a vendorcredit

### [Verification](docs/sdks/verification/README.md)

* [createVerificationRequest](docs/sdks/verification/README.md#createverificationrequest) - Create a request
* [getVerificationPackage](docs/sdks/verification/README.md#getverificationpackage) - Retrieve a package
* [getVerificationRequest](docs/sdks/verification/README.md#getverificationrequest) - Retrieve a request
* [listVerificationPackages](docs/sdks/verification/README.md#listverificationpackages) - List all packages
* [listVerificationRequests](docs/sdks/verification/README.md#listverificationrequests) - List all requests
* [patchVerificationRequest](docs/sdks/verification/README.md#patchverificationrequest) - Update a request
* [removeVerificationRequest](docs/sdks/verification/README.md#removeverificationrequest) - Remove a request
* [updateVerificationRequest](docs/sdks/verification/README.md#updateverificationrequest) - Update a request

### [Visitor](docs/sdks/visitor/README.md)

* [createAnalyticsVisitor](docs/sdks/visitor/README.md#createanalyticsvisitor) - Create a visitor
* [getAnalyticsVisitor](docs/sdks/visitor/README.md#getanalyticsvisitor) - Retrieve a visitor
* [listAnalyticsVisitors](docs/sdks/visitor/README.md#listanalyticsvisitors) - List all visitors
* [patchAnalyticsVisitor](docs/sdks/visitor/README.md#patchanalyticsvisitor) - Update a visitor
* [removeAnalyticsVisitor](docs/sdks/visitor/README.md#removeanalyticsvisitor) - Remove a visitor
* [updateAnalyticsVisitor](docs/sdks/visitor/README.md#updateanalyticsvisitor) - Update a visitor

### [Volume](docs/sdks/volume/README.md)

* [createComputeVolume](docs/sdks/volume/README.md#createcomputevolume) - Create a volume
* [getComputeVolume](docs/sdks/volume/README.md#getcomputevolume) - Retrieve a volume
* [listComputeVolumes](docs/sdks/volume/README.md#listcomputevolumes) - List all volumes
* [patchComputeVolume](docs/sdks/volume/README.md#patchcomputevolume) - Update a volume
* [removeComputeVolume](docs/sdks/volume/README.md#removecomputevolume) - Remove a volume
* [updateComputeVolume](docs/sdks/volume/README.md#updatecomputevolume) - Update a volume

### [Webhook](docs/sdks/webhook/README.md)

* [createUnifiedWebhook](docs/sdks/webhook/README.md#createunifiedwebhook) - Create webhook subscription
* [getUnifiedWebhook](docs/sdks/webhook/README.md#getunifiedwebhook) - Retrieve webhook by its ID
* [listUnifiedWebhooks](docs/sdks/webhook/README.md#listunifiedwebhooks) - Returns all registered webhooks
* [patchUnifiedWebhook](docs/sdks/webhook/README.md#patchunifiedwebhook) - Update webhook subscription
* [patchUnifiedWebhookResume](docs/sdks/webhook/README.md#patchunifiedwebhookresume) - Resume an unhealthy webhook subscription
* [patchUnifiedWebhookTrigger](docs/sdks/webhook/README.md#patchunifiedwebhooktrigger) - Trigger webhook
* [removeUnifiedWebhook](docs/sdks/webhook/README.md#removeunifiedwebhook) - Remove webhook subscription
* [updateUnifiedWebhook](docs/sdks/webhook/README.md#updateunifiedwebhook) - Update webhook subscription
* [updateUnifiedWebhookResume](docs/sdks/webhook/README.md#updateunifiedwebhookresume) - Resume an unhealthy webhook subscription
* [updateUnifiedWebhookTrigger](docs/sdks/webhook/README.md#updateunifiedwebhooktrigger) - Trigger webhook

### [Webinar](docs/sdks/webinar/README.md)

* [createCalendarWebinar](docs/sdks/webinar/README.md#createcalendarwebinar) - Create a webinar
* [getCalendarWebinar](docs/sdks/webinar/README.md#getcalendarwebinar) - Retrieve a webinar
* [listCalendarWebinars](docs/sdks/webinar/README.md#listcalendarwebinars) - List all webinars
* [patchCalendarWebinar](docs/sdks/webinar/README.md#patchcalendarwebinar) - Update a webinar
* [removeCalendarWebinar](docs/sdks/webinar/README.md#removecalendarwebinar) - Remove a webinar
* [updateCalendarWebinar](docs/sdks/webinar/README.md#updatecalendarwebinar) - Update a webinar

### [Workorder](docs/sdks/workorder/README.md)

* [createPropertyWorkorder](docs/sdks/workorder/README.md#createpropertyworkorder) - Create a workorder
* [getPropertyWorkorder](docs/sdks/workorder/README.md#getpropertyworkorder) - Retrieve a workorder
* [listPropertyWorkorders](docs/sdks/workorder/README.md#listpropertyworkorders) - List all workorders
* [patchPropertyWorkorder](docs/sdks/workorder/README.md#patchpropertyworkorder) - Update a workorder
* [removePropertyWorkorder](docs/sdks/workorder/README.md#removepropertyworkorder) - Remove a workorder
* [updatePropertyWorkorder](docs/sdks/workorder/README.md#updatepropertyworkorder) - Update a workorder

### [Workspaceintegration](docs/sdks/workspaceintegration/README.md)

* [createUnifiedWorkspaceintegration](docs/sdks/workspaceintegration/README.md#createunifiedworkspaceintegration) - Create workspace integration
* [getUnifiedWorkspaceintegration](docs/sdks/workspaceintegration/README.md#getunifiedworkspaceintegration) - Retrieve workspace integration
* [listUnifiedWorkspaceintegrations](docs/sdks/workspaceintegration/README.md#listunifiedworkspaceintegrations) - List workspace integrations
* [patchUnifiedWorkspaceintegration](docs/sdks/workspaceintegration/README.md#patchunifiedworkspaceintegration) - Update workspace integration
* [removeUnifiedWorkspaceintegration](docs/sdks/workspaceintegration/README.md#removeunifiedworkspaceintegration) - Remove workspace integration
* [updateUnifiedWorkspaceintegration](docs/sdks/workspaceintegration/README.md#updateunifiedworkspaceintegration) - Update workspace integration

</details>
<!-- End Available Resources and Operations [operations] -->



<!-- Start Server Selection [server] -->
## Server Selection

### Select Server by Index

You can override the default server globally using the `.serverIndex(int serverIdx)` builder method when initializing the SDK client instance. The selected server will then be used as the default on the operations that use it. This table lists the indexes associated with the available servers:

| #   | Server                      | Description                |
| --- | --------------------------- | -------------------------- |
| 0   | `https://api.unified.to`    | North American data region |
| 1   | `https://api-eu.unified.to` | European data region       |
| 2   | `https://api-au.unified.to` | Australian data region     |

#### Example

```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreateAccountingAccountRequest;
import to.unified.unified_java_sdk.models.operations.CreateAccountingAccountResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .serverIndex(0)
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        CreateAccountingAccountRequest req = CreateAccountingAccountRequest.builder()
                .accountingAccount(AccountingAccount.builder()
                    .balance(12092d)
                    .createdAt(OffsetDateTime.parse("2022-07-03T17:57:07.391Z"))
                    .currency("CAD")
                    .customerDefinedCode("6170")
                    .description("Comedo vilitas harum cupiditate animus quo iste.")
                    .id("9e54d191-652e-4a95-9463-c6c6e23cf30d")
                    .isPayable(false)
                    .metadata(List.of())
                    .name("Savings Account")
                    .status(Status.ARCHIVED)
                    .taxonomy(List.of(
                        AccountingAccountTaxonomy.builder()
                            .type(AccountingAccountTaxonomyType.SUBGROUP)
                            .value("vesper")
                            .originalType("peccatus")
                            .build()))
                    .type(Type.ACCOUNTS_RECEIVABLE)
                    .updatedAt(OffsetDateTime.parse("2023-08-23T15:36:13.964Z"))
                    .build())
                .connectionId("<id>")
                .build();

        CreateAccountingAccountResponse res = sdk.accounting().createAccountingAccount()
                .request(req)
                .call();

        if (res.accountingAccount().isPresent()) {
            System.out.println(res.accountingAccount().get());
        }
    }
}
```

### Override Server URL Per-Client

The default server can also be overridden globally using the `.serverURL(String serverUrl)` builder method when initializing the SDK client instance. For example:
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreateAccountingAccountRequest;
import to.unified.unified_java_sdk.models.operations.CreateAccountingAccountResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .serverURL("https://api-au.unified.to")
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        CreateAccountingAccountRequest req = CreateAccountingAccountRequest.builder()
                .accountingAccount(AccountingAccount.builder()
                    .balance(12092d)
                    .createdAt(OffsetDateTime.parse("2022-07-03T17:57:07.391Z"))
                    .currency("CAD")
                    .customerDefinedCode("6170")
                    .description("Comedo vilitas harum cupiditate animus quo iste.")
                    .id("9e54d191-652e-4a95-9463-c6c6e23cf30d")
                    .isPayable(false)
                    .metadata(List.of())
                    .name("Savings Account")
                    .status(Status.ARCHIVED)
                    .taxonomy(List.of(
                        AccountingAccountTaxonomy.builder()
                            .type(AccountingAccountTaxonomyType.SUBGROUP)
                            .value("vesper")
                            .originalType("peccatus")
                            .build()))
                    .type(Type.ACCOUNTS_RECEIVABLE)
                    .updatedAt(OffsetDateTime.parse("2023-08-23T15:36:13.964Z"))
                    .build())
                .connectionId("<id>")
                .build();

        CreateAccountingAccountResponse res = sdk.accounting().createAccountingAccount()
                .request(req)
                .call();

        if (res.accountingAccount().isPresent()) {
            System.out.println(res.accountingAccount().get());
        }
    }
}
```
<!-- End Server Selection [server] -->

<!-- Start Error Handling [errors] -->
## Error Handling

Handling errors in this SDK should largely match your expectations. All operations return a response object or raise an exception.


[`UnifiedToError`](./src/main/java/models/errors/UnifiedToError.java) is the base class for all HTTP error responses. It has the following properties:

| Method           | Type                        | Description                                                              |
| ---------------- | --------------------------- | ------------------------------------------------------------------------ |
| `message()`      | `String`                    | Error message                                                            |
| `code()`         | `int`                       | HTTP response status code eg `404`                                       |
| `headers`        | `Map<String, List<String>>` | HTTP response headers                                                    |
| `body()`         | `byte[]`                    | HTTP body as a byte array. Can be empty array if no body is returned.    |
| `bodyAsString()` | `String`                    | HTTP body as a UTF-8 string. Can be empty string if no body is returned. |
| `rawResponse()`  | `HttpResponse<?>`           | Raw HTTP response (body already read and not available for re-read)      |

### Example
```java
package hello.world;

import java.io.UncheckedIOException;
import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import java.util.Optional;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.errors.UnifiedToError;
import to.unified.unified_java_sdk.models.operations.CreateAccountingAccountRequest;
import to.unified.unified_java_sdk.models.operations.CreateAccountingAccountResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();
        try {

            CreateAccountingAccountRequest req = CreateAccountingAccountRequest.builder()
                    .accountingAccount(AccountingAccount.builder()
                        .balance(12092d)
                        .createdAt(OffsetDateTime.parse("2022-07-03T17:57:07.391Z"))
                        .currency("CAD")
                        .customerDefinedCode("6170")
                        .description("Comedo vilitas harum cupiditate animus quo iste.")
                        .id("9e54d191-652e-4a95-9463-c6c6e23cf30d")
                        .isPayable(false)
                        .metadata(List.of())
                        .name("Savings Account")
                        .status(Status.ARCHIVED)
                        .taxonomy(List.of(
                            AccountingAccountTaxonomy.builder()
                                .type(AccountingAccountTaxonomyType.SUBGROUP)
                                .value("vesper")
                                .originalType("peccatus")
                                .build()))
                        .type(Type.ACCOUNTS_RECEIVABLE)
                        .updatedAt(OffsetDateTime.parse("2023-08-23T15:36:13.964Z"))
                        .build())
                    .connectionId("<id>")
                    .build();

            CreateAccountingAccountResponse res = sdk.accounting().createAccountingAccount()
                    .request(req)
                    .call();

            if (res.accountingAccount().isPresent()) {
                System.out.println(res.accountingAccount().get());
            }
        } catch (UnifiedToError ex) { // all SDK exceptions inherit from UnifiedToError

            // ex.ToString() provides a detailed error message including
            // HTTP status code, headers, and error payload (if any)
            System.out.println(ex);

            // Base exception fields
            var rawResponse = ex.rawResponse();
            var headers = ex.headers();
            var contentType = headers.first("Content-Type");
            int statusCode = ex.code();
            Optional<byte[]> responseBody = ex.body();
        } catch (UncheckedIOException ex) {
            // handle IO error (connection, timeout, etc)
        }    }
}
```

### Error Classes
**Primary error:**
* [`UnifiedToError`](./src/main/java/models/errors/UnifiedToError.java): The base class for HTTP error responses.

<details><summary>Less common errors (6)</summary>

<br />

**Network errors:**
* `java.io.IOException` (always wrapped by `java.io.UncheckedIOException`). Commonly encountered subclasses of
`IOException` include `java.net.ConnectException`, `java.net.SocketTimeoutException`, `EOFException` (there are
many more subclasses in the JDK platform).

**Inherit from [`UnifiedToError`](./src/main/java/models/errors/UnifiedToError.java)**:


</details>
<!-- End Error Handling [errors] -->

<!-- Start Asynchronous Support [async-support] -->
## Asynchronous Support

The SDK provides comprehensive asynchronous support using Java's [`CompletableFuture<T>`][comp-fut] and [Reactive Streams `Publisher<T>`][reactive-streams] APIs. This design makes no assumptions about your choice of reactive toolkit, allowing seamless integration with any reactive library.

<details>
<summary>Why Use Async?</summary>

Asynchronous operations provide several key benefits:

- **Non-blocking I/O**: Your threads stay free for other work while operations are in flight
- **Better resource utilization**: Handle more concurrent operations with fewer threads
- **Improved scalability**: Build highly responsive applications that can handle thousands of concurrent requests
- **Reactive integration**: Works seamlessly with reactive streams and backpressure handling

</details>

<details>
<summary>Reactive Library Integration</summary>

The SDK returns [Reactive Streams `Publisher<T>`][reactive-streams] instances for operations dealing with streams involving multiple I/O interactions. We use Reactive Streams instead of JDK Flow API to provide broader compatibility with the reactive ecosystem, as most reactive libraries natively support Reactive Streams.

**Why Reactive Streams over JDK Flow?**
- **Broader ecosystem compatibility**: Most reactive libraries (Project Reactor, RxJava, Akka Streams, etc.) natively support Reactive Streams
- **Industry standard**: Reactive Streams is the de facto standard for reactive programming in Java
- **Better interoperability**: Seamless integration without additional adapters for most use cases

**Integration with Popular Libraries:**
- **Project Reactor**: Use `Flux.from(publisher)` to convert to Reactor types
- **RxJava**: Use `Flowable.fromPublisher(publisher)` for RxJava integration
- **Akka Streams**: Use `Source.fromPublisher(publisher)` for Akka Streams integration
- **Vert.x**: Use `ReadStream.fromPublisher(vertx, publisher)` for Vert.x reactive streams
- **Mutiny**: Use `Multi.createFrom().publisher(publisher)` for Quarkus Mutiny integration

**For JDK Flow API Integration:**
If you need JDK Flow API compatibility (e.g., for Quarkus/Mutiny 2), you can use adapters:
```java
// Convert Reactive Streams Publisher to Flow Publisher
Flow.Publisher<T> flowPublisher = FlowAdapters.toFlowPublisher(reactiveStreamsPublisher);

// Convert Flow Publisher to Reactive Streams Publisher
Publisher<T> reactiveStreamsPublisher = FlowAdapters.toPublisher(flowPublisher);
```

For standard single-response operations, the SDK returns `CompletableFuture<T>` for straightforward async execution.

</details>

<details>
<summary>Supported Operations</summary>

Async support is available for:

- **[Server-sent Events](#server-sent-event-streaming)**: Stream real-time events with Reactive Streams `Publisher<T>`
- **[JSONL Streaming](#jsonl-streaming)**: Process streaming JSON lines asynchronously
- **[Pagination](#pagination)**: Iterate through paginated results using `callAsPublisher()` and `callAsPublisherUnwrapped()`
- **[File Uploads](#file-uploads)**: Upload files asynchronously with progress tracking
- **[File Downloads](#file-downloads)**: Download files asynchronously with streaming support
- **[Standard Operations](#example)**: All regular API calls return `CompletableFuture<T>` for async execution

</details>

[comp-fut]: https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/CompletableFuture.html
[reactive-streams]: https://www.reactive-streams.org/
<!-- End Asynchronous Support [async-support] -->

<!-- Start Authentication [security] -->
## Authentication

### Per-Client Security Schemes

This SDK supports the following security scheme globally:

| Name  | Type   | Scheme  |
| ----- | ------ | ------- |
| `jwt` | apiKey | API key |

You can set the security parameters through the `security` builder method when initializing the SDK client instance. For example:
```java
package hello.world;

import java.lang.Exception;
import java.time.OffsetDateTime;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreateAccountingAccountRequest;
import to.unified.unified_java_sdk.models.operations.CreateAccountingAccountResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        CreateAccountingAccountRequest req = CreateAccountingAccountRequest.builder()
                .accountingAccount(AccountingAccount.builder()
                    .balance(12092d)
                    .createdAt(OffsetDateTime.parse("2022-07-03T17:57:07.391Z"))
                    .currency("CAD")
                    .customerDefinedCode("6170")
                    .description("Comedo vilitas harum cupiditate animus quo iste.")
                    .id("9e54d191-652e-4a95-9463-c6c6e23cf30d")
                    .isPayable(false)
                    .metadata(List.of())
                    .name("Savings Account")
                    .status(Status.ARCHIVED)
                    .taxonomy(List.of(
                        AccountingAccountTaxonomy.builder()
                            .type(AccountingAccountTaxonomyType.SUBGROUP)
                            .value("vesper")
                            .originalType("peccatus")
                            .build()))
                    .type(Type.ACCOUNTS_RECEIVABLE)
                    .updatedAt(OffsetDateTime.parse("2023-08-23T15:36:13.964Z"))
                    .build())
                .connectionId("<id>")
                .build();

        CreateAccountingAccountResponse res = sdk.accounting().createAccountingAccount()
                .request(req)
                .call();

        if (res.accountingAccount().isPresent()) {
            System.out.println(res.accountingAccount().get());
        }
    }
}
```
<!-- End Authentication [security] -->

<!-- Start Custom HTTP Client [http-client] -->
## Custom HTTP Client

The Java SDK makes API calls using an `HTTPClient` that wraps the native
[HttpClient](https://docs.oracle.com/en/java/javase/11/docs/api/java.net.http/java/net/http/HttpClient.html). This
client provides the ability to attach hooks around the request lifecycle that can be used to modify the request or handle
errors and response.

The `HTTPClient` interface allows you to either use the default `SpeakeasyHTTPClient` that comes with the SDK,
or provide your own custom implementation with customized configuration such as custom executors, SSL context,
connection pools, and other HTTP client settings.

The interface provides synchronous (`send`) methods and asynchronous (`sendAsync`) methods. The `sendAsync` method
is used to power the async SDK methods and returns a `CompletableFuture<HttpResponse<Blob>>` for non-blocking operations.

The following example shows how to add a custom header and handle errors:

```java
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.utils.HTTPClient;
import to.unified.unified_java_sdk.utils.SpeakeasyHTTPClient;
import to.unified.unified_java_sdk.utils.Utils;

import java.io.IOException;
import java.net.URISyntaxException;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.io.InputStream;
import java.time.Duration;

public class Application {
    public static void main(String[] args) {
        // Create a custom HTTP client with hooks
        HTTPClient httpClient = new HTTPClient() {
            private final HTTPClient defaultClient = new SpeakeasyHTTPClient();
            
            @Override
            public HttpResponse<InputStream> send(HttpRequest request) throws IOException, URISyntaxException, InterruptedException {
                // Add custom header and timeout using Utils.copy()
                HttpRequest modifiedRequest = Utils.copy(request)
                    .header("x-custom-header", "custom value")
                    .timeout(Duration.ofSeconds(30))
                    .build();
                    
                try {
                    HttpResponse<InputStream> response = defaultClient.send(modifiedRequest);
                    // Log successful response
                    System.out.println("Request successful: " + response.statusCode());
                    return response;
                } catch (Exception error) {
                    // Log error
                    System.err.println("Request failed: " + error.getMessage());
                    throw error;
                }
            }
        };

        UnifiedTo sdk = UnifiedTo.builder()
            .client(httpClient)
            .build();
    }
}
```

<details>
<summary>Custom HTTP Client Configuration</summary>

You can also provide a completely custom HTTP client with your own configuration:

```java
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.utils.HTTPClient;
import to.unified.unified_java_sdk.utils.Blob;
import to.unified.unified_java_sdk.utils.ResponseWithBody;

import java.io.IOException;
import java.net.URISyntaxException;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.io.InputStream;
import java.time.Duration;
import java.util.concurrent.Executors;
import java.util.concurrent.CompletableFuture;

public class Application {
    public static void main(String[] args) {
        // Custom HTTP client with custom configuration
        HTTPClient customHttpClient = new HTTPClient() {
            private final HttpClient client = HttpClient.newBuilder()
                .executor(Executors.newFixedThreadPool(10))
                .connectTimeout(Duration.ofSeconds(30))
                // .sslContext(customSslContext) // Add custom SSL context if needed
                .build();

            @Override
            public HttpResponse<InputStream> send(HttpRequest request) throws IOException, URISyntaxException, InterruptedException {
                return client.send(request, HttpResponse.BodyHandlers.ofInputStream());
            }

            @Override
            public CompletableFuture<HttpResponse<Blob>> sendAsync(HttpRequest request) {
                // Convert response to HttpResponse<Blob> for async operations
                return client.sendAsync(request, HttpResponse.BodyHandlers.ofPublisher())
                    .thenApply(resp -> new ResponseWithBody<>(resp, Blob::from));
            }
        };

        UnifiedTo sdk = UnifiedTo.builder()
            .client(customHttpClient)
            .build();
    }
}
```

</details>

You can also enable debug logging on the default `SpeakeasyHTTPClient`:

```java
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.utils.SpeakeasyHTTPClient;

public class Application {
    public static void main(String[] args) {
        SpeakeasyHTTPClient httpClient = new SpeakeasyHTTPClient();
        httpClient.enableDebugLogging(true);

        UnifiedTo sdk = UnifiedTo.builder()
            .client(httpClient)
            .build();
    }
}
```
<!-- End Custom HTTP Client [http-client] -->

<!-- Start Debugging [debug] -->
## Debugging

### Debug

You can setup your SDK to emit debug logs for SDK requests and responses.

For request and response logging (especially json bodies), call `enableHTTPDebugLogging(boolean)` on the SDK builder like so:

```java
SDK.builder()
    .enableHTTPDebugLogging(true)
    .build();
```
Example output:
```
Sending request: http://localhost:35123/bearer#global GET
Request headers: {Accept=[application/json], Authorization=[******], Client-Level-Header=[added by client], Idempotency-Key=[some-key], x-speakeasy-user-agent=[speakeasy-sdk/java 0.0.1 internal 0.1.0 org.openapis.openapi]}
Received response: (GET http://localhost:35123/bearer#global) 200
Response headers: {access-control-allow-credentials=[true], access-control-allow-origin=[*], connection=[keep-alive], content-length=[50], content-type=[application/json], date=[Wed, 09 Apr 2025 01:43:29 GMT], server=[gunicorn/19.9.0]}
Response body:
{
  "authenticated": true, 
  "token": "global"
}
```
__WARNING__: This logging should only be used for temporary debugging purposes. Leaving this option on in a production system could expose credentials/secrets in logs. <i>Authorization</i> headers are redacted by default and there is the ability to specify redacted header names via `SpeakeasyHTTPClient.setRedactedHeaders`.

__NOTE__: This is a convenience method that calls `HTTPClient.enableDebugLogging()`. The `SpeakeasyHTTPClient` honors this setting. If you are using a custom HTTP client, it is up to the custom client to honor this setting.


Another option is to set the System property `-Djdk.httpclient.HttpClient.log=all`. However, this second option does not log bodies.
<!-- End Debugging [debug] -->

<!-- Start Jackson Configuration [jackson] -->
## Jackson Configuration

The SDK ships with a pre-configured Jackson [`ObjectMapper`][jackson-databind] accessible via
`JSON.getMapper()`. It is set up with type modules, strict deserializers, and the feature flags
needed for full SDK compatibility (including ISO-8601 `OffsetDateTime` serialization):

```java
import to.unified.unified_java_sdk.utils.JSON;

String json = JSON.getMapper().writeValueAsString(response);
```

To compose with your own `ObjectMapper`, register the provided `UnifiedJavaSDKJacksonModule`, which
bundles all the same modules and feature flags as a single plug-and-play module:

```java
import to.unified.unified_java_sdk.utils.UnifiedJavaSDKJacksonModule;
import com.fasterxml.jackson.databind.ObjectMapper;

ObjectMapper myMapper = new ObjectMapper()
    .registerModule(new UnifiedJavaSDKJacksonModule());

String json = myMapper.writeValueAsString(response);
```

[jackson-databind]: https://github.com/FasterXML/jackson-databind
[jackson-jsr310]: https://github.com/FasterXML/jackson-modules-java8/tree/master/datetime
<!-- End Jackson Configuration [jackson] -->

<!-- Placeholder for Future Speakeasy SDK Sections -->



### Maturity

This SDK is in beta, and there may be breaking changes between versions without a major version update. Therefore, we recommend pinning usage
to a specific package version. This way, you can install the same version each time without breaking changes unless you are intentionally
looking for the latest version.

### Contributions

While we value open-source contributions to this SDK, this library is generated programmatically.
Feel free to open a PR or a Github issue as a proof of concept and we'll do our best to include it in a future release!

### SDK Created by [Speakeasy](https://docs.speakeasyapi.dev/docs/using-speakeasy/client-sdks)
