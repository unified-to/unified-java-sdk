# DocStatus

preliminary | final (preliminary: an unsigned draft awaiting sign-off)

## Example Usage

```java
import to.unified.unified_java_sdk.models.shared.DocStatus;

DocStatus value = DocStatus.PRELIMINARY;

// Open enum: use .of() to create instances from custom string values
DocStatus custom = DocStatus.of("custom_value");
```


## Values

| Name               | Value              |
| ------------------ | ------------------ |
| `PRELIMINARY`      | preliminary        |
| `FINAL`            | final              |
| `AMENDED`          | amended            |
| `ENTERED_IN_ERROR` | entered-in-error   |