# AdPersonalizationConsent

Whether the person agreed to personalized advertising (EU DMA consent); unset = not specified

## Example Usage

```java
import to.unified.unified_java_sdk.models.shared.AdPersonalizationConsent;

AdPersonalizationConsent value = AdPersonalizationConsent.GRANTED;

// Open enum: use .of() to create instances from custom string values
AdPersonalizationConsent custom = AdPersonalizationConsent.of("custom_value");
```


## Values

| Name      | Value     |
| --------- | --------- |
| `GRANTED` | GRANTED   |
| `DENIED`  | DENIED    |