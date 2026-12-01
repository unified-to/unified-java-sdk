# Method

the payment method

## Example Usage

```java
import to.unified.unified_java_sdk.models.shared.Method;

Method value = Method.ACH;

// Open enum: use .of() to create instances from custom string values
Method custom = Method.of("custom_value");
```


## Values

| Name          | Value         |
| ------------- | ------------- |
| `ACH`         | ACH           |
| `CREDIT_CARD` | CREDIT_CARD   |
| `DEBIT_CARD`  | DEBIT_CARD    |
| `CHECK`       | CHECK         |
| `CASH`        | CASH          |
| `MONEY_ORDER` | MONEY_ORDER   |
| `OTHER`       | OTHER         |