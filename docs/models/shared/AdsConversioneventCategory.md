# AdsConversioneventCategory

What happened (purchase, lead, ...); integrations map it to the platform's standard event (e.g. Meta Purchase)

## Example Usage

```java
import to.unified.unified_java_sdk.models.shared.AdsConversioneventCategory;

AdsConversioneventCategory value = AdsConversioneventCategory.PURCHASE;

// Open enum: use .of() to create instances from custom string values
AdsConversioneventCategory custom = AdsConversioneventCategory.of("custom_value");
```


## Values

| Name               | Value              |
| ------------------ | ------------------ |
| `PURCHASE`         | PURCHASE           |
| `LEAD`             | LEAD               |
| `SIGNUP`           | SIGNUP             |
| `ADD_TO_CART`      | ADD_TO_CART        |
| `BEGIN_CHECKOUT`   | BEGIN_CHECKOUT     |
| `PAGE_VIEW`        | PAGE_VIEW          |
| `DOWNLOAD`         | DOWNLOAD           |
| `SUBSCRIBE`        | SUBSCRIBE          |
| `CONTACT`          | CONTACT            |
| `BOOK_APPOINTMENT` | BOOK_APPOINTMENT   |
| `PHONE_CALL`       | PHONE_CALL         |
| `OTHER`            | OTHER              |