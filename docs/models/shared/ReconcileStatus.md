# ReconcileStatus

Bank reconciliation state of the transaction

## Example Usage

```java
import to.unified.unified_java_sdk.models.shared.ReconcileStatus;

ReconcileStatus value = ReconcileStatus.UNRECONCILED;

// Open enum: use .of() to create instances from custom string values
ReconcileStatus custom = ReconcileStatus.of("custom_value");
```


## Values

| Name           | Value          |
| -------------- | -------------- |
| `UNRECONCILED` | UNRECONCILED   |
| `CLEARED`      | CLEARED        |
| `RECONCILED`   | RECONCILED     |