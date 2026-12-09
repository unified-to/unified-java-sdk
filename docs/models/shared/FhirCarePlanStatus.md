# FhirCarePlanStatus

draft | active | on-hold | revoked | completed | entered-in-error | unknown

## Example Usage

```java
import to.unified.unified_java_sdk.models.shared.FhirCarePlanStatus;

FhirCarePlanStatus value = FhirCarePlanStatus.DRAFT;

// Open enum: use .of() to create instances from custom string values
FhirCarePlanStatus custom = FhirCarePlanStatus.of("custom_value");
```


## Values

| Name               | Value              |
| ------------------ | ------------------ |
| `DRAFT`            | draft              |
| `ACTIVE`           | active             |
| `ON_HOLD`          | on-hold            |
| `REVOKED`          | revoked            |
| `COMPLETED`        | completed          |
| `ENTERED_IN_ERROR` | entered-in-error   |
| `UNKNOWN`          | unknown            |