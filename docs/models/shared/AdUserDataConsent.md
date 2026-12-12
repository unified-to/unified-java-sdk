# AdUserDataConsent

Whether the person agreed to their data being sent to the platform for advertising (EU DMA consent); unset = not specified

## Example Usage

```java
import to.unified.unified_java_sdk.models.shared.AdUserDataConsent;

AdUserDataConsent value = AdUserDataConsent.GRANTED;

// Open enum: use .of() to create instances from custom string values
AdUserDataConsent custom = AdUserDataConsent.of("custom_value");
```


## Values

| Name      | Value     |
| --------- | --------- |
| `GRANTED` | GRANTED   |
| `DENIED`  | DENIED    |