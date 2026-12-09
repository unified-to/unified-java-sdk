# FhirProcedureStatus

preparation | in-progress | not-done | on-hold | stopped | completed | entered-in-error | unknown

## Example Usage

```java
import to.unified.unified_java_sdk.models.shared.FhirProcedureStatus;

FhirProcedureStatus value = FhirProcedureStatus.PREPARATION;

// Open enum: use .of() to create instances from custom string values
FhirProcedureStatus custom = FhirProcedureStatus.of("custom_value");
```


## Values

| Name               | Value              |
| ------------------ | ------------------ |
| `PREPARATION`      | preparation        |
| `IN_PROGRESS`      | in-progress        |
| `NOT_DONE`         | not-done           |
| `ON_HOLD`          | on-hold            |
| `STOPPED`          | stopped            |
| `COMPLETED`        | completed          |
| `ENTERED_IN_ERROR` | entered-in-error   |
| `UNKNOWN`          | unknown            |