# LifecycleStatus

proposed | planned | accepted | active | on-hold | completed | cancelled | entered-in-error | rejected

## Example Usage

```java
import to.unified.unified_java_sdk.models.shared.LifecycleStatus;

LifecycleStatus value = LifecycleStatus.PROPOSED;

// Open enum: use .of() to create instances from custom string values
LifecycleStatus custom = LifecycleStatus.of("custom_value");
```


## Values

| Name               | Value              |
| ------------------ | ------------------ |
| `PROPOSED`         | proposed           |
| `PLANNED`          | planned            |
| `ACCEPTED`         | accepted           |
| `ACTIVE`           | active             |
| `ON_HOLD`          | on-hold            |
| `COMPLETED`        | completed          |
| `CANCELLED`        | cancelled          |
| `ENTERED_IN_ERROR` | entered-in-error   |
| `REJECTED`         | rejected           |