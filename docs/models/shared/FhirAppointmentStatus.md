# FhirAppointmentStatus

proposed | pending | booked | arrived | fulfilled | cancelled | noshow | entered-in-error | checked-in | waitlist

## Example Usage

```java
import to.unified.unified_java_sdk.models.shared.FhirAppointmentStatus;

FhirAppointmentStatus value = FhirAppointmentStatus.PROPOSED;

// Open enum: use .of() to create instances from custom string values
FhirAppointmentStatus custom = FhirAppointmentStatus.of("custom_value");
```


## Values

| Name               | Value              |
| ------------------ | ------------------ |
| `PROPOSED`         | proposed           |
| `PENDING`          | pending            |
| `BOOKED`           | booked             |
| `ARRIVED`          | arrived            |
| `FULFILLED`        | fulfilled          |
| `CANCELLED`        | cancelled          |
| `NOSHOW`           | noshow             |
| `ENTERED_IN_ERROR` | entered-in-error   |
| `CHECKED_IN`       | checked-in         |
| `WAITLIST`         | waitlist           |